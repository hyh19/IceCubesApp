# Notifications & Conversations

# Notifications & Conversations Module

The Notifications & Conversations module provides the infrastructure for managing direct messages and user notifications within the application. It handles data fetching, real-time updates via streaming, and UI presentation for both conversational threads and system-wide notifications.

## Architecture Overview

The module is divided into two primary domains: **Conversations** (Direct Messages) and **Notifications** (System alerts). Both domains follow a consistent pattern:
1.  **DataSource**: Manages state, network requests, and business logic.
2.  **View**: SwiftUI components that observe the state and interact with the `DataSource`.
3.  **State**: Enums representing the UI lifecycle (`loading`, `display`, `error`).

### Data Flow
```mermaid
graph TD
    View[SwiftUI View] -->|Calls| DS[DataSource]
    DS -->|Requests| Client[MastodonClient]
    Client -->|Returns| Models
    Watcher[StreamWatcher] -->|Events| DS
    DS -->|Updates| View
```

## Conversations

The Conversations system is designed to handle direct message threads between users.

### Key Components
*   **`ConversationDetailDataSource`**: Manages the message history for a specific conversation. It handles fetching context (ancestors/descendants) to build a complete thread view and supports posting new messages.
*   **`ConversationsListDataSource`**: Manages the inbox of conversations. It supports pagination, marking conversations as read, and deleting threads.
*   **`ConversationDetailView`**: The UI for a specific thread. It uses `ScrollViewReader` to manage auto-scrolling to the latest message and integrates with `ConversationInputView` for sending replies.

### Real-time Updates
The module listens to `StreamEvent` updates. When a `StreamEventConversation` is received, the `ConversationsListDataSource` updates the local state, re-sorts the list by the latest status date, and pushes the update to the UI.

## Notifications

The Notifications system supports both legacy (V1) and grouped (V2) notification APIs, providing a consolidated view of user activity.

### Key Components
*   **`NotificationsListDataSource`**: The core engine for notifications. It performs consolidation logic, grouping individual notifications (like multiple favorites or follows) into `ConsolidatedNotification` objects.
*   **`NotificationsPolicyView`**: Allows users to configure notification filtering policies (e.g., dropping notifications from accounts not followed).
*   **`NotificationsRequestsListView`**: Manages pending follow requests, allowing bulk acceptance or rejection.

### Consolidation Logic
The module uses `Notification+Consolidated.swift` to group notifications by type and status.
*   **V1 API**: Performs manual grouping based on `consolidationId` (e.g., `favourite-statusID`).
*   **V2 API**: Leverages server-side grouping keys (`groupKey`) to efficiently merge incoming notifications.

## Notification Service Extension

The `IceCubesNotifications` target provides a `UNNotificationServiceExtension` to handle encrypted push notifications.

1.  **Decryption**: Uses `CryptoKit` to perform HKDF key derivation and AES-GCM decryption on the incoming payload.
2.  **Content Provider**: The `NotificationServiceContentProvider` fetches the full notification details from the Mastodon API using the credentials stored in the Keychain.
3.  **Rich Notifications**: It converts the notification into an `INSendMessageIntent` to support system-level rich notification features and displays the sender's avatar.

## Integration Points

*   **`MastodonClient`**: All network operations are routed through the shared client.
*   **`StreamWatcher`**: Both `ConversationsListDataSource` and `NotificationsListDataSource` subscribe to the `StreamWatcher` to keep the UI in sync with the server without manual refreshes.
*   **`RouterPath`**: Used for navigation between notification rows, account details, and conversation threads.
*   **`DesignSystem`**: Provides shared UI components like `AvatarView`, `EmojiTextApp`, and `Theme` support.