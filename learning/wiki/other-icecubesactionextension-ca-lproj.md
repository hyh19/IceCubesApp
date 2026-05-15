# Other — IceCubesActionExtension-ca.lproj

# Module: IceCubesActionExtension-ca.lproj

## Overview
The `IceCubesActionExtension-ca.lproj` module provides Catalan localization support for the `IceCubesActionExtension` target. It ensures that the Action Extension, which allows users to share content directly to the Ice Cubes app from other applications, displays localized strings to Catalan-speaking users.

## Purpose
This module is responsible for mapping system-defined keys to their Catalan translations. Specifically, it defines the display name of the extension as it appears in the iOS/macOS share sheet.

## Key Components

### `InfoPlist.strings`
This is the primary and only file within this module. It contains the key-value pairs required by the system to localize the extension's metadata.

*   **Key:** `CFBundleDisplayName`
*   **Value:** `"Obre a Ice Cubes"`

When the system loads the `IceCubesActionExtension`, it checks the user's preferred language settings. If Catalan is selected, the system overrides the default display name with the value provided in this file.

## Integration
This module is integrated into the `IceCubesActionExtension` target via the standard Xcode localization pipeline.

### Localization Flow
```mermaid
graph LR
    A[System Locale: ca] --> B(InfoPlist.strings)
    B --> C{CFBundleDisplayName}
    C --> D[Share Sheet UI]
```

1.  **Build Time:** Xcode includes the `.lproj` directory in the application bundle.
2.  **Runtime:** The iOS/macOS operating system detects the `ca` (Catalan) locale.
3.  **UI Rendering:** The system reads `InfoPlist.strings` to populate the extension's label in the share sheet, ensuring the user sees "Obre a Ice Cubes" instead of the default English string.

## Contributing
To update or add new localized strings for the Catalan version of the Action Extension:

1.  Locate the `InfoPlist.strings` file within the `IceCubesActionExtension/ca.lproj` directory.
2.  Add or modify the key-value pairs using the format `"KEY" = "VALUE";`.
3.  Ensure that any new keys added here are also present in the `Base` localization to prevent missing string errors.
4.  Verify the changes by changing the "App Language" in the Xcode Scheme settings to "Catalan" and running the extension in the simulator.