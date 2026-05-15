# Other — Packages-Account

# Account Module

The `Account` module is a specialized package responsible for managing account-specific data, with a primary focus on local persistence and metrics tracking for notification groups. It serves as a bridge between raw network data and the local SwiftData storage layer.

## Purpose
This module provides the infrastructure to store, update, and prune notification metrics. By tracking notification groups locally, the application can maintain historical context for account activity, enabling features that require aggregation or retention policies based on server-side notification data.

## Key Components

### `AccountMetricsStore`
The `AccountMetricsStore` is the central service for managing `MetricsNotificationGroup` entities. It operates on a `ModelContext` and provides two primary operations:

*   **`upsert(groups:accountId:server:modelContext:)`**: Synchronizes incoming `NotificationGroup` data with the local store. It uses a composite key (`server|accountId|groupKey`) to ensure that existing records are updated rather than duplicated.
*   **`pruneOldGroups(accountId:server:keepingDays:modelContext:)`**: Maintains database hygiene by removing records that exceed the defined retention period.

## Data Architecture
The module relies on `SwiftData` to persist metrics. The `MetricsNotificationGroup` model acts as the local representation of the `NotificationGroup` received from the network.

```mermaid
graph TD
    A[NetworkClient] -->|NotificationGroup| B(AccountMetricsStore)
    B -->|Upsert/Prune| C[SwiftData ModelContext]
    C --> D[MetricsNotificationGroup]
    E[Account UI/Logic] -->|Query| C
```

## Integration
The `Account` module integrates with several core packages to function:

*   **`Models`**: Provides the base `NotificationGroup` structure used for decoding network responses.
*   **`NetworkClient`**: Supplies the data source for the metrics.
*   **`SwiftData`**: Used for the underlying persistence layer.
*   **`DesignSystem` & `ButtonKit`**: Used for rendering account-related UI components.

## Development Guidelines

### Testing
The module includes `AccountMetricsStoreTests`, which utilizes an in-memory `ModelContainer` to verify persistence logic without side effects. When adding new metrics logic:
1.  Use `makeContext()` to generate an isolated `ModelContext`.
2.  Use `makeNotificationGroup(...)` to simulate network payloads.
3.  Verify state changes by fetching `MetricsNotificationGroup` via `FetchDescriptor`.

### Concurrency
The package is configured with `.defaultIsolation(MainActor.self)`. All interactions with the `AccountMetricsStore` and `ModelContext` should be performed on the `MainActor` to ensure thread safety with the underlying SwiftData stack.

### Dependencies
The package requires Swift 6.0+ and is restricted to `iOS 18` and `visionOS 1`. Ensure any new dependencies added to `Package.swift` adhere to these platform constraints.