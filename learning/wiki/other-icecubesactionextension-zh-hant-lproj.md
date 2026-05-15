# Other — IceCubesActionExtension-zh-Hant.lproj

# Module: IceCubesActionExtension-zh-Hant.lproj

## Overview
The `IceCubesActionExtension-zh-Hant.lproj` module provides localized string resources for the `IceCubesActionExtension` target. Specifically, it handles the Traditional Chinese (zh-Hant) localization for the extension's `Info.plist` file, ensuring that the extension appears correctly in the iOS/macOS system share sheet.

## Purpose
When a user interacts with the system share sheet to send content to Ice Cubes, the operating system displays the extension's name. This module ensures that for users with their system language set to Traditional Chinese, the extension is identified as **"在 Ice Cubes 中開啟"** (Open in Ice Cubes) rather than the default English bundle name.

## Key Components

### `InfoPlist.strings`
This is the primary and only file in this module. It maps the system-defined `CFBundleDisplayName` key to the localized string value.

*   **Key:** `CFBundleDisplayName`
*   **Value:** `"在 Ice Cubes 中開啟"`

## Integration
This module is part of the localization pipeline for the `IceCubesActionExtension` target. 

1.  **Build Process:** During the build process, Xcode includes this `.lproj` directory in the application bundle.
2.  **Runtime:** The system's `Info.plist` localization mechanism automatically detects the user's preferred language settings. If the device is set to Traditional Chinese, the system overrides the default `CFBundleDisplayName` defined in the extension's `Info.plist` with the value provided in this file.

## Architecture Diagram
The following diagram illustrates how the localization resource is resolved by the system at runtime:

```mermaid
graph TD
    A[System Language: zh-Hant] --> B[Info.plist]
    C[InfoPlist.strings (zh-Hant)] --> B
    B --> D[Displayed Name: 在 Ice Cubes 中開啟]
```

## Contributing
To update or add new localized keys for the Action Extension:
1.  Locate the `IceCubesActionExtension/zh-Hant.lproj/InfoPlist.strings` file.
2.  Add the required key-value pair using the format `"KEY" = "VALUE";`.
3.  Ensure the file is saved with UTF-16 encoding to maintain compatibility with the `genstrings` and `plutil` tools used by the build system.