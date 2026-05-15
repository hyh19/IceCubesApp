# Other — AlternateIcons-AppIconAlternate2.icon

# Module: AlternateIcons-AppIconAlternate2

## Overview
The `AppIconAlternate2` module defines the visual composition and rendering parameters for a specific alternate application icon. It utilizes a declarative JSON-based schema to define a layered vector composition, supporting dynamic appearance adjustments for light and dark modes.

## Configuration Schema
The module is defined by `icon.json`, which acts as a configuration manifest for the icon rendering engine. The structure is divided into three primary sections:

### 1. Global Background
The `fill` property defines the base canvas background using a `linear-gradient` in the `display-p3` color space:
*   **Start:** `0.49338, 0.09624, 0.75589` (Vibrant Purple)
*   **End:** `0.10553, 0.00332, 0.25763` (Deep Violet)

### 2. Layer Composition
The `groups` array contains the stack of SVG assets that form the icon. Each layer supports:
*   **Positioning:** Defined by `translation-in-points` and `scale` factors.
*   **Appearance Specializations:** Conditional overrides for `dark` mode, including:
    *   `fill-specializations`: Allows setting the fill to `none` in dark mode.
    *   `opacity-specializations`: Adjusts layer transparency (typically reducing from `0.9` to `0.8` in dark mode).
    *   `blend-mode-specializations`: Allows overriding blend modes (e.g., `normal`).

### 3. Platform Support
The `supported-platforms` key dictates how the icon is applied across the ecosystem:
*   **`squares`**: Set to `shared`, indicating compatibility with iOS/macOS standard square icon formats.
*   **`circles`**: Restricted to `watchOS`, ensuring the circular mask is applied correctly for Apple Watch targets.

## Rendering Architecture
The icon is rendered by an external engine that interprets the `icon.json` manifest. The engine processes the layers in the order defined in the `groups` array, applying transformations and specializations based on the current system environment (e.g., `UITraitCollection` appearance).

```mermaid
graph TD
    A[Icon Engine] --> B{Load icon.json}
    B --> C[Apply Background Gradient]
    B --> D[Iterate Layers]
    D --> E{Check Appearance}
    E -- Dark Mode --> F[Apply Specializations]
    E -- Light Mode --> G[Apply Defaults]
    F --> H[Composite Layers]
    G --> H
    H --> I[Final Icon Output]
```

## Contribution Guidelines
When modifying this module:
1.  **Asset Management:** Ensure all referenced `.svg` files are present in the `AppIconAlternate2.icon` directory.
2.  **Coordinate System:** Translation values are in points. Note that some layers (e.g., `Path copy 2`) utilize a `scale` factor of `1.1` to achieve specific visual emphasis.
3.  **Dark Mode Parity:** Always verify that any new layer added to the `groups` array includes appropriate `opacity-specializations` for the `dark` appearance to maintain visual consistency.
4.  **Validation:** Changes to the `fill` gradient must remain within the `display-p3` color space to ensure color accuracy on supported displays.