# Other — IceCubesActionExtension-pl.lproj

# Module: IceCubesActionExtension-pl.lproj

## Overview
The `IceCubesActionExtension-pl.lproj` module provides localized string resources for the `IceCubesActionExtension` target, specifically targeting the Polish (`pl`) language. This module ensures that the Action Extension, which allows users to share content directly to the Ice Cubes app from other applications, displays a user-friendly, localized name in the iOS/macOS share sheet.

## Purpose
When a user invokes the system share sheet, the operating system displays the `CFBundleDisplayName` defined in the extension's `InfoPlist.strings` file. By providing a Polish localization, the app ensures a native experience for Polish-speaking users, replacing the default bundle name with a descriptive action-oriented label.

## Key Components

### `InfoPlist.strings`
This is the primary and only file within this module. It maps the system-defined `CFBundleDisplayName` key to the localized string value.

*   **Key:** `CFBundleDisplayName`
*   **Value:** `"Otwórz w Ice Cubes"` (Polish for "Open in Ice Cubes")

## Integration
This module is integrated into the build process via the Xcode project's localization system. 

1.  **Localization Pipeline:** The `InfoPlist.strings` file is placed within the `pl.lproj` directory. Xcode automatically detects this directory structure and includes it in the `IceCubesActionExtension` bundle during the compilation phase.
2.  **System Resolution:** At runtime, the iOS/macOS system checks the user's preferred language settings. If the device is set to Polish, the system automatically resolves the `CFBundleDisplayName` from this specific file rather than the base `InfoPlist.strings`.

## Architecture Diagram
The following diagram illustrates how the localization resource is resolved by the system:

```mermaid
graph TD
    A[System Share Sheet] --> B{Language Settings}
    B -- "Polish" --> C[IceCubesActionExtension-pl.lproj]
    B -- "Other" --> D[Base/Other .lproj]
    C --> E[CFBundleDisplayName: 'Otwórz w Ice Cubes']
```

## Contributing
To update or add new localized strings for the Action Extension:

1.  Navigate to the `IceCubesActionExtension/pl.lproj/` directory.
2.  Modify the `InfoPlist.strings` file using standard key-value pair syntax: `"KEY" = "VALUE";`.
3.  Ensure that any new keys added here are also present in the `Base` localization to prevent missing string errors.
4.  Verify the change by switching the simulator or device language to Polish and triggering the share sheet from a third-party app.