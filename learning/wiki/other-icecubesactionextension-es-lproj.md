# Other — IceCubesActionExtension-es.lproj

# Module: IceCubesActionExtension-es.lproj

## Overview
The `IceCubesActionExtension-es.lproj` module provides Spanish localization strings for the `IceCubesActionExtension` target. This extension allows users to share content from other applications directly into the Ice Cubes app via the iOS Share Sheet.

## Purpose
This module ensures that the Action Extension is presented with a localized name in the iOS system interface for Spanish-speaking users. By providing a specific `CFBundleDisplayName`, the app maintains a consistent and professional user experience across different system locales.

## Key Components

### `InfoPlist.strings`
This file contains the key-value pairs used by the system to override the default display name of the extension bundle.

*   **Key:** `CFBundleDisplayName`
*   **Value:** `"Abrir en Ice Cubes"`

When the iOS system loads the `IceCubesActionExtension`, it checks the user's preferred language settings. If Spanish is selected, the system replaces the default bundle name with the value defined in this file.

## Integration
This module is part of the localization infrastructure for the `IceCubesActionExtension` target. It does not contain executable code and has no dependencies on other modules.

### Localization Architecture
The following diagram illustrates how the system resolves the display name for the extension:

```mermaid
graph TD
    A[iOS Share Sheet] --> B{System Locale}
    B -- Spanish --> C[IceCubesActionExtension-es.lproj]
    B -- Default --> D[Base/English Info.plist]
    C --> E[CFBundleDisplayName: Abrir en Ice Cubes]
    D --> F[CFBundleDisplayName: Open in Ice Cubes]
```

## Contributing
To update or add new localized strings for the Action Extension:

1.  Navigate to the `IceCubesActionExtension/es.lproj/` directory.
2.  Modify `InfoPlist.strings` to update existing keys or add new ones (e.g., `CFBundleShortVersionString` if needed).
3.  Ensure that any new keys added here are also present in the `Base` localization to prevent missing string errors.
4.  Verify the changes by changing the "App Language" in the Xcode Scheme settings to "Spanish" and running the extension target.