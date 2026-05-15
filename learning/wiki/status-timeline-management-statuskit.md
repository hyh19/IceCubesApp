# Status & Timeline Management — StatusKit

# Status & Timeline Management — StatusKit

The `StatusKit` module is the central hub for viewing, interacting with, and composing content within the application. It manages the lifecycle of individual statuses, thread visualization, and the complex state machine required for status composition (including media, polls, and AI-assisted editing).

## Core Architecture

`StatusKit` is divided into two primary domains: **Detail/Timeline Rendering** and **Editor/Composition**.

### 1. Detail & Timeline Rendering
This domain handles the display of statuses and their conversational context.

*   **`StatusDetailView`**: The primary view for viewing a status and its thread. It uses `StatusDetailViewModel` to fetch the status context (ancestors and descendants) from the Mastodon API.
*   **`StatusDetailViewModel`**: Manages the state of a thread. It handles:
    *   **Context Fetching**: Orchestrates `Statuses.status` and `Statuses.context` endpoints.
    *   **Indentation Logic**: Calculates visual nesting levels for replies using `indentationLevelPreviousCache`.
    *   **Real-time Updates**: Listens to `StreamWatcher` events to inject or remove statuses dynamically.

### 2. Editor & Composition
The editor is a highly stateful component built around `EditorStore`.

*   **`EditorStore`**: An `@Observable` class that acts as the single source of truth for the composition process. It manages:
    *   **Modes**: Handles different entry points (Reply, Edit, Quote, Share Extension, New Post).
    *   **Media Pipeline**: Manages the lifecycle of attachments (Pending → Uploading → Uploaded/Failed).
    *   **Text Processing**: Coordinates with `TextEditingService` to handle mentions, hashtags, and character limits.
    *   **AI Integration**: Interfaces with `Assistant` to provide tone adjustment, grammar correction, and content shortening.

## Key Components

### Media Management
Media handling is decoupled into specialized services to ensure responsiveness:
*   **`Compressor`**: An `actor` that handles image downsampling and video transcoding to meet Mastodon API constraints.
*   **`MediaContainer`**: A state-based model representing an attachment's lifecycle.
*   **`MediaUploadService`**: Manages concurrent uploads, retries, and progress reporting.

### Auto-Completion
The `AutoCompleteView` and its sub-components (`MentionsView`, `RecentTagsView`, `RemoteTagsView`) provide context-aware suggestions. The `EditorStore` triggers these based on the current cursor position and text input, querying the `AutocompleteService`.

### AI Assistant
Available on iOS 17+, the `Assistant` struct wraps `LanguageModelSession` to provide generative capabilities. It is integrated directly into the `EditorStore` and exposed via the `AccessoryView` menu.

## Data Flow Diagram

```mermaid
graph TD
    A[EditorStore] --> B[TextEditingService]
    A --> C[MediaUploadService]
    A --> D[Assistant]
    C --> E[Compressor]
    A --> F[StatusDetailViewModel]
    F --> G[MastodonClient]
    G --> H[API Endpoints]
```

## Developer Guidelines

### Adding New Editor Features
1.  **State**: Add the necessary state to `EditorStore`.
2.  **Service**: If the feature requires network or complex logic, create a dedicated service (e.g., `PostingService`, `AutocompleteService`).
3.  **UI**: Add the component to `AccessoryView` or `EditorView`. Use `EditorStore` as the `@Bindable` source of truth.

### Handling Media
Always use `MediaContainer` to track state. Do not perform heavy image processing on the `MainActor`. Use the `Compressor` actor to offload work:
```swift
let compressor = Compressor()
let data = await compressor.compressImageForUpload(image)
```

### Thread Navigation
When working on `StatusDetailView`, ensure that `indentationLevel` is correctly passed through the environment. The `StatusDetailViewModel` calculates this based on the `inReplyToId` chain; modifying this logic requires updating the `cacheReplyTopPrevious` method.