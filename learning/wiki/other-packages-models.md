# Other — Packages-Models

# Models Module

The `Models` module serves as the core data layer for the application, providing robust structures for handling complex content types, specifically HTML-formatted text and social media status metadata. It leverages `SwiftSoup` to parse and sanitize HTML content for display and transformation.

## Core Components

### HTMLString
The `HTMLString` type is designed to handle HTML content received from external APIs (e.g., Mastodon). It is `Decodable` and automatically processes raw HTML strings into usable formats:

*   **`asRawText`**: Strips HTML tags to provide a clean, plain-text representation.
*   **`htmlValue`**: Returns the original, sanitized HTML string.
*   **`asMarkdown`**: Converts HTML elements into Markdown, including proper escaping for characters that conflict with Markdown syntax (e.g., `*`, `_`, `~`, `` ` ``).
*   **`links`**: An array of extracted link objects found within the HTML.
*   **`hadTrailingTags`**: A boolean flag indicating if the content ended with a block of hashtags, which are often stripped from the main body text for cleaner UI presentation.

### Quote
The `Quote` model handles the representation of quoted statuses. It includes defensive decoding logic to ensure that if a `quoted_status` field contains malformed or unexpected data, the model gracefully ignores the invalid object while preserving the `quotedStatusId`.

## HTML Processing Logic
The module performs several intelligent transformations during the initialization of `HTMLString`:

1.  **Quote-Inline Removal**: Paragraphs marked with the `quote-inline` class are identified and removed from the primary text flow to prevent redundant display of quoted content.
2.  **Hashtag Detection**: The module distinguishes between inline hashtags (which are kept as part of the text) and trailing hashtags (which are identified and removed to clean up the post body).
3.  **Markdown Escaping**: Special characters are escaped to ensure that the generated Markdown remains safe and renders correctly in the UI.

## Architecture Overview

```mermaid
graph TD
    A[JSON Data] --> B(HTMLString)
    B --> C{SwiftSoup}
    C --> D[Raw Text]
    C --> E[Markdown]
    C --> F[Link Extraction]
    C --> G[Hashtag Filtering]
```

## Integration
*   **Dependencies**: This module depends on `SwiftSoup` for all HTML parsing operations.
*   **Usage**: Use `HTMLString` when decoding API responses that contain rich text. It is designed to be initialized directly from `JSONDecoder` via `Data` buffers.
*   **Testing**: The module includes a comprehensive test suite in `ModelsTests` that validates edge cases such as:
    *   Extended character sets in URLs.
    *   Markdown character escaping.
    *   Complex hashtag placement.
    *   Invalid JSON structures in `Quote` objects.

## Developer Notes
*   **Swift Language Mode**: This module is configured for Swift 6.
*   **Platform Support**: Supports iOS 18+ and visionOS 1+.
*   **Encoding**: When initializing `URL` objects, use the `encodePath: true` parameter to ensure that paths containing non-ASCII characters are correctly percent-encoded.