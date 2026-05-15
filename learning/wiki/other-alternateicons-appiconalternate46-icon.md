# Other — AlternateIcons-AppIconAlternate46.icon

# Module: AlternateIcons-AppIconAlternate46

## Overview
The `AppIconAlternate46` module defines the visual composition and rendering parameters for a specific alternate application icon. It utilizes a layered, glass-morphism-inspired design based on the `puple_cube.png` asset, featuring dynamic color fills and scaling transformations.

## Architecture
The icon is constructed as a stack of four distinct groups, each applying unique transformations to the base `puple_cube` image. The rendering engine processes these groups sequentially to create a depth-effect composition.

```mermaid
graph TD
    Root[icon.json] --> G1[Group 1: Base/Background]
    Root --> G2[Group 2: Mid-Layer]
    Root --> G3[Group 3: Mid-Layer]
    Root --> G4[Group 4: Foreground]
    G1 & G2 & G3 & G4 --> Layer[puple_cube.png]
```

## Key Components

### 1. Layer Composition
Each group utilizes the `puple_cube.png` asset with specific overrides:
*   **Scaling:** The icon uses a progressive scaling strategy (1.24x, 1.13x, 1.02x, 0.92x) to create a sense of perspective and depth.
*   **Glass Effect:** Every layer has `glass: true` enabled, utilizing `blur-material: 1` to simulate frosted glass surfaces.
*   **Lighting & Shadow:** Each group is configured with `lighting: "individual"` and `shadow: { kind: "layer-color" }`, ensuring that each layer casts a distinct shadow relative to its position.

### 2. Appearance Specializations
The module is designed to adapt to system-level appearance changes:
*   **Dark Mode:** Specific `fill-specializations` are provided for dark mode, shifting colors to higher-contrast `display-p3` values to maintain visibility against dark backgrounds.
*   **Tinted Mode:** The icon supports the system "Tinted" appearance. When active, the `blend-mode` defaults to `normal` or `automatic`, and `translucency` values are adjusted (ranging from 0.1 to 0.7) to ensure the icon remains legible when the system applies a global tint.

### 3. Color Palette
The icon utilizes a vibrant, high-saturation palette defined in `display-p3` color space:
*   **Primary Gradient:** A linear gradient transition from deep purple (`0.67, 0.26, 0.85`) to a dark navy (`0.11, 0.12, 0.22`).
*   **Layer Fills:** Individual layers use solid fills ranging from magenta/pink to orange and yellow, providing a warm, multi-tonal aesthetic.

## Platform Support
*   **Squares (iOS/macOS):** Shared implementation.
*   **Circles (watchOS):** Explicitly supported via the `circles` platform configuration.

## Integration Notes
*   **Asset Dependency:** This module strictly requires `puple_cube.png` to be present in the asset catalog.
*   **Rendering:** The `icon.json` is consumed by the system's icon rendering pipeline. Changes to `scale` or `fill-specializations` will immediately reflect in the icon's appearance upon the next build/re-render cycle.
*   **Extensibility:** To add a new layer, append a new object to the `groups` array, ensuring that `blur-material-specializations` and `translucency-specializations` are defined to maintain consistency with the existing glass-morphism style.