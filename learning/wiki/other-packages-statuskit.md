# Other — Packages-StatusKit

# StatusKit

StatusKit is a core module responsible for the status lifecycle within the application. It encapsulates the logic for rendering status rows in various UI contexts and provides a robust service-oriented architecture for the status editor.

## Overview

The module is divided into two primary functional areas:
1.  **Rendering**: Providing reusable, context-aware views for displaying statuses.
2.  **Editing**: Managing the state, media ingestion, and network submission logic for creating or editing statuses.

## Status Rendering

The entry point for displaying a status is `StatusRowExternalView`. This view acts as a wrapper that injects the necessary `StatusRowView.Context` (e.g., `.timeline`, `.detail`), allowing the same status model to be rendered differently depending on where it appears in the app.

*   **Usage**: Used across various UI components including `StatusesTab`, `ExploreView`, and `NotificationRowContentView`.
*   **Dependency**: Relies on `Models` for the status data structure and `DesignSystem` for styling.

## Status Editor Architecture

The editor logic is namespaced under `StatusEditor` and follows a service-oriented pattern. The state is managed by `EditorStore`, which acts as the single source of truth for the editor's lifecycle.

### Key Services

| Service | Responsibility |
| :--- | :--- |
| `AutocompleteService` | Handles `@mention` and `#hashtag` suggestions based on user input. |
| `CustomEmojiService` | Fetches and categorizes custom emojis for the picker. |
| `MediaIngestionService` | Processes `NSItemProvider` data (images, text, etc.) into `MediaContainer` objects. |
| `MediaUploadService` | Manages the upload lifecycle, including retry policies, size limits, and alt-text enforcement. |
| `MediaDescriptionService` | Manages pending alt-text attributes for media attachments. |
| `PostingService` | Transforms `EditorStore` state into `StatusData` and handles API submission (post/edit). |
| `TextService` | Manages text processing, including URL length adjustments and initial text generation for replies/quotes. |

### Editor Data Flow

The `EditorStore` coordinates these services to transition from raw input to a published status.

```mermaid
graph TD
    Input[User Input/Share Extension] --> Ingestion[MediaIngestionService]
    Ingestion --> Store[EditorStore]
    Store --> Text[TextService]
    Store --> Media[MediaUploadService]
    Store --> Posting[PostingService]
    Posting --> Network[NetworkClient]
```

## Integration and Dependencies

StatusKit is designed to be highly modular, depending on several internal packages:

*   **Models**: Provides the core data structures (`Status`, `Account`, `MediaAttachment`).
*   **NetworkClient**: Used by services to perform API requests.
*   **Env**: Provides environment-specific configurations (e.g., `CurrentInstance`).
*   **DesignSystem**: Provides UI components and theme support.
*   **LRUCache**: Used for efficient caching of editor-related assets.

## Development Guidelines

*   **Isolation**: The module is configured with `defaultIsolation(MainActor.self)`, ensuring that all UI-related state updates in `EditorStore` and services occur on the main thread.
*   **Testing**: The module includes a comprehensive test suite. When adding new services, implement a `Fake` client (as seen in `AutocompleteServiceTests` or `MediaUploadServiceTests`) to verify service logic without hitting the network.
*   **EditorStore**: Avoid adding business logic directly to the `EditorStore`. Instead, delegate specific tasks to the appropriate `StatusEditor` service to keep the store maintainable.