# Other — IceCubesApp.xcodeproj

# IceCubesApp.xcodeproj

The `IceCubesApp.xcodeproj` is the central Xcode project file for the Ice Cubes application. It defines the build configuration, target architecture, dependency management, and resource organization for the entire project.

## Purpose
This module acts as the "source of truth" for the build system. It orchestrates how the main application and its various extensions are compiled, linked, and bundled. It manages the integration of local Swift Packages (located in the `Packages/` directory) and remote Swift Package Manager (SPM) dependencies.

## Target Architecture
The project is structured as a modular application, separating core logic into local packages and utilizing extensions for specific OS-level features.

### Primary Targets
*   **`IceCubesApp`**: The main application target. It aggregates all local packages and remote dependencies to provide the full Mastodon client experience.
*   **`IceCubesNotifications`**: An App Extension responsible for handling push notifications.
*   **`IceCubesShareExtension`**: An App Extension allowing users to share content from other apps directly into Ice Cubes.
*   **`IceCubesActionExtension`**: An App Extension providing "Open in Ice Cube" functionality.
*   **`IceCubesAppWidgetsExtensionExtension`**: A WidgetKit extension providing home screen and lock screen widgets.

## Dependency Management
The project utilizes a hybrid dependency approach:

1.  **Local Packages**: The project relies heavily on local Swift Packages (e.g., `Account`, `Models`, `NetworkClient`, `Timeline`, `StatusKit`). These are defined as local file references in the project and linked to the relevant targets.
2.  **Remote SPM**: External libraries are managed via `XCRemoteSwiftPackageReference`. Key dependencies include:
    *   `RevenueCat`: For in-app purchase and subscription management.
    *   `KeychainSwift`: For secure storage of user credentials.
    *   `SFSafeSymbols`: For type-safe access to SF Symbols.
    *   `WishKit`: For user feedback and feature requests.

## Build Configuration
The project uses `.xcconfig` files to manage build settings across different environments:
*   **`IceCubesApp.xcconfig`**: Contains shared build settings for the main application.
*   **`IceCubesApp-release.xcconfig`**: Overrides specific settings for production builds (e.g., optimization levels, signing).

## Project Structure Diagram

```mermaid
graph TD
    App[IceCubesApp] --> LocalPackages[Local Packages: Account, Models, NetworkClient, etc.]
    App --> RemoteSPM[Remote SPM: RevenueCat, KeychainSwift, etc.]
    App --> Extensions[App Extensions]
    
    Extensions --> Notifications[IceCubesNotifications]
    Extensions --> Share[IceCubesShareExtension]
    Extensions --> Action[IceCubesActionExtension]
    Extensions --> Widgets[IceCubesAppWidgetsExtension]
    
    Notifications --> LocalPackages
    Share --> LocalPackages
    Widgets --> LocalPackages
```

## Developer Notes
*   **Adding New Packages**: When adding a new local package, ensure it is added to the `PBXGroup` and linked to the appropriate `PBXNativeTarget` under `packageProductDependencies`.
*   **Build Phases**: The `Embed Foundation Extensions` build phase in the `IceCubesApp` target is critical for ensuring that all extensions are correctly bundled within the main application binary.
*   **FileSystem Synchronization**: The project uses `PBXFileSystemSynchronizedRootGroup` for several targets. This means that adding or removing files in the corresponding directories on disk will automatically update the Xcode project structure. Avoid manual modifications to these groups in the `.pbxproj` file if possible.