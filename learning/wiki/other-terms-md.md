# Other — TERMS.MD

# Module: TERMS.MD

## Overview
The `TERMS.MD` module serves as the static legal documentation for the Ice Cubes application. It defines the contractual relationship between the user and the developer regarding app usage, subscription management, and financial transactions.

## Purpose
This module acts as the single source of truth for the application's Terms of Use. It is intended to be surfaced within the application's UI (typically via an "About" or "Settings" screen) to ensure compliance with Apple’s App Store Review Guidelines regarding transparency in subscriptions and digital purchases.

## Key Policies
The document outlines four primary areas of governance:

1.  **Licensing:** Usage is governed by Apple’s Standard End User License Agreement (EULA).
2.  **Monetization:** 
    *   **Tips:** Explicitly states that tips are non-functional and do not unlock features.
    *   **Subscriptions:** Defines the auto-renewal mechanism, the 24-hour cancellation window, and the forfeiture of free trial periods upon purchase.
3.  **User Control:** Directs users to iTunes Account Settings for managing or disabling auto-renewal.
4.  **Support:** Provides a direct contact channel (`ricouard77@gmail.com`) for legal or policy-related inquiries.

## Integration
As a static Markdown file, this module does not contain executable code, logic, or internal dependencies. It is designed to be consumed by the application's presentation layer.

### Implementation Pattern
The application typically integrates this content by loading the file into a `MarkdownView` or a similar text-rendering component within the settings hierarchy.

```mermaid
graph LR
    A[Settings View] --> B[Terms & Conditions View]
    B --> C[TERMS.MD]
    style C fill:#f9f,stroke:#333,stroke-width:2px
```

## Maintenance
*   **Updates:** Changes to subscription models, pricing structures, or legal requirements must be reflected in this file.
*   **Versioning:** Since this file is bundled with the application binary, updates to the terms require an app update via the App Store.
*   **Developer Responsibility:** Any modifications to the subscription logic in the codebase must be audited against the policies defined in this document to ensure consistency.