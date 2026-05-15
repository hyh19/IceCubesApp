# Other — IceCubesShareExtension

# IceCubesShareExtension

## Overview
The `IceCubesShareExtension` module provides a system-level Share Extension that allows users to share text, URLs, images, and videos from other applications directly into the Ice Cubes app. It acts as a bridge between the iOS/macOS share sheet and the main application's posting logic.

## Architecture
The extension runs as a separate process from the main Ice Cubes application. It is sandboxed and communicates with the main app via shared resources, specifically App Groups and Keychain access.

### Key Components
*   **`ShareViewController`**: The principal class defined in `Info.plist`. This is the entry point for the extension. It manages the UI presented to the user when they trigger a share action.
*   **`Info.plist`**: Configures the extension's capabilities. It defines the `NSExtensionActivationRule`, which restricts the extension to accepting:
    *   Up to 4 images.
    *   1 movie.
    *   Text, Web Pages, and Web URLs.
*   **`IceCubesShareExtension.entitlements`**: Defines the security scope. It enables `com.apple.security.application-groups` to allow data sharing with the main app and `keychain-access-groups` to share authentication tokens.

## Data Flow and Integration
Because the extension operates in a separate process, it relies on shared infrastructure to function:

```mermaid
graph LR
    System[Share Sheet] --> SVC[ShareViewController]
    SVC --> AG[App Group Container]
    SVC --> KC[Shared Keychain]
    AG -.-> MainApp[Ice Cubes App]
    KC -.-> MainApp
```

### Shared Resources
1.  **App Groups**: The extension uses `group.$(BUNDLE_ID_PREFIX).IceCubesApp` to persist data or configuration that the main application needs to read once the extension finishes its task.
2.  **Keychain**: By sharing the `keychain-access-groups`, the extension can access the user's authentication tokens stored by the main app, allowing the extension to post content on behalf of the user without requiring a re-login.

## Development Guidelines
*   **Memory Constraints**: As a Share Extension, this module is subject to strict memory limits imposed by the system. Avoid loading large assets into memory simultaneously.
*   **UI Consistency**: The `ShareViewController` should maintain a UI style consistent with the main Ice Cubes app. Use shared design tokens or components if available.
*   **Entitlements**: Any changes to the `IceCubesShareExtension.entitlements` file must be mirrored in the main app's entitlements to ensure the App Group and Keychain access remain synchronized.
*   **Activation Rules**: If you need to support new content types (e.g., PDFs or files), update the `NSExtensionActivationRule` in `Info.plist`. Note that increasing the `MaxCount` for media types may impact the extension's memory footprint.