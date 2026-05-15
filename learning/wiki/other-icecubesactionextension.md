# Other — IceCubesActionExtension

# IceCubesActionExtension

The `IceCubesActionExtension` module provides a bridge between the iOS/macOS system share sheet and the Ice Cubes application. It allows users to trigger the app from a web browser by passing the current page URL into the application context.

## Purpose
The primary purpose of this module is to facilitate "Share to Ice Cubes" functionality for web content. It extracts the URL from the active browser tab and passes it to the host application, which then handles the deep linking or content processing required to initiate a post or view the content within the app.

## Architecture
The module relies on the `NSExtension` framework. It uses a JavaScript preprocessing file (`Action.js`) to interact with the browser's DOM and a Swift-based request handler to manage the lifecycle of the extension.

### Execution Flow
```mermaid
graph LR
    Browser[Browser DOM] -->|run| JS[Action.js]
    JS -->|completionFunction| Host[ActionRequestHandler]
    Host -->|deeplink| JS
    JS -->|document.location.href| Browser
```

## Key Components

### `Action.js`
This script is injected into the browser context when the user invokes the extension. It defines the `Action` object, which handles two distinct phases:

1.  **`run(arguments)`**: Executed immediately upon invocation. It captures the current `document.URL` and returns it to the host application via the `completionFunction`.
2.  **`finalize(arguments)`**: Executed after the host application has processed the request. If the host provides a `deeplink` argument, this function updates `document.location.href` to navigate the browser or trigger a custom URL scheme.

### `Info.plist`
The configuration defines the extension's capabilities:
*   **`NSExtensionActivationRule`**: Restricted to `NSExtensionActivationSupportsWebURLWithMaxCount = 1`. This ensures the extension only appears in the share sheet when a valid web URL is present.
*   **`NSExtensionJavaScriptPreprocessingFile`**: Points to `Action.js` as the entry point for DOM interaction.

### `IceCubesActionExtension.entitlements`
The extension operates within an App Sandbox. It requires `com.apple.security.network.client` to ensure it can communicate with the host app and handle network-related deep links if necessary.

## Integration Notes
*   **Host Communication**: The extension does not perform heavy lifting. It acts as a data extractor. The actual logic for handling the shared URL (e.g., creating a post, fetching metadata) resides in the main application's `ActionRequestHandler`.
*   **Lifecycle**: The `ActionRequestHandler` (defined in the `Info.plist` as the principal class) is responsible for receiving the dictionary returned by `Action.js` and coordinating the transition from the extension context to the main app's UI.
*   **Security**: Because the extension runs in a sandboxed environment, it cannot access the main app's internal memory directly. All data exchange must occur through the `NSExtensionContext` completion handlers.