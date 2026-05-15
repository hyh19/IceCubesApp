# Other — IceCubesActionExtension-be.lproj

# Module: IceCubesActionExtension-be.lproj

## Overview
The `IceCubesActionExtension-be.lproj` module provides localized string resources for the `IceCubesActionExtension` target, specifically targeting the Belarusian (`be`) locale. This module ensures that the Action Extension, which allows users to share content directly to the Ice Cubes app from other applications, displays a user-friendly, localized name in the system share sheet.

## Purpose
When a user invokes the system share sheet in iOS/macOS, the operating system displays the `CFBundleDisplayName` defined in the extension's `InfoPlist.strings` file. This module provides the Belarusian translation for this display name, ensuring a native experience for Belarusian-speaking users.

## Key Components

### `InfoPlist.strings`
This is the primary and only file within this module. It maps the system-defined key `CFBundleDisplayName` to the localized string:

*   **Key:** `CFBundleDisplayName`
*   **Value:** `"Адчыні ў Ice Cubes"` (Open in Ice Cubes)

## Integration and Localization
This module is part of the standard iOS/macOS localization bundle structure. The system automatically selects this file when the user's device language is set to Belarusian.

### Directory Structure
```text
IceCubesActionExtension/
└── be.lproj/
    └── InfoPlist.strings
```

## How it Works
1.  **System Lookup:** When the `IceCubesActionExtension` is loaded by the system, the OS checks the `Info.plist` for the extension.
2.  **Localization Resolution:** The system looks for an `InfoPlist.strings` file within the `be.lproj` directory.
3.  **String Substitution:** The system replaces the default `CFBundleDisplayName` (defined in the main `Info.plist`) with the value found in this localized file.

## Contribution Guidelines
To update or correct the Belarusian translation:
1.  Navigate to `IceCubesActionExtension/be.lproj/InfoPlist.strings`.
2.  Modify the value associated with `"CFBundleDisplayName"`.
3.  Ensure the file remains encoded in UTF-16 or UTF-8 to prevent character rendering issues.
4.  Verify the change by setting the iOS Simulator or device language to Belarusian and triggering the share sheet.