# Other — Packages-MediaUI

# MediaUI Module

## Overview
The `MediaUI` module serves as the centralized UI component library for media-related features within the application. It acts as a bridge between raw data models and the application's design language, providing reusable SwiftUI views and modifiers specifically tailored for media consumption and interaction.

## Architecture
`MediaUI` is designed as a leaf-level feature module. It consumes domain-specific data structures from the `Models` package and visual primitives from the `DesignSystem` package to ensure consistent styling across all media interfaces.

### Dependency Graph
```mermaid
graph LR
    MediaUI --> Models
    MediaUI --> DesignSystem
```

## Technical Specifications
- **Swift Language Mode:** 6.0
- **Concurrency Model:** Default isolation to `MainActor`. All UI-related operations and state updates within this module are implicitly isolated to the main thread, ensuring thread safety for view updates.
- **Minimum Platforms:** iOS 18.0, visionOS 1.0.

## Integration
To utilize `MediaUI` in a feature module, add it to your `Package.swift` dependencies and target requirements:

```swift
.target(
  name: "FeatureModule",
  dependencies: [
    .product(name: "MediaUI", package: "MediaUI")
  ]
)
```

## Design Principles
1. **Consistency:** All components must utilize the `DesignSystem` for typography, color palettes, and spacing.
2. **Data-Driven:** Components should be initialized with models defined in the `Models` package. Avoid passing raw primitives where a domain model is available.
3. **MainActor Safety:** By enforcing `defaultIsolation(MainActor.self)` at the target level, the module prevents common data-race issues when updating view state from background tasks.

## Development Guidelines
- **Localization:** The module supports `en` as the default localization. When adding new user-facing strings, ensure they are added to the `Localizable.strings` file within the module bundle.
- **Previewing:** Use the `DesignSystem` preview wrappers to test components in both iOS and visionOS environments to ensure layout responsiveness across platforms.
- **Extensibility:** If a new media type is introduced, extend the existing view hierarchy rather than creating parallel UI components to maintain a unified look and feel.