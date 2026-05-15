# Other — IceCubesActionExtension-zh-Hans.lproj

# Module: IceCubesActionExtension-zh-Hans.lproj

## Overview
The `IceCubesActionExtension-zh-Hans.lproj` module provides localized string resources for the `IceCubesActionExtension` target. Specifically, it handles the Simplified Chinese (`zh-Hans`) localization for the extension's display name as it appears in the iOS/macOS system share sheet or action menu.

## Purpose
When a user interacts with the system share sheet to send content to Ice Cubes, the `IceCubesActionExtension` is invoked. This module ensures that the extension is presented to the user with a culturally appropriate label, improving the user experience for Simplified Chinese speakers.

## Key Components

### `InfoPlist.strings`
This file contains the key-value pairs used by the system to override the default `CFBundleDisplayName` defined in the extension's `Info.plist`.

*   **Key:** `CFBundleDisplayName`
*   **Value:** `"在 Ice Cubes 中打开"` (Open in Ice Cubes)

## Integration
This module is part of the localization bundle structure required by Apple's `NSBundle` localization system. 

### How it works
1.  **System Lookup:** When the `IceCubesActionExtension` is loaded, the system checks the user's preferred language settings.
2.  **Resource Resolution:** If the user's language is set to Simplified Chinese, the system looks into the `zh-Hans.lproj` directory.
3.  **Override:** The system reads the `InfoPlist.strings` file and replaces the generic `CFBundleDisplayName` with the localized string provided in this module.

### Architecture Diagram
```mermaid
graph LR
    A[System Share Sheet] --> B{Localization Lookup}
    B --> C[zh-Hans.lproj/InfoPlist.strings]
    C --> D[Display: 在 Ice Cubes 中打开]
```

## Contribution Guidelines
*   **Adding Translations:** If you need to update the display name, modify the string value within `InfoPlist.strings`. Ensure the file remains UTF-16 encoded to prevent character corruption.
*   **Adding New Languages:** To support additional languages, create a new `.lproj` directory (e.g., `fr.lproj`, `es.lproj`) and include a corresponding `InfoPlist.strings` file with the translated `CFBundleDisplayName`.
*   **Validation:** After modifying the string, verify the change by running the app on a simulator set to the corresponding language region.