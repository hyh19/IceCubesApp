# Application Core

# Application Core Module

The Application Core module serves as the central nervous system of the IceCubes application. It manages the application lifecycle, dependency injection, navigation routing, and the primary UI shell.

## Architecture Overview

The module is built around a centralized dependency graph and a modular routing system. It leverages SwiftUI's environment system to propagate state across the application, ensuring that features like account management, theme settings, and network clients are consistently available.

```mermaid
graph TD
    App[IceCubesApp] --> AppView
    App --> AppRegistry
    AppView --> TabBar[TabView/Sidebar]
    AppRegistry --> Router[RouterPath]
    AppRegistry --> Safari[SafariRouter]
    AppView --> DependencyGraph[Dependency Injection]
```

## Key Components

### 1. Application Lifecycle (`IceCubesApp.swift`)

The entry point of the application. It initializes global state objects (e.g., `AppAccountsManager`, `UserPreferences`, `StreamWatcher`) as `@State` objects.

* **Scene Management:** Handles `ScenePhase` transitions to manage background/foreground tasks, such as stopping/starting stream watchers and refreshing notification counts.
* **AppDelegate Integration:** Uses `UIApplicationDelegateAdaptor` to handle low-level system events like remote notification registration and audio session configuration.

### 2. Dependency Injection (`AppRegistry.swift`)

Provides a set of `View` extensions that act as the glue for the application's dependency graph.

* **`withAppDependencyGraph`**: Injects all core services into the environment and performs initial setup (e.g., setting the client for `CurrentAccount` and `CurrentInstance`, starting the `StreamWatcher`).
* **`withAppRouter` & `withSheetDestinations`**: Centralizes navigation logic. These modifiers define the `navigationDestination` and `sheet` presentation logic for the entire app, mapping `RouterDestination` and `SheetDestination` enums to their respective views.

### 3. Navigation and Routing

* **`AppView`**: The main UI shell. It dynamically switches between a `TabView` (for compact/phone layouts) and a sidebar-based layout (for iPad/Mac). It handles tab selection and provides the `selectedTabScrollToTop` environment value to trigger scroll-to-top actions.
* **`SafariRouter`**: A view modifier that intercepts URL opening requests. It provides an `InAppSafariManager` to present `SFSafariViewController` instances, ensuring a consistent browsing experience that respects the user's theme and browser preferences.

### 4. Tab Configuration (`Tabs.swift`)

Defines the `AppTab` enum, which acts as the source of truth for all navigation tabs.

* **`SidebarSections`**: Organizes tabs into logical groups (Timeline, Activities, Account, etc.) for the sidebar layout.
* **`iOSTabs`**: An `@Observable` class that manages user-customizable tab order for the iPhone interface, persisting choices via `@AppStorage`.

## Execution Flows

### Dependency Initialization

When the main window appears, `withAppDependencyGraph` is triggered. This:

1. Injects all environment objects.
2. Updates `CurrentAccount` and `CurrentInstance` with the active `MastodonClient`.
3. Configures the `StreamWatcher` to listen for user and direct message streams if the user is authenticated.

### URL Handling

1. **Internal Links:** Handled via `RouterPath.handle(url:)` injected into the `openURL` environment action.
2. **Deep Links:** Handled via the `.onOpenURL` modifier in `SafariRouter`, which translates custom schemes to `https` and routes them through the `RouterPath`.
3. **External Browsing:** If `UserPreferences.preferredBrowser` is set to `.inAppSafari`, the `SafariRouter` intercepts the request and presents an `SFSafariViewController` using the `InAppSafariManager`.

## Developer Notes

* **Adding New Routes:** To add a new navigation destination, update the `RouterDestination` enum in the `Env` module and add the corresponding case to the `switch` statement in `withAppRouter` (within `AppRegistry.swift`).
* **Adding New Tabs:** Add a new case to the `AppTab` enum. Ensure `makeContentView` is updated to return the correct view for that tab, and add it to the appropriate `SidebarSections` if it should appear in the sidebar.
* **State Persistence:** Use `iOSTabs` for tab-related preferences and `UserPreferences` for general app settings. Avoid adding global state directly to `IceCubesApp` unless it is strictly required for the application lifecycle.
