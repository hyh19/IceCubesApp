# Other — Packages-AppAccount

# AppAccount Module

## Overview
The `AppAccount` module serves as the central domain package for managing user identity, authentication state, and account-related settings within the application. It acts as a bridge between the core network infrastructure and the UI layer, ensuring that account data is consistently handled across the iOS and visionOS platforms.

## Architecture
`AppAccount` is designed as a feature-level module. It consumes shared infrastructure packages to perform authenticated requests and provide account-specific UI components.

### Dependency Graph
```mermaid
graph TD
    AppAccount --> NetworkClient
    AppAccount --> Models
    AppAccount --> Env
    AppAccount --> DesignSystem
```

## Key Dependencies
The module relies on the following internal packages to maintain a clean separation of concerns:

*   **`NetworkClient`**: Used for executing authenticated API calls to the backend account services.
*   **`Models`**: Provides the shared data structures (e.g., `User`, `AccountProfile`) used throughout the application.
*   **`Env`**: Supplies environment-specific configurations (e.g., API base URLs, feature flags) required for account initialization.
*   **`DesignSystem`**: Provides the UI primitives and components necessary to render account-related screens consistently with the rest of the app.

## Technical Specifications
*   **Swift Language Mode**: 6.0
*   **Minimum Platforms**: iOS 18.0, visionOS 1.0
*   **Localization**: Defaulted to English (`en`)

## Integration Guidelines
To integrate `AppAccount` into a new feature or module:

1.  **Add Dependency**: Ensure the target's `Package.swift` includes `AppAccount` in its dependencies list.
2.  **Environment Setup**: Ensure the `Env` module is correctly configured before initializing any account services, as `AppAccount` relies on these environment variables to determine endpoint routing.
3.  **UI Implementation**: Utilize components from `DesignSystem` when building views that interact with `AppAccount` to ensure adherence to the application's visual language.

## Development Notes
*   **Swift 6 Concurrency**: As this module is compiled with `.swiftLanguageMode(.v6)`, all asynchronous code interacting with account services must be strictly checked for data races. Ensure that any shared state within the module is protected using `Sendable` types or actors.
*   **Testing**: When adding new functionality, ensure that mocks for `NetworkClient` are used to simulate authentication states (e.g., logged-in, logged-out, token-expired) to verify the module's resilience.