# Status & Timeline Management

# Status & Timeline Management

The Status & Timeline Management module provides the foundational infrastructure for content consumption and creation. It bridges the gap between raw network data and the interactive user experience, managing everything from real-time feed updates to complex status composition.

## Module Architecture

The system is divided into two primary functional domains:

*   **[Timeline](timeline.md)**: The data-driven engine responsible for fetching, caching, and filtering streams of statuses. It acts as the source of truth for feed state, handling pagination, real-time streaming events, and offline persistence.
*   **[StatusKit](statuskit.md)**: The presentation and interaction layer. It consumes data provided by the Timeline module to render individual status rows and detailed thread views, while also providing the state machine for status composition (media, polls, and AI-assisted editing).

## Integration & Workflows

The modules operate in a symbiotic loop where the Timeline provides the context and StatusKit provides the interface for interaction.

### Key Cross-Module Workflows

*   **Real-time Synchronization**: The `TimelineViewModel` utilizes the `StreamWatcher` to ingest network events (`StreamEventUpdate`, `StreamEventStatusUpdate`, `StreamEventDelete`). These events trigger updates in the `TimelineDatasource`, which are then reflected in the UI via `StatusRowView` components managed by `StatusKit`.
*   **Composition & Media Handling**: The `EditorStore` within `StatusKit` coordinates complex media workflows. It leverages `MediaUploadService` and `Compressor` to prepare assets, which are then integrated into the status lifecycle.
*   **Contextual Navigation**: When a user interacts with a status in a timeline, `StatusKit`’s `StatusDetailViewModel` is invoked to fetch the full conversational context (ancestors and descendants), effectively transitioning the user from a high-level feed view to a deep-dive thread view.

### Architectural Relationship

```mermaid
graph TD
    subgraph Timeline_Module
        TVM[TimelineViewModel] --> TD[TimelineDatasource]
        TVM --> TC[TimelineCache]
    end

    subgraph StatusKit_Module
        SDV[StatusDetailView] --> SDVM[StatusDetailViewModel]
        ES[EditorStore] --> MUS[MediaUploadService]
    end

    TVM -- Provides Status Data --> SDV
    SDV -- Triggers Actions --> ES
    ES -- Updates Status State --> TVM
```

## Core Components
*   **Data Flow**: `TimelineStatusFetcher` manages network requests, while `TimelineContentFilter` ensures that the displayed data adheres to user-defined preferences.
*   **Interaction**: `StatusRowActionsView` and `StatusRowContentView` bridge the gap between the timeline display and `StatusKit` features like polling (`StatusPollView`) and language detection.
*   **Persistence**: `TimelineCache` ensures that the user's position and status history are preserved across sessions, providing a seamless transition between the timeline and detailed status views.