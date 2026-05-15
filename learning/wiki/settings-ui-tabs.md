# Settings & UI Tabs

# Settings & UI Tabs Module

The Settings & UI Tabs module provides the structural foundation for the application's navigation and user-configurable preferences. It manages the primary tab-based interface, the settings hierarchy, and the logic for account management, display customization, and content filtering.

## Architecture Overview

The module is built around a `NavigationStack` pattern, utilizing `RouterPath` to manage deep-linking and navigation state across different tabs. Each tab acts as an independent `NavigationStack` container, ensuring that navigation history is preserved when switching between sections.

### Core Components

*   **Tab Containers:** `ExploreTab`, `MessagesTab`, `NotificationsTab`, `ProfileTab`, and `TimelineTab` serve as the entry points for the main application interface.
*   **Settings Hierarchy:** `SettingsTabs` acts as the central hub for all configuration views. It uses a `RouterDestination` enum to handle navigation to sub-settings (e.g., `DisplaySettingsView`, `ContentSettingsView`).
*   **Account Management:** `AddAccountView` and `AccountSettingsView` handle the OAuth flow and per-account configuration, including cache management and push notification subscriptions.
*   **Persistence:** The module integrates with `SwiftData` for local storage of `TagGroup`, `LocalTimeline`, and `RecentTag` entities.

## Navigation Flow

The application uses a centralized `RouterPath` environment object to handle navigation. When a user interacts with a setting or a tab, the `RouterPath` updates the `path` array, triggering a view transition.

```mermaid
graph TD
    ST[SettingsTabs] --> DS[DisplaySettingsView]
    ST --> CS[ContentSettingsView]
    ST --> TS[TranslationSettingsView]
    ST --> AS[AccountSettingsView]
    ST --> AA[AddAccountView]
    AA --> MC[MastodonClient]
    AS --> TC[TimelineCache]
```

## Key Modules & Integration

### Settings Management
Settings are primarily driven by the `UserPreferences` and `Theme` environment objects. 
*   **`Theme`**: Manages UI appearance, including colors, font scaling, and avatar shapes. Changes are observed and applied globally.
*   **`UserPreferences`**: Stores user-specific toggles and configurations. It is injected into views via `@Environment` to ensure reactive updates across the UI.

### Account & Instance Logic
The module interacts heavily with `MastodonClient` and `AppAccountsManager`.
*   **Authentication:** `AddAccountView` initiates the OAuth flow using `webAuthenticationSession`. Upon success, it registers the account with `AppAccountsManager` and triggers a push notification subscription update.
*   **Instance Info:** `InstanceInfoView` fetches and displays server-specific metadata, rules, and administrator contact information, providing transparency into the user's current instance.

### Timeline & Content Filtering
The `TimelineTab` and `ContentSettingsView` work in tandem to filter content:
*   **`TimelineFilter`**: Defines the scope of the timeline (Home, Local, Federated, Hashtag, etc.).
*   **`TagGroup`**: Allows users to create custom collections of hashtags, managed via `EditTagGroupView` and persisted through `SwiftData`.

## Developer Guidelines

1.  **Adding a New Setting:**
    *   Add a new case to `SettingsStartingPoint` in `RouterPath`.
    *   Create the view in `IceCubesApp/App/Tabs/Settings/`.
    *   Register the navigation destination in `SettingsTabs.swift` within the `.navigationDestination(item:)` block.
2.  **State Management:**
    *   Always use `@Environment(Theme.self)` or `@Environment(UserPreferences.self)` for global settings.
    *   For view-local state that needs to be persisted, use `@AppStorage` or `@Query` (for `SwiftData` models).
3.  **Toolbar Consistency:**
    *   Use `CancelToolbarItem` for modal sheets to ensure a consistent exit experience.
    *   Use `ToolbarTab` for standard tab-based navigation items.