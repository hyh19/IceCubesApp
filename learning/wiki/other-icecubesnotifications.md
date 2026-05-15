# Other — IceCubesNotifications

# IceCubesNotifications Module

## Overview
The `IceCubesNotifications` module is a dedicated **Notification Service Extension** for the IceCubes application. Its primary purpose is to intercept, process, and potentially modify remote push notifications before they are displayed to the user. This is critical for features such as decrypting notification payloads, fetching additional content, or localizing messages that require external data.

## Architecture
As a `UNNotificationServiceExtension`, this module runs in a separate process from the main IceCubes app. It is triggered by the system when a push notification arrives with the `mutable-content` flag set to `1`.

### Key Components
*   **`NotificationService`**: The principal class defined in `Info.plist`. It inherits from `UNNotificationServiceExtension` and serves as the entry point for the extension.
*   **App Groups**: The module shares the `group.$(BUNDLE_ID_PREFIX).IceCubesApp` container with the main application, allowing for shared access to user preferences, cached data, or authentication tokens stored in the Keychain.

```mermaid
graph LR
    APNS[Apple Push Notification Service] --> NSE[NotificationService Extension]
    NSE --> SharedContainer[(App Group Container)]
    NSE --> User[User Notification Center]
```

## Configuration and Entitlements

### Entitlements
The module is sandboxed and configured to communicate with the main application via shared resources:
*   **`com.apple.security.app-sandbox`**: Enabled for security isolation.
*   **`com.apple.security.application-groups`**: Provides access to the shared `group.$(BUNDLE_ID_PREFIX).IceCubesApp` identifier.
*   **`keychain-access-groups`**: Allows the extension to read credentials stored by the main app, ensuring the extension can authenticate requests to the Mastodon API if necessary.

### Info.plist
The extension is registered with the `com.apple.usernotifications.service` extension point. 
*   **`NSExtensionPrincipalClass`**: Points to `NotificationService`, which must implement the `didReceive(_:withContentHandler:)` method.
*   **`IntentsSupported`**: Currently declares `INSendMessageIntent` support, facilitating integration with Siri and system-level messaging features.

## Integration with the Main App
While the module operates independently, it relies on the main application for:
1.  **Shared Data**: Accessing the `UserDefaults` or `FileManager` locations defined by the App Group to retrieve user settings (e.g., notification preferences).
2.  **Authentication**: Using the shared Keychain access group to retrieve tokens required to fetch additional notification metadata from the Mastodon instance.

## Development Guidelines
*   **Memory Constraints**: As a service extension, this module has strict memory limits. Avoid heavy processing or large object allocations.
*   **Time Limits**: The `didReceive` method must call the `contentHandler` within a short window (typically 30 seconds). If the handler is not called in time, the system will display the original notification content.
*   **Dependencies**: Keep dependencies minimal. If shared logic is required between the main app and this extension, ensure the code is contained within a shared framework or library that is linked to both targets.