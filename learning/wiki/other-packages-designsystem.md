# Other — Packages-DesignSystem

# DesignSystem Module

The `DesignSystem` module serves as the centralized UI foundation for the application. It encapsulates shared visual components, design tokens (colors, typography), and third-party UI integrations, ensuring a consistent look and feel across the iOS and visionOS platforms.

## Architecture & Dependencies

The module is built using Swift 6.0 language mode and enforces `MainActor` isolation by default to ensure thread-safe UI updates. It acts as a bridge between core business logic and the presentation layer.

### Dependency Graph

```mermaid
graph TD
    DS[DesignSystem] --> Models[Models]
    DS --> Env[Env]
    DS --> Nuke[Nuke / NukeUI]
    DS --> EmojiText[EmojiText]
    DS --> Gifu[Gifu]
```

*   **Models**: Provides the data structures that the UI components render.
*   **Env**: Supplies environment-specific configurations and feature flags.
*   **Nuke/NukeUI**: Handles high-performance image loading and caching.
*   **EmojiText**: Manages the rendering of custom emoji sets within text views.
*   **Gifu**: Provides support for high-performance GIF rendering.

## Key Components

### Design Tokens
The module manages visual assets via `Resources/Colors.xcassets`. 
*   **Semantic Colors**: Uses system-referenced colors (e.g., `labelColor`) to ensure proper adaptation to light and dark mode appearances.
*   **Usage**: Developers should access these assets through the `DesignSystem` bundle to maintain consistency.

### Third-Party Integration
The `DesignSystem` abstracts complex UI behaviors by wrapping external libraries:
1.  **Image Handling**: Uses `NukeUI` for asynchronous image loading, providing a unified interface for remote assets.
2.  **Rich Text**: Integrates `EmojiText` to support platform-specific emoji rendering, which is critical for social-media-style content.
3.  **Animation**: Utilizes `Gifu` for efficient GIF playback, preventing memory spikes common with standard `UIImage` animations.

## Development Guidelines

### Adding New Components
When adding new UI components to this module:
1.  **Isolation**: Ensure all views are marked with `@MainActor` to comply with the module's default isolation settings.
2.  **Platform Support**: The module targets `iOS 18.0+` and `visionOS 1.0+`. Use `#if os(...)` blocks only if a component is strictly platform-specific; otherwise, prefer adaptive SwiftUI modifiers.
3.  **Localization**: The module is configured with `defaultLocalization: "en"`. Ensure all user-facing strings are localized within the `DesignSystem` bundle.

### Integration with Other Modules
*   **Feature Modules**: Should depend on `DesignSystem` to access shared components.
*   **Business Logic**: Should remain agnostic of `DesignSystem`. If a view model requires UI-specific data, define a protocol in the `Models` module that the `DesignSystem` components can consume.

### Swift 6 Concurrency
This module strictly enforces Swift 6 concurrency. Avoid using global variables or non-isolated static properties. All state management within views should utilize standard SwiftUI property wrappers (`@State`, `@Binding`, `@Environment`) which are compatible with the `MainActor` isolation requirement.