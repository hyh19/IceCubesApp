# Status & Timeline Management — Timeline

# Status & Timeline Management — Timeline Module

The Timeline module is the core engine for fetching, filtering, caching, and displaying Mastodon timelines. It provides a unified interface for various timeline types (Home, Local, Federated, Hashtags, Lists, etc.) and manages the complex state transitions required for real-time updates, pagination, and offline persistence.

## Architecture Overview

The module follows an MVVM-like pattern, where `TimelineViewModel` acts as the central coordinator, `TimelineDatasource` manages the raw data state, and `TimelineCache` handles persistence.

```mermaid
graph TD
    TVM[TimelineViewModel] --> TD[TimelineDatasource]
    TVM --> TC[TimelineCache]
    TVM --> TSF[TimelineStatusFetcher]
    TVM --> TSO[TimelineUnreadStatusesObserver]
    TD --> TCF[TimelineContentFilter]
    TVM --> TF[TimelineFilter]
```

## Key Components

### 1. Timeline Filtering (`TimelineFilter`)
`TimelineFilter` is an enum that defines the scope of a timeline. It is `Codable` and `Hashable`, allowing it to be stored in user preferences or used as a unique identifier for cache keys.
*   **Endpoint Mapping:** The `endpoint()` method maps a filter to a specific `Endpoint` (e.g., `Timelines.pub`, `Trends.statuses`), abstracting the API complexity from the UI.
*   **Context:** The `filterContext` property determines the visibility rules (e.g., `.home` vs `.pub`) applied to statuses.

### 2. Data Coordination (`TimelineViewModel`)
The `TimelineViewModel` is the primary entry point for the UI. It manages:
*   **Lifecycle:** Handles `onAppear`/`onDisappear` logic, including marker saving (tracking the last read status).
*   **Streaming:** Integrates with `StreamWatcher` to inject real-time updates into the timeline.
*   **Pagination:** Implements `GapLoadingFetcher` to handle loading older statuses via gaps and newer statuses via polling or streaming.
*   **State Management:** Uses `StatusesState` to represent the current UI state (loading, error, or displaying items with gaps).

### 3. Data Source (`TimelineDatasource`)
An `actor` that maintains the source of truth for the current timeline's items. It handles:
*   **Filtering:** Applies `TimelineContentFilter` rules (e.g., hiding boosts, replies, or bot posts) before the data reaches the view.
*   **Gap Management:** Manages `TimelineGap` objects, which act as placeholders for missing segments of the timeline that can be loaded on demand.

### 4. Persistence (`TimelineCache`)
The `TimelineCache` actor provides disk-based storage using `Bodega` (SQLite).
*   **Granularity:** Caches are partitioned by `client.id` and `filter.id`, ensuring that switching between different accounts or timeline types does not result in data collisions.
*   **Recovery:** On initialization, the view model attempts to hydrate the `TimelineDatasource` from the cache to provide an instant-on experience.

## Content Filtering
The `TimelineContentFilter` is a singleton that persists user preferences (e.g., `hidePostsWithMedia`) via `@AppStorage`. The `TimelineDatasource` uses a `Snapshot` of these filters to perform efficient, thread-safe filtering of statuses.

## Integration Points
*   **`StatusesListView`:** Consumes the `TimelineViewModel` to render the actual list of statuses.
*   **`TimelineUnreadStatusesView`:** Observes `TimelineUnreadStatusesObserver` to show a "New Posts" button when the user is scrolled away from the top.
*   **`StreamWatcher`:** The `TimelineViewModel` dynamically updates the `StreamWatcher` based on the active `TimelineFilter` and the `isStreamingTimeline` toggle.

## Developer Notes
*   **Thread Safety:** Most data-heavy operations are encapsulated in `actor` types (`TimelineDatasource`, `TimelineCache`) to prevent data races during high-frequency updates (like streaming).
*   **Gap Loading:** When fetching new pages, the system automatically creates `TimelineGap` objects if the fetched count suggests there are missing statuses between the current top and the new batch.
*   **Marker Handling:** The `saveMarker()` method is critical for the "Resume" feature. It should be called when the user leaves a timeline or the app enters the background.