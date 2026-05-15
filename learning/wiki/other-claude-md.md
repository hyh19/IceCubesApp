# Other — CLAUDE.md

# Module: CLAUDE.md

The `CLAUDE.md` module serves as the primary developer interface and architectural manifesto for the IceCubesApp repository. It acts as a "living document" that provides instructions for AI-assisted development, enforces coding standards, and defines the transition from legacy patterns to modern SwiftUI architecture.

## Purpose
This module ensures consistency across the codebase by providing:
*   **Standardized Build Procedures**: Defines the interface for `XcodeBuildMCP` to ensure consistent compilation and testing across environments.
*   **Architectural Governance**: Mandates the shift away from legacy MVVM patterns toward native SwiftUI data flow.
*   **Onboarding & Context**: Provides a high-level overview of the modular package structure for new contributors or AI agents.

## Architectural Guidelines
The module enforces a strict "Modern SwiftUI" philosophy. Developers are expected to adhere to the following constraints:

### 1. State Management
*   **No ViewModels**: The project explicitly forbids the creation of new ViewModels.
*   **Native Flow**: Logic should reside within the View (using `@State`, `@Binding`) or in `@Observable` services injected via `@Environment`.
*   **Observation**: Uses the modern `@Observable` macro. 
    *   *Constraint*: Do not nest `@Observable` objects within other `@Observable` objects, as this disrupts the SwiftUI observation graph.

### 2. Dependency Injection
Dependencies are managed primarily through the SwiftUI Environment. Services (e.g., `Client`, `AppAccountsManager`) are initialized at the root level and propagated down the view tree.

### 3. Async/Await
The codebase utilizes Swift Concurrency exclusively. The `.task` modifier is the preferred lifecycle hook for triggering asynchronous data fetching, replacing older `onAppear` patterns that required manual task management.

## Modular Structure
The project is decomposed into functional Swift Packages. Each package maintains a specific domain responsibility:

| Package | Responsibility |
| :--- | :--- |
| `Models` | Mastodon API entities and data structures |
| `Network` | API client (Mastodon, DeepL, OpenAI) |
| `Env` | Global state and dependency injection |
| `DesignSystem` | Theming, typography, and UI primitives |
| `StatusKit` | Post composition and rendering logic |

## Development Workflow
To maintain repository health, all modifications must follow this verification loop:

```mermaid
graph LR
    A[Modify Code] --> B[Build via XcodeBuildMCP]
    B --> C{Compilation Success?}
    C -- No --> A
    C -- Yes --> D[Run Package Tests]
    D --> E{Tests Pass?}
    E -- No --> A
    E -- Yes --> F[Commit]
```

### Build & Test Commands
The module defines the interface for the `XcodeBuildMCP` tool. Developers should use these commands to ensure environment parity:

*   **Build**: `mcp__XcodeBuildMCP__build_sim_name_proj`
*   **Test**: `mcp__XcodeBuildMCP__test_sim` (requires `session-set-defaults` for the target project path).

## Best Practices for Contributors
*   **Composition over Inheritance**: Prefer small, focused views that compose together rather than complex view hierarchies.
*   **Explicit State**: Use enums to represent `ViewState` (e.g., `.loading`, `.loaded`, `.error`) to ensure the UI remains a pure function of the state.
*   **Formatting**: All code must adhere to the project's `.swiftformat` configuration (2-space indentation).