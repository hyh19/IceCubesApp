# Other — IceCubesActionExtension-ko.lproj

# Module: IceCubesActionExtension-ko.lproj

## Overview
The `IceCubesActionExtension-ko.lproj` module provides localization support for the `IceCubesActionExtension` target, specifically targeting the Korean (`ko`) language. It ensures that the Action Extension's user-facing metadata is correctly localized when the system language is set to Korean.

## Purpose
iOS Action Extensions require a `CFBundleDisplayName` defined in their `InfoPlist.strings` file to appear correctly in the system share sheet. This module provides the Korean translation for the extension's display name, ensuring a native experience for Korean-speaking users.

## Key Components

### `InfoPlist.strings`
This is the primary and only file within this module. It maps the system-defined `CFBundleDisplayName` key to the localized string:

*   **Key:** `CFBundleDisplayName`
*   **Value:** `"Ice Cubes에서 열기"` (Open in Ice Cubes)

## Integration
This module is part of the `IceCubesActionExtension` bundle. During the build process, the Xcode build system automatically selects the appropriate `.lproj` directory based on the user's device language settings.

### Architecture Context
The following diagram illustrates how the localization module integrates with the extension target:

```mermaid
graph TD
    A[IceCubesActionExtension] --> B[InfoPlist.strings]
    B --> C{ko.lproj}
    B --> D{en.lproj}
    B --> E{...}
```

## Developer Notes
*   **Adding New Keys:** If additional keys (such as `NSHumanReadableDescription`) are added to the base `Info.plist` of the Action Extension, they must be added to this file to maintain full localization coverage.
*   **Testing:** To verify this localization, change the "App Language" in the Xcode Scheme settings to "Korean" and trigger the Action Extension from the system share sheet.
*   **Encoding:** Ensure this file is saved with `UTF-16` encoding with a byte order mark (BOM) or `UTF-8` to prevent character rendering issues in the iOS system UI.