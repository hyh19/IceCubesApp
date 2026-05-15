# Other — Packages-Explore

# Explore Module

## Overview
The `Explore` module is a feature-specific package responsible for the discovery and browsing functionality within the application. It serves as a central hub for users to find content, trending topics, and accounts, leveraging the core infrastructure provided by the local package ecosystem.

## Architecture
The module is built using Swift 6.0 concurrency models, enforcing `MainActor` isolation by default to ensure UI-related operations are handled safely. It acts as a consumer of the application's shared domain models and networking infrastructure.

### Dependency Graph
The following diagram illustrates the module's position within the dependency tree:

```mermaid
graph TD
    Explore --> Account
    Explore --> NetworkClient
    Explore --> Models
    Explore --> Env
    Explore --> StatusKit
    Explore --> DesignSystem
```

## Key Dependencies
The `Explore` module relies on several foundational packages to maintain consistency across the application:

*   **`Models`**: Provides the shared data structures (e.g., `Status`, `Account`) that the explore feeds consume.
*   **`NetworkClient`**: Used for fetching remote discovery data and trending content.
*   **`StatusKit`**: Integrates UI components for rendering status updates within the explore feed.
*   **`DesignSystem`**: Ensures that all views within the module adhere to the application's visual identity and component library.
*   **`Account` & `Env`**: Provides user-specific context and environment configurations required for personalized discovery.

## Technical Specifications
*   **Swift Language Mode**: 6.0
*   **Minimum Platforms**: iOS 18.0, visionOS 1.0
*   **Concurrency**: Default `MainActor` isolation for all targets.
*   **Localization**: Defaulted to English (`en`).

## Integration Guidelines
To contribute to or extend the `Explore` module:

1.  **Isolation**: Since the module is configured with `.defaultIsolation(MainActor.self)`, ensure that any data fetching or heavy processing is offloaded to non-isolated background tasks or actors before updating the UI state.
2.  **UI Consistency**: Always utilize components from the `DesignSystem` package rather than implementing custom UI primitives.
3.  **Data Flow**: When adding new discovery features, define the data models in the `Models` package if they are to be shared, or keep them internal to `Explore` if they are strictly scoped to discovery logic.
4.  **Testing**: As this module depends on `NetworkClient`, use the established mocking protocols provided by the network layer to unit test discovery feeds without hitting live endpoints.