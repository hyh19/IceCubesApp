# Other — IceCubesAppIntents

# Module: IceCubesAppIntents

The `IceCubesAppIntents` module serves as the bridge between the Ice Cubes application and the Apple Shortcuts ecosystem. It enables users to trigger core application functionality—such as composing posts, sharing media, and navigating the app—directly from Siri or the Shortcuts app.

## Purpose
This module implements the `AppShortcutsProvider` protocol to expose specific application actions to the system. By defining these shortcuts, the app allows users to perform common tasks without needing to manually open the interface or navigate through menus.

## Key Components

### `AppShortcuts`
The central registry for all exposed shortcuts. It conforms to `AppShortcutsProvider` and defines the `appShortcuts` static property, which maps user-facing phrases to specific `AppIntent` implementations.

### Intent Mapping
The module maps natural language phrases to the following intent handlers:

| Intent | Purpose | System Image |
| :--- | :--- | :--- |
| `PostIntent` | Opens the composer for a new status. | `square.and.pencil` |
| `InlinePostIntent` | Sends a post directly (background/inline). | `square.and.pencil` |
| `InlinePostImageIntent` | Sends images directly (background). | `photo.on.rectangle.angled` |
| `PostImageIntent` | Opens the composer with pre-attached images. | `photo` |
| `TabIntent` | Navigates to a specific tab within the app. | `cube` |

## Architecture Overview

The module acts as a configuration layer that delegates execution to the specific intent classes defined within the `IceCubesAppIntents` target.

```mermaid
graph TD
    A[AppShortcutsProvider] --> B[AppShortcuts]
    B --> C[PostIntent]
    B --> D[InlinePostIntent]
    B --> E[InlinePostImageIntent]
    B --> F[PostImageIntent]
    B --> G[TabIntent]
```

## Integration Guidelines

### Adding New Shortcuts
To expose new functionality to Siri or Shortcuts:
1. **Define the Intent:** Create a new class conforming to `AppIntent` (e.g., `NewFeatureIntent`).
2. **Register the Shortcut:** Add a new `AppShortcut` entry to the `appShortcuts` array in `AppShortcuts.swift`.
3. **Define Phrases:** Provide diverse natural language phrases using `\(.applicationName)` to ensure the shortcut is discoverable via Siri.

### Best Practices
* **System Images:** Always provide a relevant `systemImageName` to ensure the shortcut is visually identifiable in the Shortcuts app.
* **Short Titles:** Keep `shortTitle` concise, as these appear in the Shortcuts gallery and user-created automation lists.
* **Intent Separation:** Distinguish between "Inline" intents (which perform actions in the background) and standard intents (which typically open the UI to allow user interaction).