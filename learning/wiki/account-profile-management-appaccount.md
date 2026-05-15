# Account & Profile Management — AppAccount

# Account & Profile Management (AppAccount)

The `AppAccount` module provides a robust system for managing multiple Mastodon user accounts, handling secure storage, authentication state, and UI components for account switching and profile display.

## Architecture Overview

The module follows a centralized management pattern where `AppAccountsManager` acts as the single source of truth for all authenticated sessions.

```mermaid
graph TD
    A[AppAccountsManager] -->|Manages| B[AppAccount]
    B -->|Persists to| C[Keychain]
    D[AppAccountsSelectorView] -->|Uses| A
    D -->|Displays| E[AppAccountView]
    E -->|Uses| F[AppAccountViewModel]
    F -->|Fetches| G[MastodonClient]
```

## Key Components

### 1. Data Persistence (`AppAccount`)
`AppAccount` is the core model representing a user session. It leverages `KeychainSwift` to securely store OAuth tokens and account metadata.
*   **Storage:** Accounts are serialized as JSON and stored in the system Keychain.
*   **Access Control:** Uses `.accessibleAfterFirstUnlock` to ensure data security.
*   **Lifecycle:** Provides static methods `retrieveAll()` and `deleteAll()` to synchronize the Keychain state with the application memory.

### 2. State Management (`AppAccountsManager`)
The `AppAccountsManager` is an `@Observable` class that coordinates the active session.
*   **Current Account:** Tracks the `currentAccount` and automatically updates the `currentClient` (MastodonClient) whenever the user switches accounts.
*   **Persistence Sync:** Automatically saves the `latestCurrentAccountKey` to `UserDefaults` so the app remembers the last active account across launches.
*   **Account Lifecycle:** Provides `add(account:)` and `delete(account:)` methods to update both the in-memory `availableAccounts` array and the underlying Keychain storage.

### 3. View Models (`AppAccountViewModel`)
The `AppAccountViewModel` handles the logic for individual account representations.
*   **Caching:** Implements static `avatarsCache` and `accountsCache` to minimize redundant network requests when rendering account lists.
*   **Verification:** The `fetchAccount()` method performs a `verifyCredentials` call to ensure the stored token is valid and to refresh the local `Account` model.

### 4. UI Components
*   **`AppAccountsSelectorView`:** The primary entry point for users to switch accounts. It features a context menu for quick switching and a sheet-based interface for managing multiple accounts.
*   **`AppAccountView`:** A reusable component that renders an account's avatar, display name, and notification badges. It supports both "compact" (avatar only) and "full" (detailed) display modes.

## Integration Guide

### Adding a New Account
When a user completes the OAuth flow, create an `AppAccount` instance and register it via the manager:

```swift
let newAccount = AppAccount(server: "mastodon.social", oauthToken: token, ...)
AppAccountsManager.shared.add(account: newAccount)
```

### Accessing the Current Client
To perform network operations for the currently logged-in user, always use the `currentClient` provided by the manager:

```swift
@Environment(AppAccountsManager.self) var appAccounts

// Use the client for API calls
let status = try await appAccounts.currentClient.get(endpoint: ...)
```

### Handling Account Switching
The `AppAccountsSelectorView` automatically handles the UI for switching. When `appAccounts.currentAccount` is updated, the `AppAccountsManager` automatically re-initializes the `currentClient`, which triggers UI updates in any view observing the manager.

## Security Considerations
*   **Keychain Groups:** In production builds, the module uses `AppInfo.keychainGroup` to ensure that account data is shared securely across app extensions (e.g., Notification Service Extensions).
*   **Sensitive Data:** OAuth tokens are never stored in `UserDefaults` or plain text files; they reside exclusively in the encrypted Keychain.