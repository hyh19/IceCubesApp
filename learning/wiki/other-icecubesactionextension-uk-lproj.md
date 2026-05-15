# Other — IceCubesActionExtension-uk.lproj

# Module: IceCubesActionExtension-uk.lproj

## Overview
The `IceCubesActionExtension-uk.lproj` module provides Ukrainian localization strings for the `IceCubesActionExtension`. This extension allows users to share content from other applications directly into the Ice Cubes app via the iOS Share Sheet.

## Purpose
This module ensures that the Action Extension is presented with a localized, user-friendly name when the system displays it in the share menu for users with their device language set to Ukrainian.

## Key Components

### `InfoPlist.strings`
The primary file in this module is `InfoPlist.strings`. It maps the system-defined `CFBundleDisplayName` key to the localized string required for the Ukrainian locale.

*   **Key:** `CFBundleDisplayName`
*   **Value:** `"Open in Ice Cubes"` (localized as `"Відкрити в Ice Cubes"`)

## Integration
This module is part of the localization bundle for the `IceCubesActionExtension` target. When the iOS system loads the extension, it checks the `uk.lproj` directory to resolve the display name based on the user's preferred language settings.

### Architecture
The relationship between the extension and its localization resources is as follows:

```mermaid
graph LR
    A[IceCubesActionExtension] --> B[uk.lproj]
    B --> C[InfoPlist.strings]
    C --> D("CFBundleDisplayName: Відкрити в Ice Cubes")
```

## Developer Notes
*   **Adding New Keys:** If additional UI elements within the Action Extension require localization, add the corresponding keys to this `InfoPlist.strings` file or create a `Localizable.strings` file within the same `uk.lproj` directory.
*   **Build System:** Ensure that the `uk.lproj` folder is included in the "Copy Bundle Resources" build phase of the `IceCubesActionExtension` target to ensure the strings are bundled correctly during compilation.
*   **Testing:** To verify this localization, change the "App Language" in the Xcode Scheme settings to "Ukrainian" and trigger the Share Sheet from a host application to observe the localized display name.