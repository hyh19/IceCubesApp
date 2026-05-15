# Other — screenshots.pco

# Module: screenshots.pco

## Overview
The `screenshots.pco` module serves as the configuration and data definition layer for the application's automated screenshot generation system. It defines the visual templates, device frames, text overlays, and background styles used to produce marketing assets for various device form factors (e.g., iPhone 15 Pro, iPad Pro).

This module acts as a declarative schema, allowing the screenshot generation engine to render consistent, branded imagery across different locales and device sizes without requiring hard-coded UI logic.

## Data Architecture
The module is structured as a hierarchical JSON object that separates global design tokens from specific screenshot compositions.

### 1. Design Tokens (Palette)
The `template` object defines the visual identity used across all screenshots:
*   **Colors:** Named color definitions (e.g., `Basic Text`, `Basic Background`) mapped to specific RGBA values in the `kCGColorSpaceDisplayP3` or `kCGColorSpaceExtendedSRGB` color spaces.
*   **Fonts:** Typography settings, including font names (e.g., `ArialRoundedMTBold`, `SF Pro Display`) and base font sizes.

### 2. Composition Model
The screenshot generation is driven by a nested structure:
*   **Variants:** Top-level groupings that define specific sets of screenshots.
*   **Screenshot Groups:** Collections of screenshots categorized by device kind (e.g., `sixPointSevenInch`, `iPadPro`).
*   **Item Models:** The atomic units of a screenshot. Each `itemModel` contains:
    *   **Text:** Configuration for localized strings, including alignment, max lines, rotation, and shadow properties.
    *   **Device:** Frame configuration, including bezel style, scale, and "loupe" (magnification) effects.
    *   **Background:** Styling for the canvas, supporting both solid colors and complex linear gradients.

## Key Components

### Device Frames
The module supports dynamic device rendering. Each `device` object within an `itemModel` specifies:
*   **Bezel Name:** Maps to the physical device frame (e.g., "iPhone 15 Pro", "iPad Pro 11").
*   **Transformations:** Translation (x, y) and rotation values to position the device within the frame.
*   **Effects:** Configurable blur radii, shadow offsets, and border thicknesses to create a high-fidelity "floating" device look.

### Text Overlays
Text is treated as a first-class object with independent styling:
*   **Typography:** References the `paletteFontID` to ensure consistency.
*   **Layout:** Uses `translation` (x, y) for precise positioning and `alignment` (top, bottom, center) for responsive anchoring.
*   **Styling:** Supports advanced visual effects like stroke thickness, opacity, and drop shadows.

## Architecture Diagram

```mermaid
graph TD
    Root[Project Configuration] --> Variants[Variants]
    Variants --> Groups[Screenshot Groups]
    Groups --> Items[Item Models]
    Items --> Text[Text Configuration]
    Items --> Device[Device Frame]
    Items --> BG[Background Style]
    Root --> Palette[Design Palette]
    Palette --> Text
    Palette --> BG
```

## Integration
This module is intended to be consumed by a rendering engine (likely utilizing `CoreGraphics` or `SwiftUI` snapshots). 

*   **Input:** The `screenshots.pco` file is parsed to extract the `itemModels` for a specific `displayIndex`.
*   **Processing:** The rendering engine iterates through the `itemModels`, applying the `background` first, followed by the `device` frame, and finally the `text` overlays.
*   **Output:** The engine generates high-resolution image assets based on the `size` parameters defined in the variant.

## Developer Notes
*   **Adding New Devices:** To support a new device, add the device identifier to the `supportedKinds` array within the relevant `screenshotGroup`.
*   **Theming:** Global changes to the app's marketing look-and-feel should be performed by updating the `palette` section. This will propagate changes to all screenshots referencing those `paletteColorID` or `paletteFontID` values.
*   **Localization:** While the current file contains hard-coded text, the `localizedTextKey` field suggests that the system is designed to support dynamic string injection from a `.strings` or `.xcstrings` file.