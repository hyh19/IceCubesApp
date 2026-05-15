# App Extensions & Intents

# App Extensions & Intents Module

The App Extensions & Intents module provides the bridge between Ice Cubes and the iOS system, enabling deep integration with the OS via Share Extensions, Action Extensions, App Intents, and Home Screen Widgets.

## Overview
This module enables users to interact with Mastodon content without opening the main application. It is divided into three primary functional areas:
1.  **System Extensions:** Handling external data input (Share/Action).
2.  **App Intents:** Exposing app functionality to Siri and Shortcuts.
3.  **Widgets:** Providing glanceable content on the Home Screen.

---

## System Extensions
Extensions operate in isolated processes and communicate with the main app via `NSExtensionContext`.

### Action Extension (`IceCubesActionExtension`)
The `ActionRequestHandler` processes URLs passed from the browser or other apps.
*   **Flow:** It extracts a URL from the `NSExtensionItem` attachments, validates it as a Mastodon instance using `MastodonClient`, and returns a deep link to the Ice Cubes app.
*   **Key Class:** `ActionRequestHandler` (implements `NSExtensionRequestHandling`).

### Share Extension (`IceCubesShareExtension`)
The `ShareViewController` provides a UI for sharing content directly to Mastodon.
*   **Implementation:** It hosts a `StatusEditor.MainView` within a `UIHostingController`.
*   **Environment:** It injects the app's core environment objects (`AppAccountsManager`, `Theme`, `UserPreferences`) to ensure the extension matches the user's main app configuration.

---

## App Intents
App Intents allow users to automate Mastodon actions. These are defined using the `AppIntents` framework.

### Core Components
*   **Entities:** `AppAccountEntity`, `ListEntity`, and `TimelineFilterEntity` conform to `AppEntity`, allowing Shortcuts to query and select specific accounts, lists, or timelines.
*   **Actions:**
    *   `InlinePostIntent` / `InlinePostImageIntent`: Perform background posting to Mastodon.
    *   `PostIntent` / `PostImageIntent`: Trigger the app to open the composer.
    *   `TabIntent`: Deep-links the user to a specific app tab.
*   **Service:** `AppIntentService` acts as a singleton to manage state when an intent requires the app to open and handle a specific action.

---

## Widgets
Widgets use `AppIntentTimelineProvider` to fetch and display Mastodon data.

### Architecture
Widgets follow a standard provider-entry-view pattern:
1.  **Provider:** Fetches data from the Mastodon API based on the user's configuration (e.g., `AccountWidgetProvider`).
2.  **Entry:** A `TimelineEntry` containing the data (statuses, images, metadata).
3.  **View:** SwiftUI views (e.g., `PostsWidgetView`) that render the entry.

### Shared Utilities
The `SharedUtils.swift` file provides common logic for widgets, specifically:
*   `loadStatuses`: Fetches statuses for a given `TimelineFilter` and enforces family-specific limits (e.g., 1 status for small widgets, 5 for large).
*   `loadImages`: Uses a `TaskGroup` to concurrently fetch avatar images for statuses.

---

## Architecture Diagram

```mermaid
graph TD
    A[System/Shortcuts] --> B(App Intents)
    A --> C(Share/Action Extensions)
    B --> D[MastodonClient]
    C --> D
    E[Widgets] --> D
    D --> F[(Mastodon API)]
    B --> G[AppIntentService]
    G --> H[Main App UI]
```

---

## Developer Notes
*   **Security:** When handling files in `InlinePostImageIntent`, always use `startAccessingSecurityScopedResource()` and `defer { stopAccessingSecurityScopedResource() }` to ensure proper file system access.
*   **Performance:** Widgets use `TaskGroup` for image loading to prevent blocking the timeline refresh. Always ensure `loadStatuses` filters out reblogs and empty content to maintain widget quality.
*   **Environment:** When adding new views to the `ShareViewController`, ensure all required environment objects (e.g., `RouterPath`, `ToastCenter`) are injected to prevent runtime crashes.