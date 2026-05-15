# Other — IceCubesAppWidgetsExtension

# IceCubesAppWidgetsExtension

The `IceCubesAppWidgetsExtension` module provides the WidgetKit infrastructure for the Ice Cubes app. It enables users to view Mastodon content—such as latest posts, mentions, and account information—directly from their iOS home screen or lock screen.

## Architecture Overview

The module acts as a `WidgetBundle`, serving as the entry point for all widgets provided by the application. It is configured as a separate target that runs in a restricted sandbox environment, communicating with the main app via shared App Groups.

### Entry Point
The `IceCubesAppWidgetsExtensionBundle` struct is annotated with `@main` and conforms to `WidgetBundle`. It aggregates the individual widget definitions into a single extension target.

```mermaid
graph TD
    Bundle[IceCubesAppWidgetsExtensionBundle] --> Latest[LatestPostsWidget]
    Bundle --> Hashtag[HashtagPostsWidget]
    Bundle --> Lists[ListsPostWidget]
    Bundle --> Mentions[MentionsWidget]
    Bundle --> Account[AccountWidget]
```

## Key Components

*   **`IceCubesAppWidgetsExtensionBundle`**: The primary container that registers all available widgets with the system.
*   **Widget Definitions**: Each widget (e.g., `LatestPostsWidget`, `AccountWidget`) defines its own `WidgetConfiguration`, timeline provider, and view hierarchy.
*   **Entitlements**: The extension requires specific entitlements to function correctly within the iOS ecosystem:
    *   **App Groups**: Enables data sharing (via `group.$(BUNDLE_ID_PREFIX).IceCubesApp`) between the main app and the widget extension.
    *   **Keychain Access**: Allows the widget to access authentication tokens stored by the main app.
    *   **Network Client**: Grants the extension permission to fetch data directly from Mastodon instances.

## Data Sharing and Security

Because the widget runs as a separate process, it relies on the following mechanisms for integration:

1.  **App Groups**: Used to access shared `UserDefaults` or local files where the main app stores configuration and cached data.
2.  **Keychain Access Groups**: The `IceCubesAppWidgetsExtension.entitlements` file defines a shared keychain access group. This is critical for the widget to retrieve the user's Mastodon access tokens without requiring re-authentication.
3.  **Sandbox**: The extension is restricted by `com.apple.security.app-sandbox`. It only has network access to the Mastodon API endpoints required to refresh the widget timelines.

## Adding a New Widget

To add a new widget to the application:

1.  Create the new widget implementation (e.g., `NewWidget.swift`) following the standard `Widget` protocol.
2.  Register the new widget in `IceCubesAppWidgetsExtensionBundle.swift` by adding it to the `body` property of the `WidgetBundle`.
3.  Ensure the new widget's `TimelineProvider` is configured to fetch data from the shared App Group or via network requests using the shared credentials.

## Development Notes

*   **Debugging**: When debugging, ensure the "IceCubesAppWidgetsExtension" target is selected in the Xcode scheme.
*   **Lifecycle**: Widgets are managed by the system. Use `TimelineProvider` to schedule refreshes efficiently to minimize battery impact and stay within system-imposed budget limits.
*   **Dependencies**: The extension shares code with the main app target. Ensure any shared models or networking logic are included in the `IceCubesAppWidgetsExtension` target membership.