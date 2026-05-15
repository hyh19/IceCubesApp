# Other — IceCubesApp

# Module: IceCubesApp (Configuration)

The `IceCubesApp` module serves as the primary configuration and metadata hub for the IceCubesApp project. It defines the application's identity, system integration capabilities, and resource requirements via the `Info.plist` file.

## Purpose
This module acts as the central manifest for the iOS application. It informs the operating system about the app's URL handling, background capabilities, font assets, and compliance with encryption regulations.

## Key Components

### 1. URL Scheme Handling
The application registers the custom URL scheme `icecubesapp`. This allows the app to be invoked via deep links (e.g., `icecubesapp://`), which is critical for handling OAuth callbacks from Mastodon instances and external navigation triggers.

### 2. Background Execution
The `UIBackgroundModes` key is configured for `remote-notification`. This enables the app to receive and process push notifications while in the background, ensuring that the user's timeline and notification feed remain up-to-date.

### 3. User Activity & Intents
The module declares support for `INSendMessageIntent`. This integration allows the app to participate in system-level features like Siri Shortcuts and Spotlight search, specifically facilitating message-related interactions.

### 4. Typography
The app bundles custom fonts to support accessibility and user preference:
*   **Atkinson-Hyperlegible-Regular-102.ttf**: Included to improve readability for users with visual impairments.
*   **OpenDyslexic-Regular.otf**: Included to support users with dyslexia.

## Configuration Summary

| Key | Value | Purpose |
| :--- | :--- | :--- |
| `CFBundleURLSchemes` | `icecubesapp` | Deep linking and OAuth callback handling. |
| `UIBackgroundModes` | `remote-notification` | Enables background push notification processing. |
| `NSUserActivityTypes` | `INSendMessageIntent` | Enables Siri/System integration for messaging. |
| `ITSAppUsesNonExemptEncryption` | `false` | Declares no custom encryption usage for App Store compliance. |

## Integration
As the root configuration file, this module does not contain executable Swift code. Instead, it provides the environment parameters that the `App` entry point and `AppDelegate` (or `SwiftUI` App lifecycle) rely on to initialize system services.

### Architecture Context
The following diagram illustrates how the `Info.plist` acts as the interface between the iOS system and the application logic:

```mermaid
graph TD
    OS[iOS System] -->|Deep Link| Info[Info.plist]
    OS -->|Push Notification| Info
    Info -->|Configures| App[IceCubesApp Entry Point]
    Info -->|Provides| Fonts[UI Assets]
```

## Maintenance Notes
*   **Adding URL Schemes**: If new authentication providers or deep-linking features are added, update the `CFBundleURLTypes` array.
*   **Adding Fonts**: Any new font files added to the project must be registered in the `UIAppFonts` array in this file to be accessible via `UIFont` APIs.
*   **Compliance**: The `ITSAppUsesNonExemptEncryption` flag is currently set to `false`. If the app introduces custom encryption protocols in the future, this must be updated to comply with export regulations.