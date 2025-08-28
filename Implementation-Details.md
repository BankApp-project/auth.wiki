# **Implementation Details**

This document provides a detailed overview of the project's architecture, design patterns, and the implementation of its core features.

### Table of Contents
1.  [Core Architectural Principles](#1-core-architectural-principles)
2.  [Configuration Strategy](#2-configuration-strategy)
3.  [Feature: OTP Management](#3-feature-otp-management)
    -   [OTP Storage and Repository](#otp-storage-and-repository)
    -   [OTP Configuration](#otp-configuration)
    -   [Serialization and System Beans](#serialization-and-system-beans)
4.  [Feature: Asynchronous Notifications (RabbitMQ)](#4-feature-asynchronous-notifications-rabbitmq) `(placeholder)`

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

This section outlines the technical design for storing and managing One-Time Passwords (OTPs). The core of this implementation is a Redis-based repository, chosen for its high performance and native support for key expiration (TTL).

#### OTP Storage and Repository

-   **`RedisOtpRepository.java`**
    -   **Purpose**: The concrete implementation of the `OtpRepository` port, responsible for all interactions with the Redis datastore.
    -   **Mechanism**: It leverages `RedisTemplate<String, Otp>` to serialize the `Otp` object into JSON for storage. During the `save` operation, it also applies the configured TTL (Time-To-Live) from `OtpConfigPort` to the Redis key. The sole purpose of this TTL is to act as an automatic **housekeeping** mechanism. It instructs Redis to autonomously delete the key after the duration has passed, ensuring the datastore remains clean and does not accumulate stale OTPs. This prevents memory leaks while delegating the cleanup task—but not the validation logic—to the infrastructure.

#### OTP Configuration

-   **`OtpProperties.java`**
    -   **Purpose**: An immutable `record` that provides a type-safe representation of the OTP configuration defined in `application.yaml` under the `app.config.otp` prefix.
-   **`OtpConfiguration.java`**
    -   **Purpose**: Acts as an adapter that implements the `OtpConfigPort` interface.
    -   **Mechanism**: It decouples the `RedisOtpRepository` from the specific `OtpProperties` class, making the repository dependent on an abstraction (`OtpConfigPort`) rather than a concrete detail. It also injects the `Clock` bean to provide a consistent source of time.

#### Serialization and System Beans

To store Java objects in Redis, they must be serialized.

-   **`JSONConfiguration.java` & `OtpMixin`**
    -   **Purpose**: Configure object-to-JSON serialization for Redis.
    -   **Mechanism**: The `JSONConfiguration` provides a shared `ObjectMapper` bean, which is used by Spring Data Redis to convert `Otp` objects into JSON strings. The `OtpMixin` is necessary to instruct Jackson on how to deserialize the JSON back into an immutable `Otp` object, which may lack a default constructor.
-   **`ClockConfiguration.java`**
    -   **Purpose**: Provides a `Clock` bean for consistent time-handling.
    -   **Why it's important**: Injecting a `Clock` instead of calling `Instant.now()` directly is a critical practice for **testability**. In tests, we can replace the system clock with a fixed clock (`Clock.fixed(...)`) to test time-sensitive logic (like OTP expiration) deterministically and instantly, without introducing `Thread.sleep()`.

---

### 4. Feature: Asynchronous Notifications (RabbitMQ)

*(Details to be added)*