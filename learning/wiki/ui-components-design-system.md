# UI Components & Design System

# UI Components & Design System

The `DesignSystem` module provides the foundational visual language, theming engine, and reusable UI components for the application. It abstracts platform-specific styling, manages dynamic color schemes, and provides standardized layout primitives to ensure a consistent user experience across iOS, macOS, and visionOS.

## Theming Engine

The theming system is built around the `@Observable` `Theme` class, which acts as the single source of truth for visual state.

### Core Concepts
*   **`Theme`**: A `@MainActor` singleton that manages active colors, fonts, and layout preferences. It persists state using `ThemeStorage` (backed by `UserDefaults` via `@AppStorage`).
*   **`ColorSet`**: A protocol defining the required color palette (tint, backgrounds, labels). The system ships with multiple predefined sets (e.g., `IceCube`, `Desert`, `Nemesis`, `Threads`).
*   **`ThemeApplier`**: A `ViewModifier` that injects the theme into the view hierarchy. It automatically handles `UIWindow` tinting, status bar colors, and `UIUserInterfaceStyle` overrides to ensure the app's visual identity remains consistent even when interacting with native UIKit components.

### Dynamic Theming Flow
```mermaid
graph TD
    A[ThemeApplier] -->|onAppear/onChange| B(Theme)
    B -->|setColor| C[ColorSet]
    B -->|setWindowTint| D[UIKit Windows]
    B -->|setBarsColor| E[UINavigationBar]
```

## Typography
The module extends `Font` and `UIFont` to provide a scalable, theme-aware typography system.
*   **Scaled Fonts**: Use `Font.scaledBody`, `Font.scaledHeadline`, etc., to respect user-defined font size scales (`Theme.fontSizeScale`).
*   **Custom Fonts**: The `FontPicker` component allows users to select system-installed fonts, which are then serialized and stored in `Theme`.
*   **Rounded Variants**: `UIFont.rounded()` provides a convenient way to apply the rounded design variant to standard system fonts.

## Reusable UI Components

### Avatars
The `AvatarView` handles image loading (via `Nuke`) and display. It supports:
*   **Adaptive Sizing**: Predefined `FrameConfig` constants (e.g., `.account`, `.status`, `.badge`).
*   **Shape Control**: Toggles between circular and rounded-rect shapes based on `Theme.avatarShape`.
*   **Animation**: Integration with `GifView` to render animated avatars when enabled in preferences.

### Layout & Modifiers
*   **`withCardBackground`**: Applies a consistent card-like appearance with glass-effect (on iOS 26+) or stroke-based styling (on older versions).
*   **`if` Modifier**: A functional extension to `View` that allows for conditional view modifiers without breaking the builder chain.
*   **`LazyResizableImage`**: A wrapper around `Nuke`'s `LazyImage` that uses `GeometryReader` to dynamically update the `ImageProcessor.Resize` target, optimizing memory usage in lists.

### Specialized Views
*   **`EmojiTextApp`**: Renders text containing custom emojis by mapping `Models.Emoji` to `EmojiText` components.
*   **`ToastOverlayView`**: A global overlay for displaying transient notifications, managed by the `ToastCenter` environment object.
*   **`ScrollToView`**: A helper view used to anchor scroll positions, essential for "scroll-to-top" functionality in long lists.

## Integration Guidelines

### Applying the Theme
To apply the design system to your view hierarchy, use the `.applyTheme()` modifier at the root of your scene:

```swift
WindowGroup {
  ContentView()
    .applyTheme(Theme.shared)
}
```

### Adding New Components
1.  **Layout Constants**: Add new spacing or sizing constants to `DesignSystem.swift` to maintain global consistency.
2.  **SF Symbols**: Use the `Label` extension provided in `SFSymbols.swift` to handle the distinction between system symbols (lowercase) and custom assets (CamelCase).
3.  **Environment**: Always prefer `@Environment(Theme.self)` over accessing `Theme.shared` directly within view bodies to ensure proper reactivity and preview support.