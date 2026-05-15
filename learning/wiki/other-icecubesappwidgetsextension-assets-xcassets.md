# Other — IceCubesAppWidgetsExtension-Assets.xcassets

# Module: IceCubesAppWidgetsExtension Assets

## Overview
The `IceCubesAppWidgetsExtension-Assets.xcassets` module serves as the centralized asset catalog for the IceCubes widget extension. It manages the visual identity and theming resources required for rendering widgets on the iOS Home Screen and Lock Screen.

## Key Components

### 1. AccentColor (`AccentColor.colorset`)
Defines the primary brand color used across the widget interface.
*   **Color Space:** Display P3
*   **Values:** Red: 0.675, Green: 0.267, Blue: 0.859
*   **Usage:** Typically applied to UI elements that require brand consistency, such as buttons, active states, or primary text highlights within the widget views.

### 2. WidgetBackground (`WidgetBackground.colorset`)
Provides a dynamic background color that adapts to the system's appearance settings.
*   **Light Mode:** A neutral light gray/off-white (`#F0F2F2`).
*   **Dark Mode:** A deep, dark charcoal (`#111522`).
*   **Implementation:** Uses the `luminosity` appearance trait to ensure the widget maintains high contrast and readability regardless of the user's system theme.

### 3. AppIcon (`AppIcon.appiconset`)
Contains the configuration for the widget extension's icon.
*   **Size:** 1024x1024
*   **Platform:** iOS Universal
*   **Purpose:** Used by the system to represent the widget extension in the widget gallery and configuration menus.

## Architecture & Integration

This module acts as a static resource provider. It does not contain executable logic but is referenced by the SwiftUI views within the `IceCubesAppWidgetsExtension` target.

```mermaid
graph TD
    A[Widget Views] -->|References| B(AccentColor)
    A -->|References| C(WidgetBackground)
    D[Widget Configuration] -->|References| E(AppIcon)
    
    subgraph Assets.xcassets
    B
    C
    E
    end
```

## Developer Guidelines

*   **Adding Assets:** When adding new assets (images or colors), ensure they are added to this specific `.xcassets` folder to maintain the separation between the main app bundle and the widget extension bundle.
*   **Theming:** Always define both light and dark mode variants for colors in `WidgetBackground` to ensure the widget remains compliant with iOS Human Interface Guidelines for dark mode support.
*   **Referencing:** Assets should be accessed via standard `Color("Name")` or `Image("Name")` initializers within the SwiftUI view hierarchy of the extension. Do not hardcode hex values in the Swift source files; always pull from this catalog to ensure centralized design updates.