# Other — README.md

# IceCubesApp Project Overview

IceCubesApp is a multi-platform Mastodon client built entirely with SwiftUI. The project is architected as a modular Swift Package collection, emphasizing a clean MVVM (Model-View-ViewModel) pattern to manage the complexities of a decentralized social network client.

## Architectural Philosophy

The project avoids complex state management libraries (like Redux), opting instead for a straightforward MVVM approach. By decomposing the application into distinct Swift Packages, the codebase maintains clear boundaries between networking, data models, and UI components.

### Package Structure
The application is organized into functional domains:

*   **Status & Timeline:** Handles feed fetching, streaming events, and post rendering.
*   **StatusEditor:** Manages the composer, thread creation, and AI-assisted content generation.
*   **Notifications:** Manages APNS integration and local notification grouping.
*   **Explore:** Implements search and trending discovery.
*   **Conversations:** Manages direct message threads and chat-like UI.
*   **Account:** Handles authentication, profile management, and multi-account switching.

## Key Technical Integrations

### Data Persistence & Sync
*   **Caching:** Uses [Bodega](https://github.com/mergesort/Bodega) for SQLite-backed timeline caching.
*   **State Restoration:** Home timeline positions are persisted via `UserDefaults` to ensure seamless transitions between app launches or account switches.
*   **iCloud:** Synchronizes user-defined tag groups, remote timelines, and drafts across devices.

### Networking & Security
*   **Authentication:** Utilizes `WebAuthenticationSession` for secure OAuth flows.
*   **Keychain:** Account tokens are stored securely in the system Keychain.
*   **Push Notifications:** Implements a custom proxy architecture. The proxy routes Mastodon events to APNS, but the payload is encrypted/opaque to the proxy, ensuring end-to-end privacy. Decryption occurs on-device via the `NotificationService` extension.

### AI Integration
The `OpenAIClient` module provides hooks for:
*   Text correction and tone adjustment.
*   Automated hashtag generation.
*   Image description (Alt-text) generation.

## High-Level Architecture Diagram

```mermaid
graph TD
    UI[SwiftUI Views] --> VM[ViewModels]
    VM --> Packages[Swift Packages]
    Packages --> API[Mastodon API / OpenAI]
    Packages --> Storage[Bodega / Keychain / iCloud]
    Packages --> Proxy[Push Proxy]
```

## Development Setup

To compile the project, you must configure the build environment to match your Apple Developer credentials:

1.  **Clone the repository.**
2.  **Initialize Configuration:** Copy the template file:
    ```bash
    cp IceCubesApp.xcconfig.template IceCubesApp.xcconfig
    ```
3.  **Configure Variables:** Open `IceCubesApp.xcconfig` and populate:
    *   `DEVELOPMENT_TEAM`: Your Apple Team ID.
    *   `BUNDLE_ID_PREFIX`: Your unique bundle identifier prefix.

## Contributing
The project is open-source and serves as a reference for SwiftUI best practices. When contributing, ensure that new features are encapsulated within the appropriate Swift Package and follow the existing MVVM pattern. For UI-heavy changes, refer to the `Status` and `Account` packages for established design patterns.