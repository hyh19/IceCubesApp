# Other — IceCubesApp.xcodeproj-xcshareddata

# Module: Xcode Shared Schemes (`xcshareddata`)

## Overview
The `xcshareddata/xcschemes` directory contains the Xcode Scheme definitions for the IceCubesApp project. These XML files define the build, test, launch, profile, and archive configurations for the main application and its associated extensions. By being in the `xcshareddata` directory, these configurations are version-controlled and shared across all team members' environments.

## Purpose
These schemes act as the "control panel" for the Xcode build system. They dictate:
* **Build Dependencies:** Which targets must be built before others (e.g., ensuring the main app is built when debugging an extension).
* **Launch Arguments:** Environment variables and launch settings for specific targets (e.g., widget preview settings).
* **Configuration Mapping:** Linking specific build configurations (Debug/Release) to actions like Profiling or Archiving.

## Key Components

### 1. Main Application Scheme (`IceCubesApp.xcscheme`)
The primary entry point for development. It focuses on the `IceCubesApp` target, providing standard Debug/Release configurations for testing and distribution.

### 2. Extension Schemes
These schemes manage the lifecycle and debugging of the app's modular components:
* **`IceCubesActionExtension`**: Configures the Action Extension for system-wide integration.
* **`IceCubesAppWidgetsExtensionExtension`**: Manages the WidgetKit extension. Note the inclusion of `EnvironmentVariables` (e.g., `_XCWidgetFamily`) which allow developers to test specific widget sizes and timelines directly from Xcode.
* **`IceCubesNotifications`**: Handles the Notification Service Extension. It includes specific `RemoteRunnable` configurations to attach the debugger to the app process during notification testing.
* **`IceCubesShareExtension`**: Configures the Share Extension for handling external content sharing.

## Architecture Diagram
The following diagram illustrates the relationship between the schemes and the primary build targets:

```mermaid
graph TD
    App[IceCubesApp]
    Action[Action Extension]
    Widget[Widget Extension]
    Notify[Notification Extension]
    Share[Share Extension]

    SchemeApp[IceCubesApp.xcscheme] --> App
    SchemeAction[IceCubesActionExtension.xcscheme] --> Action
    SchemeAction --> App
    SchemeWidget[IceCubesAppWidgetsExtensionExtension.xcscheme] --> Widget
    SchemeWidget --> App
    SchemeNotify[IceCubesNotifications.xcscheme] --> Notify
    SchemeNotify --> App
    SchemeShare[IceCubesShareExtension.xcscheme] --> Share
    SchemeShare --> App
```

## Developer Notes
* **Modifying Schemes:** If you add a new target or change build dependencies, ensure you update the corresponding `.xcscheme` file. While these can be edited via the Xcode UI, verify the XML output to ensure no environment-specific paths (like local absolute paths) are committed to the repository.
* **Debugging Extensions:** When debugging extensions, the schemes are configured to launch the main `IceCubesApp` as a host. This is necessary because extensions cannot run in isolation.
* **Environment Variables:** The `IceCubesAppWidgetsExtensionExtension` scheme contains specific environment variables for widget previewing. If you are adding new widget types or configurations, update these variables to facilitate easier local testing.