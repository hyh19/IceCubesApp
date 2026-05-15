# Other — PRIVACY.MD

# Module: Privacy Policy Documentation

## Overview
The `PRIVACY.MD` module serves as the definitive source of truth regarding data handling, third-party integrations, and user privacy for the IceCubesApp. It outlines the app's "zero-collection" policy regarding personal information and defines the boundaries of responsibility when interacting with external services.

## Data Handling Philosophy
IceCubesApp operates on a decentralized model. The core application logic is designed to be a client-side interface that does not maintain a centralized database of user information. 

### Key Privacy Principles
*   **No Internal Collection:** The application does not collect, store, or process personal user data on any IceCubes-owned servers.
*   **Server Autonomy:** Users connect to third-party Mastodon instances. The privacy policy of the specific instance governs the user's data once it leaves the client.
*   **Opt-in External Processing:** Features that require external data processing are strictly opt-in and transparent.

## External Service Integrations
The application integrates with two primary third-party services. Each integration is isolated to ensure that data is only transmitted when the user explicitly triggers the associated feature.

| Service | Purpose | Data Transmitted | Privacy Policy |
| :--- | :--- | :--- | :--- |
| **OpenAI** | Media description generation | Uploaded media files | [OpenAI Policy](https://openai.com/policies/privacy-policy) |
| **TelemetryDeck** | Anonymized usage analytics | Non-identifiable usage metrics | [TelemetryDeck Policy](https://telemetrydeck.com) |

## Architectural Context
The privacy module acts as a policy layer that informs the implementation of network requests and analytics hooks throughout the codebase.

```mermaid
graph TD
    User((User)) --> App[IceCubesApp]
    App --> Mastodon[Third-Party Mastodon Server]
    App --> OpenAI[OpenAI API]
    App --> Telemetry[TelemetryDeck]
    
    style OpenAI stroke-dasharray: 5 5
    style Telemetry stroke-dasharray: 5 5
```

## Developer Guidelines
When contributing to the codebase, developers must adhere to the following constraints to maintain the integrity of this privacy policy:

1.  **Feature Implementation:** Any new feature requiring external API calls must be strictly opt-in. Do not enable data transmission by default.
2.  **Analytics:** All analytics events must be routed through the existing TelemetryDeck wrapper. Ensure no PII (Personally Identifiable Information) is included in the payload.
3.  **Documentation Updates:** If a new third-party service is integrated, the `PRIVACY.MD` file must be updated to include the service name, the nature of the data transmitted, and a link to the service's privacy policy.
4.  **Server-Side Transparency:** When displaying server information within the UI, ensure the link to the specific Mastodon server's privacy policy remains accessible to the user.