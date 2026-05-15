# IceCubesApp — Wiki

# Welcome to IceCubesApp

IceCubesApp is a feature-rich, native Mastodon client built for Apple platforms. Designed with performance and user experience at its core, the project leverages modern SwiftUI and a modular architecture to provide a seamless social networking experience across iOS, macOS, and visionOS.

## High-Level Architecture

The application is organized into a modular workspace that separates concerns between networking, UI, and state management. The following diagram illustrates the primary relationships between the core modules:

```mermaid
graph TD
    App[Application Core] --> Env[Environment & Services]
    App --> UI[Settings & UI Tabs]
    Env --> Net[Network Layer]
    Env --> Models[Data Models]
    UI --> Timeline[Status & Timeline Management]
    UI --> Account[Account & Profile Management]
    Timeline --> Net
    Account --> Net
    Timeline --> Models
```

## Core Concepts

### State and Environment

The [Environment & Services](environment-services.md) module acts as the central nervous system. It manages global state, including user preferences and authentication, and propagates these through the SwiftUI environment. This ensures that components like the [Network Layer](network-layer.md) and [Account & Profile Management](account-profile-management.md) remain decoupled while sharing a consistent source of truth.

### Content and Interaction

The [Status & Timeline Management](status-timeline-management.md) module is the engine for content consumption. It handles the complex logic of fetching, caching, and streaming Mastodon statuses. Visual presentation is handled by the [UI Components & Design System](ui-components-design-system.md), which provides a unified visual language, while [Media & UI Extensions](media-ui-extensions.md) manages high-performance media rendering.

### System Integration

To provide a first-class experience, the [App Extensions & Intents](app-extensions-intents.md) module bridges the app with the OS. This includes support for Share Extensions, Home Screen Widgets, and App Intents, allowing users to interact with Mastodon content directly from the system.

## Key Execution Flows

* **Real-time Updates:** The app utilizes a `StreamWatcher` within the [Environment & Services](environment-services.md) module to listen for WebSocket events. These events are decoded into [Data Models](data-models.md) and pushed to the [Timeline](status-timeline-management.md) to update the UI in real-time.
* **Network Requests:** Most interactions follow a protocol-oriented path: a view triggers a request, which is routed through the [Network Layer](network-layer.md) using defined `Endpoint` enums, ensuring type-safe communication with Mastodon instances.

## Getting Started

1. **Clone the Repository:** Ensure you have the latest version of Xcode installed.
2. **Dependencies:** The project uses Swift Package Manager. Open `IceCubesApp.xcworkspace` and allow Xcode to resolve all package dependencies.
3. **Build Configuration:** The [Other](other.md) module group contains the necessary build configurations. Ensure your development team is set in the project settings to allow for proper code signing of the app extensions.
4. **Run:** Select the `IceCubesApp` scheme and target a simulator or physical device to begin development.
