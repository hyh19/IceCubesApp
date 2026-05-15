# Other — AGENTS.MD

# Module: AGENTS.MD (Claude Configuration)

## Purpose
The `AGENTS.MD` module serves as the primary configuration and instruction set for AI-assisted development within the IceCubesApp repository. It acts as a "system prompt" for Claude Code, ensuring that automated contributions align with the project's architectural evolution, build requirements, and coding standards.

## Role in Development
This module is not part of the compiled application binary. Instead, it functions as a **developer-experience (DX) tool**. It bridges the gap between the project's legacy codebase and its modern SwiftUI-based future by explicitly defining which patterns to adopt and which to deprecate.

## Architectural Directives
The module enforces a strict transition from legacy patterns to modern SwiftUI paradigms.

### 1. The "No ViewModel" Policy
To reduce boilerplate and improve state predictability, the project has moved away from the MVVM pattern.
*   **Legacy:** Older components rely on `ObservableObject` ViewModels.
*   **Modern:** New features must use `@Observable` services injected via `@Environment` and local `@State` for view-specific logic.

### 2. State Management Hierarchy
The documentation mandates a clear separation of concerns regarding data flow:
*   **Ephemeral State:** Managed via `@State` within the view.
*   **Shared/Service State:** Managed via `@Observable` classes.
*   **Dependency Injection:** Handled exclusively through the SwiftUI `@Environment`.

## Build & Verification Workflow
The module provides the necessary interface for the `XcodeBuildMCP` tool. Developers and AI agents must follow this sequence to ensure code integrity:

1.  **Environment Setup:** Use `mcp__XcodeBuildMCP__session-set-defaults` to define the project path and simulator target.
2.  **Build Verification:** Execute `mcp__XcodeBuildMCP__build_sim_name_proj` after any modification.
3.  **Test Execution:** Run targeted package tests (e.g., `AccountTests`, `NetworkTests`) using `mcp__XcodeBuildMCP__test_sim` to verify business logic.

## Component Structure
The project is modularized into Swift Packages. Understanding this structure is critical for navigating the codebase:

```mermaid
graph TD
    App[IceCubesApp] --> Env[Env]
    App --> UI[DesignSystem]
    App --> Features[Timeline / Account / StatusKit]
    Features --> Network[Network]
    Network --> Models[Models]
    Env --> Network
```

## Best Practices for Contributors
When modifying the codebase, adhere to these constraints:

*   **Composition over Inheritance:** Build complex UIs by composing small, focused views rather than creating deep inheritance hierarchies.
*   **Async/Await:** Use Swift Concurrency exclusively. Avoid Combine unless integrating with legacy APIs that require it.
*   **Observation Safety:** **Crucial:** Do not nest `@Observable` objects within other `@Observable` objects. This prevents observation graph breakage. Initialize services at the view level.
*   **Error Handling:** Always provide explicit UI states for `.loading`, `.loaded`, and `.error` scenarios.

## Maintenance
This file should be updated whenever:
*   The project's minimum deployment target or Swift version changes.
*   New architectural patterns are adopted (e.g., moving from `@Observable` to a future state management framework).
*   The build pipeline or MCP tool requirements are modified.