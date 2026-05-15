# Media & UI Extensions

# Media & UI Extensions Module

The `MediaUI` module provides a unified, high-performance interface for displaying, interacting with, and managing media attachments (images and videos) within the application. It abstracts the complexities of media loading, playback, and system-level interactions like sharing and saving.

## Architecture Overview

The module is built around a data-driven approach where `MediaAttachment` models are transformed into `DisplayData` objects, which are then rendered by specialized views.

```mermaid
graph TD
    A[MediaAttachment] --> B[DisplayData]
    B --> C{DisplayType}
    C -->|image| D[MediaUIAttachmentImageView]
    C -->|av| E[MediaUIAttachmentVideoView]
    D --> F[MediaUIZoomableContainer]
    E --> G[AVPlayer]
```

## Key Components

### 1. Media Rendering
*   **`MediaUIView`**: The primary entry point for full-screen media viewing. It manages a horizontal `ScrollView` of attachments, handles keyboard navigation (arrow keys), and provides a contextual toolbar.
*   **`MediaUIAttachmentImageView`**: Renders images using `NukeUI`. It includes a `MediaUIZoomableContainer` to support pinch-to-zoom and double-tap gestures.
*   **`MediaUIAttachmentVideoView`**: A `@MainActor` view that wraps `AVPlayer`. It manages playback state, auto-play preferences, and system-level interruptions (e.g., scene phase changes).

### 2. Media Interaction & Utilities
*   **`MediaUIZoomableContainer`**: A `UIViewRepresentable` wrapper around `UIScrollView` that enables native-feeling zoom and pan interactions for any SwiftUI view.
*   **`MediaUIImageTransferable`**: Implements the `Transferable` protocol, allowing images to be dragged and dropped or copied to the system pasteboard.
*   **`QuickLookToolbarItem`**: Provides a standard QuickLook preview interface. It handles the lifecycle of caching remote media to a local temporary directory before presenting the preview.

### 3. State Management
*   **`MediaUIAttachmentVideoViewModel`**: Manages the `AVPlayer` lifecycle. It handles:
    *   **Auto-play logic**: Respects user preferences and compact mode constraints.
    *   **Resource cleanup**: Automatically pauses and clears the player on `onDisappear` or when the app moves to the background.
    *   **Audio Session**: Configures `AVAudioSession` categories to ensure correct playback behavior (e.g., ducking other audio).

## Integration Guidelines

### Adding New Media Types
To support a new media type, update the `DisplayType` enum and add the corresponding case to the `DisplayView` switch statement in `MediaUIView.swift`.

### Handling Media Actions
The module provides reusable toolbar components for consistent behavior across the app:
*   `ShareToolbarItem`: Uses `MediaUIShareLink` to handle platform-specific sharing.
*   `SavePhotoToolbarItem`: Manages `PHPhotoLibrary` authorization and image saving.
*   `AltTextToolbarItem`: Displays accessibility descriptions in a standard alert.

### Video Playback Lifecycle
The `MediaUIAttachmentVideoView` relies on the `scenePhase` environment value to pause playback when the app is inactive or in the background. When contributing to this view, ensure that any new playback triggers are routed through the `MediaUIAttachmentVideoViewModel` to maintain consistency with the global audio session state.

## Performance Considerations
*   **Caching**: `QuickLookToolbarItem` and `SavePhotoToolbarItem` utilize `Nuke`'s `ImagePipeline` cache to avoid redundant network requests.
*   **Lazy Loading**: `MediaUIView` uses `LazyHStack` to ensure that only the visible media items are initialized and rendered in the scroll view.