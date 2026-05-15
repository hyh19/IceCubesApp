# Other — Packages-Notifications

# Notifications Module

## Overview
The `Notifications` module is a dedicated package responsible for managing, fetching, and displaying system and application-level notifications. It serves as a central hub for integrating notification-related data models with the application's UI and network layers.

This module is built with Swift 6 concurrency safety, enforcing `MainActor` isolation by default to ensure UI-related notification updates are handled safely on the main thread.

## Architecture
The module acts as a bridge between the `NetworkClient` (for fetching remote notification payloads) and the `DesignSystem` (for rendering notification UI components). It leverages `Models` for data structures and `StatusKit` for handling status-related notification triggers.

### Dependency Graph
```mermaid
graph TD
    Notifications --> NetworkClient
    Notifications --> Models
    Notifications --> Env
    Notifications --> StatusKit
    Notifications --> DesignSystem
```

## Key Components

### 1. Data Integration
*   **Models**: Consumes shared data structures to parse incoming notification payloads.
*   **NetworkClient**: Utilizes the shared networking layer to perform authenticated requests for notification feeds.

### 2. Environment & Configuration
*   **Env**: Accesses environment-specific configurations (e.g., API endpoints, feature flags) to determine notification behavior and polling intervals.

### 3. UI Layer
*   **DesignSystem**: Provides the primitive components and styling required to render notification lists, badges, and alerts consistently across the application.

## Integration Guidelines

### Adding New Notification Types
When introducing a new notification type:
1.  Define the data structure in the `Models` package.
2.  Update the `Notifications` service layer to handle the new payload type.
3.  Use `DesignSystem` components to define the visual representation of the notification.

### Concurrency Requirements
Because the module is configured with `.defaultIsolation(MainActor.self)`, all public-facing methods that interact with state or UI must be called from the `MainActor`. 

```swift
// Example of expected usage pattern
@MainActor
func refreshNotifications() async throws {
    // Implementation logic
}
```

## Development Notes
*   **Swift Language Mode**: This package is strictly configured for Swift 6. Ensure all code contributions adhere to strict concurrency checking.
*   **Platform Support**: Currently supports `iOS 18.0+` and `visionOS 1.0+`. Ensure any new dependencies added to `Package.swift` satisfy these platform constraints.
*   **Localization**: The package is localized with `en` as the default. New user-facing strings should be added to the `Localizable.strings` file within the module bundle.