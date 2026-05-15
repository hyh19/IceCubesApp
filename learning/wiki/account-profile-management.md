# Account & Profile Management

# Account & Profile Management Module

The Account & Profile Management module provides a comprehensive suite for handling Mastodon user identities, profile interactions, and account-level data. It is divided into two primary sub-modules that manage the lifecycle of authenticated sessions and the presentation of profile-specific content.

## Sub-Modules

*   [**Account**](account-slug.md): Handles the presentation, interaction, and editing of individual Mastodon profiles. It manages detailed views, relationship states (following/blocking), and account metrics.
*   [**AppAccount**](appaccount-slug.md): Manages the authentication layer, secure storage of credentials, and the switching logic between multiple active user sessions.

## Architecture & Integration

The module operates on a clear separation between session management and UI presentation. The `AppAccount` sub-module acts as the foundation, providing the `AppAccountsManager` as the single source of truth for authenticated users. The `Account` sub-module consumes these sessions to populate profile views, fetch relationship data, and manage account-specific settings.

### Key Workflows

*   **Session-Aware Navigation:** The `AppAccountsSelectorView` allows users to switch between accounts, which triggers updates across the `Account` UI components to reflect the current user's relationship status and permissions.
*   **Dynamic Profile Presentation:** `AccountDetailView` serves as the central hub, coordinating with `AccountTabManager` to dynamically load content tabs (Statuses, Media, Boosts) using a unified `AnyStatusesListView` architecture.
*   **Relationship & Metric Synchronization:** The module maintains complex state synchronization between the UI and the network. Components like `FollowButton` and `AccountMetricsView` interact with the `MastodonClient` to perform real-time updates, while `AccountMetricsStore` handles the persistence of aggregated account data.

```mermaid
graph TD
    A[AppAccountsManager] -->|Provides Session| B[AccountDetailView]
    B -->|Uses| C[AccountTabManager]
    C -->|Fetches| D[AnyStatusesListView]
    B -->|Manages Relationship| E[FollowButton]
    B -->|Displays Metrics| F[AccountMetricsView]
    F -->|Persists| G[AccountMetricsStore]
```

## Cross-Module Coordination
The sub-modules are tightly integrated through shared UI components and data flows:
*   **Contextual Actions:** `AccountDetailContextMenu` is shared across both list views (`AccountsListView`) and detail views (`AccountDetailToolbar`), ensuring consistent user interaction patterns.
*   **Data Backfilling:** The `AccountMetricsView` orchestrates complex data flows that bridge UI-level requests with network-level endpoints, ensuring that group metrics and account data remain synchronized across the application lifecycle.