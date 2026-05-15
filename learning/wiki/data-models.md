# Data Models

# Data Models Module

The `Models` module serves as the central repository for the application's domain objects. It defines the data structures representing Mastodon entities, local application state, and SwiftData persistence models. This module is designed to be lightweight, focusing on data representation, `Codable` conformance for API interaction, and `Sendable` compliance for concurrency safety.

## Core Architecture

The module is organized into three primary categories:

1.  **API Models:** Structures that map directly to the Mastodon API (e.g., `Account`, `Status`, `Notification`).
2.  **Alias/Utility Models:** Specialized types that handle complex data parsing, such as `HTMLString` (for content rendering) and `ServerDate` (for standardized time formatting).
3.  **Persistence Models:** SwiftData `@Model` classes used for local storage of user-specific data like `Draft` or `RecentTag`.

### Data Flow Diagram

```mermaid
graph TD
    API[Mastodon API] -->|JSON| Decoder[Codable Init]
    Decoder --> Models[Domain Models]
    Models -->|Render| UI[SwiftUI Views]
    Models -->|Persist| SD[SwiftData]
    SD -->|Query| UI
```

## Key Components

### 1. Content Handling (`HTMLString`)
Mastodon content is delivered as HTML. The `HTMLString` struct is a critical component that:
*   **Parses HTML:** Uses `SwiftSoup` to convert raw HTML into `asMarkdown` and `asRawText`.
*   **Extracts Metadata:** Identifies `links`, `statusesURLs`, and handles hashtag removal via `removeTrailingTags`.
*   **Attributed Strings:** Generates `asSafeMarkdownAttributedString` for direct use in SwiftUI `Text` views.

### 2. Status and AnyStatus
The `Status` class and `AnyStatus` protocol provide a unified interface for posts.
*   **`AnyStatus` Protocol:** Allows for polymorphic handling of `Status` and `ReblogStatus`, ensuring that UI components can render both original posts and boosts without duplicating logic.
*   **Immutability:** All properties in `Status` and `ReblogStatus` are immutable and conform to `Sendable`, ensuring thread safety when passed across the `MainActor` boundary.

### 3. Date Management (`ServerDate`)
To ensure consistent date handling across the app, `ServerDate` wraps `Date` and integrates with `DateFormatterCache`.
*   **Relative Formatting:** Provides `relativeFormatted` for "time ago" strings.
*   **Decoding:** Handles both ISO8601 server strings and cached `Date` objects, abstracting the complexity of date parsing from the view layer.

### 4. SwiftData Models
Located in `Models/SwiftData/`, these classes are used for local state that does not originate from the API:
*   **`Draft`**: Stores unsent post content.
*   **`RecentTag` / `TagGroup`**: Manages user-defined hashtag collections.
*   **`MetricsNotificationGroup`**: Tracks notification counts for local analytics.

## Developer Guidelines

### Adding New API Models
*   **Conformance:** Ensure new models conform to `Codable`, `Identifiable`, and `Sendable`.
*   **Placeholders:** If the model is used in UI lists, implement a `static func placeholder() -> T` method to facilitate SwiftUI Previews.
*   **CodingKeys:** Explicitly define `CodingKeys` if the API response keys differ from Swift naming conventions (e.g., `snake_case` to `camelCase`).

### Concurrency
*   The module is strictly `Sendable`. Avoid adding mutable properties to models. If state must change (e.g., toggling a "favourite" status), perform the mutation in a `ViewModel` and replace the model instance rather than modifying the existing one.

### HTML Parsing
*   When modifying `HTMLString`, be aware that `handleNode` is a recursive function. Ensure that any new HTML tags added to the Mastodon API are handled in the `handleNode` switch-case to prevent data loss during markdown conversion.