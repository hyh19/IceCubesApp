# Other — IceCubesActionExtension-en-GB.lproj

# Module: IceCubesActionExtension-en-GB.lproj

## Overview
The `IceCubesActionExtension-en-GB.lproj` module is a localization resource bundle for the `IceCubesActionExtension` target. It provides localized string definitions for the British English (`en-GB`) locale, specifically targeting the `InfoPlist.strings` file.

## Purpose
This module ensures that the Action Extension appears with a user-friendly, localized name when displayed in the iOS/macOS system share sheet or action menu. By isolating these strings in a `.lproj` directory, the application maintains a clean separation between functional code and user-facing interface text, facilitating multi-language support.

## Key Components

### `InfoPlist.strings`
This file contains the key-value pairs used by the system to override default bundle metadata.

*   **Key:** `CFBundleDisplayName`
*   **Value:** `"Open in Ice Cubes"`

When the system loads the `IceCubesActionExtension` for a user with their device language set to British English, it references this file to display "Open in Ice Cubes" as the extension's name in the UI, rather than the raw bundle identifier.

## Integration
This module is part of the standard iOS/macOS localization pipeline. It does not contain executable code and has no internal or outgoing dependencies.

### Build Process
During the build process, Xcode compiles the `.strings` file into a binary format (`.stringsdict` or binary `.strings`) and places it within the `IceCubesActionExtension.appex` bundle under the `en-GB.lproj` directory. The system's `Bundle` APIs automatically resolve these strings at runtime based on the user's preferred language settings.

## Architecture
The relationship between the extension and its localization resources is strictly hierarchical:

```mermaid
graph TD
    A[IceCubesActionExtension] --> B[en-GB.lproj]
    B --> C[InfoPlist.strings]
    A --> D[Other .lproj folders]
```

## Contributing
To update the display name for the British English locale:
1. Navigate to `IceCubesActionExtension/en-GB.lproj/InfoPlist.strings`.
2. Modify the value associated with `CFBundleDisplayName`.
3. Ensure the file remains encoded in UTF-16 or UTF-8 to prevent character rendering issues in the system UI.
4. No code changes are required in the Swift source files, as the system handles the lookup automatically.