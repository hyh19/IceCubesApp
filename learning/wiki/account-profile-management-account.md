# Account & Profile Management — Account

# Account & Profile Management Module

The Account & Profile Management module provides the infrastructure for displaying, interacting with, and editing Mastodon user accounts. It handles everything from list-based views of accounts (followers/following) to detailed profile pages, account editing, and relationship management.

## Architecture Overview

The module is structured around a clear separation between data fetching (ViewModels/Fetchers) and UI presentation (SwiftUI Views). It leverages the `Observation` framework for reactive state updates and `MastodonClient` for network communication.

### Key Components

*   **Account Detail (`AccountDetailView`):** The primary entry point for viewing a profile. It uses an `AccountTabManager` to coordinate different content tabs (Statuses, Replies, Media, etc.).
*   **Account Lists (`AccountsListView`):** A generic, reusable list view for displaying collections of accounts, such as followers, following, or blocked users.
*   **Account Editing (`EditAccountView`):** Provides a form-based interface for users to update their profile metadata, privacy settings, and media (avatar/header).
*   **Relationship Management:** Handled via `FollowButton` and `AccountDetailContextMenu`, allowing users to follow, block, mute, or add notes to other accounts.

## Data Flow & State Management

The module uses a "Fetcher" pattern for tabbed content within the profile view. Each tab (e.g., `StatusesTab`, `MediaTab`) implements the `AccountTabProtocol`, which defines how to fetch data and which view to render.

```mermaid
graph TD
    ADV[AccountDetailView] --> ATM[AccountTabManager]
    ATM --> AT[AccountTabProtocol]
    AT --> ATF[AccountTabFetcher]
    ATF --> NC[MastodonClient]
    ADV --> ADH[AccountDetailHeaderView]
    ADV --> ASLV[AnyStatusesListView]
```

### Tab Management
The `AccountTabManager` acts as the orchestrator for the profile detail page. It:
1.  Filters available tabs based on whether the profile belongs to the current user or a third party.
2.  Lazily initializes and caches `StatusesFetcher` instances for each tab to ensure efficient data loading.
3.  Handles tab switching and triggers data refreshes.

## Key Implementation Details

### Account Detail Tabs
To add a new tab to the profile view, implement the `AccountTabProtocol`:
*   **`createFetcher`**: Returns a class conforming to `StatusesFetcher` (usually inheriting from `AccountTabFetcher`).
*   **`makeView`**: Returns the SwiftUI view to display the content.
*   **Availability**: Use `isAvailableForCurrentUser` and `isAvailableForOtherUsers` to control visibility.

### Account Lists
`AccountsListView` is driven by `AccountsListViewModel`, which supports various `AccountsListMode` cases. It handles pagination automatically via `LinkHandler` and provides a unified interface for displaying account rows (`AccountsListRow`).

### Editing & Media
*   **`EditAccountViewModel`**: Manages the state of the profile edit form. It includes logic for image compression and uploading via `MastodonClient`.
*   **`EditRelationshipNoteView`**: A specialized view for managing private notes on other users, which are stored server-side via the Mastodon API.

## Integration Points

*   **`Env`**: Relies on `CurrentAccount` for authentication state and `RouterPath` for navigation.
*   **`DesignSystem`**: Uses shared components like `AvatarView`, `EmojiTextApp`, and `Theme` to maintain visual consistency.
*   **`StatusKit`**: Integrates with `StatusRowExternalView` and `StatusesFetcher` to display posts within the profile tabs.
*   **`NetworkClient`**: All data operations are performed through `MastodonClient`, which handles authentication headers and API versioning.

## Developer Notes
*   **MainActor**: All ViewModels and Views are marked `@MainActor` to ensure UI updates occur on the main thread.
*   **Redaction**: Use `.redacted(reason: .placeholder)` when displaying loading states for `AccountsListRow` or `AccountDetailHeaderView` to provide a consistent UX.
*   **Accessibility**: The module includes extensive accessibility support, including `accessibilityLabel`, `accessibilityHint`, and custom `ViewModifier`s for interactive fields. Always verify new UI components against the `DesignSystem` accessibility standards.