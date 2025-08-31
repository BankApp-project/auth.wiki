# **Implementation Details**

This document provides a detailed overview of the project's architecture, design patterns, and the implementation of its core features.

### Table of Contents
1.  [Core Architectural Principles](#1-core-architectural-principles)
2.  [Configuration Strategy](#2-configuration-strategy)
3.  [Feature: OTP Management](#3-feature-otp-management)
    -   [OTP Generation](#otp-generation)
    -   [OTP Hashing](#otp-hashing)
    -   [OTP Storage and Repository](#otp-storage-and-repository)
    -   [OTP Configuration](#otp-configuration)
    -   [Serialization and System Beans](#serialization-and-system-beans)
4.  [Feature: Asynchronous Notifications (RabbitMQ)](#4-feature-asynchronous-notifications-rabbitmq)
    -   [The Flow of a Notification](#the-flow-of-a-notification)
    -   [AMQP Configuration and Serialization](#amqp-configuration-and-serialization)

---

### 1. Core Architectural Principles

The application is built following the **Hexagonal Architecture (Ports and Adapters)** pattern.

-   **Core (Domain/Application Layers)**: Contains the pure business logic and rules. It has no knowledge of external technologies like databases or message queues.
-   **Ports**: These are interfaces defined within the core that dictate how the core interacts with the outside world. For example, `OtpRepository` and `OtpConfigPort` are ports.
-   **Adapters**: These are the concrete implementations of the ports. They "adapt" the specific technology to the needs of the core. `RedisOtpRepository` is an adapter that implements the `OtpRepository` port using Redis. This design allows us to swap out Redis for another database with minimal changes to the core business logic.

---

### 2. Configuration Strategy

Configuration is managed centrally in `application.yaml` and loaded into the application in a type-safe manner.

-   **`application.yaml`**: The single source of truth for all environment-specific settings. It is organized using prefixes like `spring.*` for framework settings and `app.*` for custom application settings.
-   **`@ConfigurationProperties`**: We use this annotation with Java `record` types (e.g., `OtpProperties`) to create immutable, type-safe configuration objects. This prevents configuration-related errors at runtime and makes the configuration easy to reason about.

---

### 3. Feature: OTP Management

This section outlines the technical design for generating, securing, and storing One-Time Passwords (OTPs).

#### OTP Generation

-   **`SecureOtpNumberGenerator.java`**
    -   **Purpose**: The concrete implementation of the `OtpGenerationPort`. This adapter is responsible for creating a cryptographically secure, numeric OTP of a configured length.
    -   **Mechanism**: It leverages `java.security.SecureRandom` to ensure a high degree of randomness, which is critical for security. To guarantee the OTP has the correct number of digits (e.g., exactly 6 digits, not a number less than 100,000), it calculates a numerical range (a lower and upper bound) and generates a random number within that specific range. It also includes validation to prevent requests for excessively long or invalid OTP lengths.

#### OTP Hashing

-   **`BCryptHashingService.java`**
    -   **Purpose**: The concrete implementation of the `HashingPort`. This adapter's role is to provide a secure, one-way hashing function for the raw OTP and a method to verify a raw OTP against its stored hash.
    -   **Mechanism**: This component acts as an adapter over the robust Spring Security crypto module. It delegates the `hashSecurely` and `verify` operations directly to the configured `PasswordEncoder` bean (which uses BCrypt by default). This approach allows us to rely on a standard, battle-tested security library without embedding hashing logic directly into our domain.

#### OTP Storage and Repository

-   **`RedisOtpRepository.java`**
    -   **Purpose**: The concrete implementation of the `OtpRepository` port, responsible for all interactions with the Redis datastore.
    -   **Mechanism**: It leverages `RedisTemplate<String, Otp>` to serialize the `Otp` object into JSON for storage. During the `save` operation, it applies the configured TTL (Time-To-Live) to the Redis key. The sole purpose of this TTL is to act as an automatic **housekeeping** mechanism. It instructs Redis to autonomously delete the key after the duration has passed, ensuring the datastore remains clean of stale OTPs.

#### OTP Configuration

-   **`OtpConfiguration.java`**
    -   **Purpose**: Acts as an adapter that implements the `OtpConfigPort` interface.
    -   **Mechanism**: It sources configuration from the type-safe `OtpProperties` record (which is loaded from `application.yaml`). This decouples the domain and other adapters from the specific configuration mechanism, making them dependent on an abstraction (`OtpConfigPort`) rather than a concrete detail. It also injects the `Clock` bean to provide a consistent source of time.

#### Serialization and System Beans


-   **`JSONConfiguration.java` & `OtpMixin`**
    -   **Purpose**: Configure object-to-JSON serialization for Redis.
    -   **Mechanism**: The `JSONConfiguration` provides a shared `ObjectMapper` bean, which is used by Spring Data Redis to convert `Otp` objects into JSON strings. The `OtpMixin` is necessary to instruct Jackson on how to deserialize the JSON back into an immutable `Otp` object, which may lack a default constructor.
-   **`ClockConfiguration.java`**
    -   **Purpose**: Provides a `Clock` bean for consistent time-handling.
    -   **Why it's important**: Injecting a `Clock` instead of calling `Instant.now()` directly is a critical practice for **testability**. In tests, we can replace the system clock with a fixed clock (`Clock.fixed(...)`) to test time-sensitive logic (like OTP expiration) deterministically and instantly, without introducing `Thread.sleep()`.

---


### 4. Feature: Asynchronous Notifications (RabbitMQ)

To ensure the application remains responsive and resilient, notifications (such as sending an OTP via email) are handled asynchronously using a message broker. We use RabbitMQ for this purpose, which decouples the core application from the actual notification delivery system.

This design provides several key benefits:
-   **Responsiveness**: The user-facing API call (e.g., "request OTP") can return immediately after publishing a message, without waiting for the email to be sent.
-   **Resilience**: If the downstream notification service is temporarily unavailable, messages are safely queued in RabbitMQ and will be processed once the service recovers.
-   **Scalability**: The service that consumes these notification commands can be scaled independently of the main application.

#### The Flow of a Notification

The implementation follows the Hexagonal Architecture pattern, where the application core communicates through a port, which is implemented by an adapter that handles the specifics of RabbitMQ.

1.  **The Port (`NotificationPort.java`)**
    -   **Role**: An "Outgoing Port" defined within the application's core logic.
    -   **Purpose**: To provide a simple, technology-agnostic contract for sending notifications. The use case layer depends only on this interface and has no knowledge of RabbitMQ or message queues.
        ```java
        public interface NotificationPort {
            void sendOtpToUserEmail(@NonNull EmailAddress userEmail, @NonNull String otpValue);
        }
        ```

2.  **The Primary Adapter (`NotificationAdapter.java`)**
    -   **Role**: The main adapter that implements the `NotificationPort`.
    -   **Purpose**: To bridge the gap between the business request (e.g., "send this OTP to this user") and the messaging infrastructure.
    -   **Mechanism**: It takes the domain-level inputs, uses the `NotificationTemplateProvider` to construct the email body, and then assembles a `SendEmailNotificationCommand`. Finally, it delegates the actual act of publishing this command to the `NotificationCommandPublisher`. This keeps the adapter focused on orchestration rather than low-level broker interaction.

3.  **The Message Publisher (`NotificationCommandPublisherAmqp.java`)**
    -   **Role**: The infrastructure-specific adapter that communicates directly with RabbitMQ.
    -   **Purpose**: Implements the `NotificationCommandPublisher` interface, abstracting away the details of the `RabbitTemplate`.
    -   **Mechanism**: It uses Spring AMQP's `RabbitTemplate` to send the `SendEmailNotificationCommand` object to a specific exchange and routing key. These values are externalized in `application.yaml` and injected via `@Value` annotations, making the component configurable without code changes.

4.  **The Command Message (`SendEmailNotificationCommand.java`)**
    -   **Role**: The Data Transfer Object (DTO), representing the message contract.
    -   **Purpose**: An immutable `record` that defines the precise structure of the message being sent to the RabbitMQ queue. This creates a clear, explicit contract between the publisher (this application) and any consumer service that will process the notification.
        ```java
        public record SendEmailNotificationCommand(
                String recipientEmail,
                String subject,
                String htmlBody
        ) {}
        ```

#### AMQP Configuration and Serialization

-   **`AmqpConfiguration.java`**
    -   **Purpose**: Configures the necessary Spring AMQP beans to enable communication with RabbitMQ.
    -   **Key Beans**:
        -   `TopicExchange`: Declares the RabbitMQ exchange where notification commands will be published. Using a topic exchange provides flexible routing capabilities for future needs.
        -   `MessageConverter`: This bean is configured to use a `Jackson2JsonMessageConverter`. This is crucial because it automatically serializes the `SendEmailNotificationCommand` object into a **JSON string** before sending it to RabbitMQ. This makes messages language-agnostic and easily consumable by other microservices.

-   **`application.yaml`**
    -   **Purpose**: Externalizes all connection details and routing information for RabbitMQ, allowing the application to be deployed and reconfigured across different environments (dev, staging, prod) seamlessly.
    ```yaml
    app:
      amqp:
        publisher:
          notifications:
            otp:
              exchange: notifications.commands.v1.exchange
              routing-key: send.otp.email
    ```

---


### 5. Feature: Passkey Authentication (WebAuthn)

This section details the technical implementation of the FIDO2/WebAuthn (Passkey) authentication flow. This is a secure, passwordless authentication method based on public-key cryptography.

#### Challenge Generation

The first step in any WebAuthn ceremony (both registration and authentication) is for the server to generate a unique, random challenge.

-   **`SecureRandomChallengeGenerator.java`**
    -   **Purpose**: The concrete implementation of the `ChallengeGenerationPort`. This adapter is responsible for creating a cryptographically secure, time-bound challenge that the client (browser/authenticator) must sign.
    -   **Mechanism**:
        *   It generates a random `UUID` to act as a temporary session ID for the ceremony.
        *   It uses `java.security.SecureRandom` to generate a random byte array of a configured length. This value is the core of the challenge and its unpredictability is critical for preventing replay attacks.
        *   It calculates an expiration time by using the injectable `Clock` and adding a configured TTL from `ChallengeProperties`. This ensures that challenges are only valid for a short period.
        *   These three pieces of data (session ID, random value, expiration) are combined into a `Challenge` domain object, which is then persisted and sent to the client.