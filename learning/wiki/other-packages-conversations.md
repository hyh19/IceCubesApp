# Other — Packages-Conversations

# Conversations Module

The `Conversations` module is a core feature package responsible for managing, displaying, and interacting with conversation threads within the application. It acts as a bridge between raw data models and the UI layer, leveraging the `DesignSystem` for presentation and `NetworkClient` for data synchronization.

## Architecture Overview

The module is built using Swift 6.0 concurrency features, enforcing `MainActor` isolation by default to ensure UI consistency. It integrates deeply with the application's domain models and status tracking systems.

### Dependency Graph

```mermaid
graph TD
    Conversations --> Models
    Conversations --> NetworkClient
    Conversations --> Env
    Conversations --> DesignSystem
    Conversations --> StatusKit
```

## Key Components

### 1. Data Integration (`Models`)
The module consumes domain-specific models from the `Models` package. It expects these models to conform to the application's standard data protocols, allowing for seamless rendering of conversation participants, message history, and metadata.

### 2. Networking (`NetworkClient`)
All remote communication—such as fetching thread updates, posting new messages, or marking conversations as read—is routed through the `NetworkClient`. This ensures that authentication headers, base URLs, and error handling are consistent with the rest of the application.

### 3. Environment Configuration (`Env`)
The module utilizes the `Env` package to access global configuration, such as feature flags, environment-specific API endpoints, and user session state. This allows the conversation logic to adapt its behavior based on the current deployment environment.

### 4. UI Presentation (`DesignSystem`)
The `Conversations` module does not define its own primitive UI components. Instead, it composes views using the `DesignSystem` library. This ensures that conversation threads maintain visual parity with the rest of the application (e.g., typography, color palettes, and spacing).

### 5. Status Tracking (`StatusKit`)
Integration with `StatusKit` allows the module to reflect real-time state changes, such as "typing" indicators, online/offline status of participants, and message delivery receipts.

## Development Guidelines

*   **Concurrency:** As the module is configured with `.defaultIsolation(MainActor.self)`, all public-facing state properties and view models must be accessed on the Main Actor.
*   **Localization:** The package is configured with `defaultLocalization: "en"`. All user-facing strings should be localized using the standard `String(localized:)` initializer to support the package's localization bundle.
*   **Swift Language Mode:** This module is strictly compiled under Swift 6 mode. Ensure all code adheres to strict concurrency checking to avoid data races.

## Integration

To add a new feature to the conversation flow:
1.  **Define the Model:** If new data structures are required, add them to the `Models` package first.
2.  **Implement Logic:** Create the necessary view models within the `Conversations` target.
3.  **Compose UI:** Use `DesignSystem` components to build the view, injecting dependencies via the initializer to facilitate testing.
4.  **Register Service:** If the feature requires network interaction, add the endpoint definition to the `NetworkClient` and invoke it from the `Conversations` service layer.