# Other — IceCubesActionExtension-eu.lproj

# Module: IceCubesActionExtension-eu.lproj

## Overview
The `IceCubesActionExtension-eu.lproj` module provides Basque (Euskara) localization strings for the `IceCubesActionExtension`. This extension allows users to share content from other applications directly into the Ice Cubes app via the iOS/macOS Share Sheet.

## Purpose
This module ensures that the Action Extension is presented with a localized user interface for Basque-speaking users. Specifically, it defines the display name of the extension as it appears in the system's share menu.

## Key Components

### `InfoPlist.strings`
This file contains the key-value pairs used by the system to localize the extension's metadata.

*   **`CFBundleDisplayName`**: Set to `"Ireki Ice Cubes-en"`. This is the label displayed to the user when they invoke the share sheet and select the Ice Cubes extension.

## Architecture and Integration
The module acts as a resource bundle. During the build process, the system's localization engine maps the `eu` (Basque) locale to this directory. When the host application or the system requests the display name for the extension, the `Bundle` object automatically resolves the string from this file based on the user's preferred language settings.

### Dependency Flow
The module is a passive resource dependency. It does not contain executable code and does not interact with the core logic of the `IceCubesActionExtension`.

```mermaid
graph LR
    System[iOS/macOS System] -->|Requests Localization| Bundle[IceCubesActionExtension Bundle]
    Bundle -->|Loads| Strings[InfoPlist.strings (eu)]
    Strings -->|Provides| Label["'Ireki Ice Cubes-en'"]
```

## Contributing
To update or add new localized strings for the Basque locale:
1. Navigate to `IceCubesActionExtension/eu.lproj/`.
2. Edit `InfoPlist.strings` using standard `key = "value";` syntax.
3. Ensure that any new keys added here are also present in the `Base` (English) `InfoPlist.strings` file to prevent missing string errors at runtime.
4. No recompilation of logic is required, as this is a resource-only module.