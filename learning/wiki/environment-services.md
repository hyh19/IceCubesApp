# Environment & Services

# Environment & Services Module

The `Env` module serves as the central nervous system of the application. It provides global state management, configuration, cross-cutting services (like haptics, sounds, and notifications), and navigation routing. It is designed to be injected into the SwiftUI environment, allowing views to react to changes in user preferences, account status, and network events.

## Core Architecture

The module relies heavily on `@Observable` classes to propagate state changes throughout the UI. It acts as a bridge between the `NetworkClient` (which handles raw API communication) and the UI layer.

### Key Components

*   **`CurrentAccount` & `CurrentInstance`**: Manage the authenticated user's session and the server's capabilities. These classes fetch and cache user-specific data (lists, tags, follow requests) and instance-specific metadata (feature support flags).
*   **`UserPreferences`**: A centralized store for user settings. It uses `@AppStorage` for persistence and provides computed properties to resolve conflicts between local app settings and server-side preferences.
*   **`RouterPath`**: Manages the navigation stack and deep-linking logic. It interprets URLs and determines whether to navigate to a local status, a remote status, or an account profile.
*   **`StreamWatcher`**: Handles real-time updates via WebSockets. It uses a dedicated `StreamEventDecoder` to parse incoming JSON payloads into typed `StreamEvent` objects.
*   **`ToastCenter`**: A global service for displaying transient UI feedback (toasts) with support for progress tracking and task-based completion handlers.

## Data Flow & State Management

The module uses a "Provider" pattern for complex data controllers. For example, `StatusDataControllerProvider` ensures that multiple views observing the same status share a single `StatusDataController` instance, preventing state desynchronization (e.g., toggling a favorite in one view updates all others).

### Mermaid: Module Interaction
```mermaid
graph TD
    UI[SwiftUI Views] --> Router[RouterPath]
    UI --> Prefs[UserPreferences]
    UI --> Account[CurrentAccount]
    Stream[StreamWatcher] --> UI
    Account --> Client[MastodonClient]
    Prefs --> Client
    Router --> Client
```

## Key Services

### Push Notifications
The `PushNotificationsService` manages the lifecycle of push subscriptions. It handles:
1.  **Key Generation**: Uses `PushKeys` to manage P-256 elliptic curve keys for notification encryption.
2.  **Subscription Management**: Syncs local notification settings with the Mastodon server via `PushNotificationSubscriptionSettings`.
3.  **Delegate Handling**: Implements `UNUserNotificationCenterDelegate` to intercept incoming notifications and route them to the appropriate account context.

### Haptics & Sound
*   **`HapticManager`**: Provides a unified interface for triggering haptic feedback based on user preferences. It abstracts platform differences (e.g., visionOS vs. iOS).
*   **`SoundEffectManager`**: Pre-registers system sounds and plays them based on specific UI events (e.g., `tootSent`, `refresh`).

## Integration Guidelines

### Adding New Preferences
To add a new user preference:
1.  Add the property to the `Storage` class inside `UserPreferences.swift` using `@AppStorage`.
2.  Expose the property in the `UserPreferences` class with a `didSet` observer that updates the `storage` instance.

### Handling Deep Links
The `RouterPath` class is the entry point for all navigation. When adding new navigation destinations:
1.  Update the `RouterDestination` enum.
2.  Implement the corresponding logic in `handle(url:)` or `handleDeepLink(url:)` to ensure the app correctly resolves the URL to a destination.

### Real-time Updates
When adding support for new streaming events:
1.  Update the `StreamEventDecoder` to handle the new event type.
2.  Ensure the `StreamWatcher` emits the event so that observers (like `TimelineViewModel`) can append the new data to their local collections.