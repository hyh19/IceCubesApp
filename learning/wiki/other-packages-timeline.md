# Other — Packages-Timeline

# Timeline Module

The `Timeline` module is responsible for managing, filtering, and displaying Mastodon status feeds. It acts as the orchestration layer between raw network data and the UI, handling pagination, real-time stream updates, and user-defined content filtering.

## Architecture Overview

The module follows a data-driven architecture where a `TimelineViewModel` manages a `TimelineDatasource`. The datasource acts as the single source of truth for the current view, applying filters (like hiding bots or media) before the UI renders the content.

```mermaid
graph TD
    VM[TimelineViewModel] --> DS[TimelineDatasource]
    VM --> Fetcher[TimelineStatusFetching]
    DS --> Filter[TimelineContentFilter]
    Fetcher --> Client[MastodonClient]
```

## Key Components

### 1. TimelineViewModel
The primary entry point for the UI. It is a `@MainActor` class that:
*   **Manages State:** Tracks the current `TimelineFilter` (e.g., Home, Local, Federated, Hashtag).
*   **Handles Events:** Processes `StreamEvent` updates (inserts, deletions, and status edits) to keep the UI in sync with the server.
*   **Orchestrates Fetching:** Coordinates with the `TimelineStatusFetching` implementation to load initial pages and subsequent pagination.

### 2. TimelineDatasource
An actor responsible for maintaining the collection of `Status` objects. It provides methods to:
*   **Append/Update/Delete:** Modify the internal status array based on stream events.
*   **Filtering:** Expose `getFiltered(using:)` to apply user preferences (e.g., `hidePostsWithMedia`, `hidePostsFromBots`, `showQuotePosts`) dynamically.

### 3. TimelineStatusFetching
A protocol defining the contract for fetching status data. This allows for dependency injection, enabling the use of `MockTimelineStatusFetcher` in unit tests to simulate complex pagination scenarios, such as auto-fetching when initial pages are entirely filtered out by user settings.

## Content Filtering Logic
The module implements robust filtering to improve user experience:
*   **Media Filtering:** Statuses are filtered based on the `mediaAttachments` property.
*   **Bot Filtering:** When `hidePostsFromBots` is enabled, the logic correctly identifies the original author of a boost (reblog) to ensure that human-boosted bot content is handled according to user intent.
*   **Quote Post Filtering:** Supports both legacy (link-based) and native Mastodon quote posts, allowing users to toggle their visibility in the timeline.

## Testing Strategy
The module includes a comprehensive test suite located in `TimelineTests`:
*   **Unit Tests:** Use `TimelineTestFactories` to generate complex `Status` objects, including those with specific filter states, reblogs, and quote metadata.
*   **Mocking:** The `MockTimelineStatusFetcher` allows testing of pagination logic and edge cases where the UI must automatically fetch more pages if the current page is empty after filtering.
*   **Codable Validation:** Ensures `TimelineFilter` types are correctly serialized/deserialized, which is critical for state restoration.

## Integration
*   **Models:** Consumes `Status`, `Account`, and `StreamEvent` types.
*   **NetworkClient:** Uses `MastodonClient` for API communication.
*   **DesignSystem:** Provides the UI components that consume the filtered data from the `TimelineViewModel`.
*   **Env:** Provides global configuration and user settings that drive the `TimelineContentFilter`.