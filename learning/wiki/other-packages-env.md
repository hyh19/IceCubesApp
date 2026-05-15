# Other — Packages-Env

# Env Module

The `Env` module serves as the central environment and navigation coordinator for the application. It manages global state, configuration, and deep-link routing, acting as the bridge between the network layer and the UI navigation stack.

## Purpose
The primary responsibility of `Env` is to interpret incoming URLs and translate them into internal navigation paths. It maintains the application's current context (such as the active `MastodonClient`) to determine whether a URL should be handled locally or treated as a remote resource.

## Key Components

### `RouterPath`
The `RouterPath` class is the core engine for URL handling. It maintains a `path` state that the UI observes to perform navigation.

*   **URL Resolution**: When `handle(url:)` is called, the router inspects the URL host and path.
*   **Context Awareness**: By assigning a `MastodonClient` to the router, it can differentiate between:
    *   **Local Statuses**: URLs belonging to the user's current server, which are mapped to `.statusDetail(id:)`.
    *   **Remote Statuses**: URLs belonging to other instances, which are mapped to `.remoteStatusDetail(url:)`.
    *   **External URLs**: URLs that do not match known patterns are ignored, leaving the `path` empty.

## Architecture Diagram

```mermaid
graph TD
    URL[Incoming URL] --> Router[RouterPath]
    Router --> Client[MastodonClient]
    Client -- "Verify Connection" --> Router
    Router -- "Update Path" --> UI[Navigation Stack]
```

## Dependencies
The `Env` module is built on Swift 6.0 and integrates several critical internal and external packages:

*   **Internal**:
    *   `Models`: Provides the data structures for status and account objects.
    *   `NetworkClient`: Provides the `MastodonClient` required for server-side URL validation.
*   **External**:
    *   `KeychainSwift`: Used for secure storage of sensitive environment data.
    *   `TelemetryDeck`: Integrated for application analytics and usage tracking.

## Integration Guide

### Handling Navigation
To integrate the router into a SwiftUI view, instantiate `RouterPath` and inject the current `MastodonClient`.

```swift
let router = RouterPath()
router.client = currentClient

// In the view
if router.handle(url: incomingURL) {
    // Navigation state updated automatically
}
```

### Testing
The module includes a robust test suite in `RouterTests.swift`. When adding new routing logic:
1.  **Local URLs**: Ensure `testRouterLocalStatusURL` covers the mapping of server-specific paths to internal IDs.
2.  **Remote URLs**: Ensure `testRouterRemoteStatusURL` correctly identifies cross-instance links.
3.  **Invalid URLs**: Verify that `testRouteRandomURL` does not mutate the navigation path, preventing unexpected UI transitions.

All tests are marked with `@MainActor` to ensure compatibility with the `RouterPath` state updates.