# Other — IceCubesActionExtension-en.lproj

# Module: IceCubesActionExtension-en.lproj

## Overview
The `IceCubesActionExtension-en.lproj` module provides localized string resources for the `IceCubesActionExtension` target. Its primary purpose is to define the user-facing display name for the Action Extension, which appears in the iOS/macOS system share sheet or action menu.

## Purpose
This module ensures that when a user interacts with the system-level action menu to share content to Ice Cubes, the extension is identified clearly as "Open in Ice Cubes." By isolating this string in a `.strings` file, the application supports localization and maintains a clean separation between UI labels and implementation logic.

## Key Components

### `InfoPlist.strings`
This file contains the key-value pairs used by the system to override the default bundle display name defined in the `Info.plist`.

*   **Key:** `CFBundleDisplayName`
*   **Value:** `"Open in Ice Cubes"`

## Integration
The Action Extension target references this file to populate its metadata. When the system loads the extension, it reads the `InfoPlist.strings` file corresponding to the user's current locale (in this case, English) to determine the label displayed to the user.

### Architecture Diagram
The following diagram illustrates how the system interacts with the localization resources:

```mermaid
graph LR
    System[iOS/macOS System] -->|Loads| Extension[IceCubesActionExtension]
    Extension -->|Reads| Strings[InfoPlist.strings]
    Strings -->|Provides| Label["'Open in Ice Cubes'"]
```

## Developer Notes
*   **Localization:** To support additional languages, create a corresponding `.lproj` directory (e.g., `fr.lproj`, `es.lproj`) and include an `InfoPlist.strings` file with the translated `CFBundleDisplayName`.
*   **Modification:** If the branding or the action's intent changes, update the value in this file. Changes to `CFBundleDisplayName` do not require code changes in the extension's Swift logic, as the system handles the mapping automatically during the bundle loading process.
*   **Constraints:** Keep the display name concise to ensure it fits within the UI constraints of the system share sheet across different device sizes.