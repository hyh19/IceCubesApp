# Other — AlternateIcons-AppIconAlternate1.icon

# Module: AlternateIcons-AppIconAlternate1

## Overview
The `AppIconAlternate1.icon` module defines a custom, multi-layered visual configuration for an alternate application icon. It utilizes a declarative JSON schema to manage asset rendering, supporting dynamic appearance modes (Light, Dark, and Tinted) and platform-specific scaling.

## Architecture
The icon is composed of two primary `groups`, each containing a `puple_cube.png` layer. The rendering engine processes these groups sequentially, applying specific blend modes, translucency, and lighting effects based on the system's current `appearance` state.

### Rendering Flow
```mermaid
graph TD
    A[Icon Definition] --> B{Group 1: Base}
    A --> C{Group 2: Overlay}
    B --> B1[Layer: puple_cube]
    C --> C1[Layer: puple_cube]
    B1 --> D[Apply Specializations]
    C1 --> D
    D --> E[Final Composited Icon]
```

## Key Components

### 1. Fill Specializations
The module defines global and layer-specific color fills.
*   **Gradient Fill:** Uses a `linear-gradient` transition between `display-p3` (blue-ish) and `srgb` (purple-ish) for the base icon.
*   **Appearance Awareness:** The `fill-specializations` key allows the icon to switch to `system-dark` or specific `srgb` values when the system appearance changes.

### 2. Layer Configuration
Each group contains a `puple_cube` layer with distinct transformation properties:
*   **Group 1:** Features a scale of `1.24` and a `screen` blend mode with a solid white fill.
*   **Group 2:** Features a scale of `1.13` and a `screen` (or `lighten` in dark mode) blend mode with a vibrant pink/magenta fill.

### 3. Translucency and Glass Effects
Both groups utilize the `glass` property to enable material-like rendering. Translucency is dynamically adjusted via `translucency-specializations`:
*   **Standard Mode:** High translucency (0.87 in Group 1, 0.3 in Group 2).
*   **Tinted Mode:** Translucency is disabled (`enabled: false`) to ensure the icon remains legible when the system applies a global tint.

## Platform Support
The icon configuration is optimized for cross-platform deployment:
*   **watchOS:** Restricted to circular icon shapes.
*   **Shared:** Squares are supported across all other platforms, ensuring consistent branding.

## Integration Notes
*   **Asset Dependency:** This module relies on the presence of `puple_cube.png` in the asset catalog. Ensure this file is included in the target bundle.
*   **Tinted Mode:** When the system is in "Tinted" mode, the module overrides standard blend modes and translucency settings to ensure the icon adheres to system-wide color schemes.
*   **Modification:** To update the icon's color palette, modify the `fill-specializations` arrays. Ensure that any new colors include both `srgb` and `display-p3` definitions to maintain color accuracy across different display hardware.