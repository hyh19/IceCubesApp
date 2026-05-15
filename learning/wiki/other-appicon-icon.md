# Other — AppIcon.icon

# Module: AppIcon.icon

## Overview
The `AppIcon.icon` module defines the declarative configuration for the application's adaptive icon system. It utilizes a JSON-based schema to manage multi-layered icon rendering, supporting dynamic appearance changes (Light, Dark, and Tinted modes) across different platforms.

## Configuration Structure
The `icon.json` file acts as the source of truth for the icon's visual composition. It is structured into global settings and a collection of rendering groups.

### 1. Global Specializations
The root `fill-specializations` define the base system-level color behavior:
*   **Default:** `system-light`
*   **Dark Appearance:** `system-dark`

### 2. Rendering Groups
The icon is composed of multiple `groups`, each representing a distinct visual layer or component. Each group contains:
*   **Layers:** A list of image assets (e.g., `puple_cube.png`) with specific `position` (scale and translation) and `glass` effects.
*   **Specializations:** Conditional overrides for `blur-material`, `translucency`, and `blend-mode` based on the current system `appearance`.
*   **Lighting & Effects:** Global flags for `specular` highlights and `shadow` configurations (using `layer-color` kind).

## Appearance Handling
The module supports three primary appearance states, which trigger specific overrides throughout the JSON structure:

| Appearance | Behavior |
| :--- | :--- |
| **Light** | Uses default values defined in the root and group objects. |
| **Dark** | Applies `system-dark` fills and specific `lighten` blend modes. |
| **Tinted** | Disables translucency and applies `automatic` fill gradients or solid colors. |

## Architecture Diagram
The following diagram illustrates the hierarchy of the icon rendering pipeline:

```mermaid
graph TD
    Root[icon.json] --> Global[Global Specializations]
    Root --> Groups[Rendering Groups]
    Groups --> Layer[Layer Definition]
    Groups --> Specialization[Appearance Specializations]
    Layer --> Asset[Image Asset: puple_cube.png]
    Layer --> Transform[Scale/Translation]
```

## Platform Support
The `supported-platforms` key dictates how the icon is rendered across the Apple ecosystem:
*   **watchOS:** Restricted to circular icon masks.
*   **Shared:** Uses standard square assets for all other platforms (iOS, macOS, etc.).

## Integration Notes
*   **Asset Management:** All `image-name` references (e.g., `puple_cube.png`) must exist within the same bundle as the `icon.json` file.
*   **Extensibility:** To add a new visual layer, append a new object to the `groups` array. Ensure that `translucency-specializations` are defined for both standard and `tinted` appearances to maintain visual consistency.
*   **Color Spaces:** The module supports both `srgb` and `display-p3` color definitions, allowing for high-fidelity color reproduction on supported displays.