# Network Layer

# Network Layer Module

The Network Layer provides a robust, type-safe infrastructure for communicating with Mastodon instances, DeepL translation services, and OpenAI relay servers. It abstracts the complexities of URL construction, authentication, and JSON serialization.

## Architecture Overview

The module is built around a protocol-oriented design where specific API endpoints are defined as `Endpoint` enums. This decouples the request logic from the transport layer.

```mermaid
graph TD
    Client[MastodonClient] -->|Uses| Endpoint[Endpoint Protocol]
    Endpoint -->|Implemented by| Accounts[Accounts]
    Endpoint -->|Implemented by| Statuses[Statuses]
    Endpoint -->|Implemented by| Timelines[Timelines]
    Client -->|Executes| URLSession
```

## Key Components

### 1. The `Endpoint` Protocol
The `Endpoint` protocol is the core abstraction for all API requests. It enforces a consistent structure for building requests:
* `path()`: Returns the relative URL path.
* `queryItems()`: Returns an array of `URLQueryItem` for GET parameters.
* `jsonValue`: An optional `Encodable` object used for POST/PUT/PATCH request bodies.

### 2. `MastodonClient`
The primary interface for interacting with Mastodon instances. It is an `@Observable` class that manages:
* **Authentication**: Handles OAuth flows and injects `Bearer` tokens into request headers.
* **Thread Safety**: Uses `OSAllocatedUnfairLock` to manage mutable state (tokens, connections) in a `Sendable` manner.
* **Request Execution**: Provides generic methods (`get`, `post`, `put`, `delete`) that automatically handle URL construction, JSON decoding, and error mapping.
* **Media Uploads**: Supports multipart form-data uploads with progress tracking via `UploadProgressDelegate`.

### 3. Specialized Clients
* **`DeepLClient`**: Handles translation requests. It dynamically switches between free and pro endpoints based on the provided API key.
* **`OpenAIClient`**: Interfaces with the `icecubesrelay` service to provide AI-powered features like image alt-text generation.
* **`InstanceSocialClient`**: A utility for discovering and searching Mastodon instances.

## Request Lifecycle

When a request is initiated (e.g., `client.get(endpoint: Accounts.verifyCredentials)`):

1. **URL Construction**: `MastodonClient` calls `makeURL`, which invokes the `Endpoint`'s `path()` and `queryItems()` methods.
2. **Request Preparation**: `makeURLRequest` attaches the `Authorization` header and encodes the `jsonValue` (if present) into the request body.
3. **Execution**: The request is sent via `URLSession`.
4. **Decoding & Error Handling**: The response is decoded into the expected `Decodable` type. If the server returns an error, the client attempts to decode a `ServerError` object to provide meaningful feedback.

## Adding a New Endpoint

To add support for a new Mastodon API feature:

1. **Define the Endpoint**: Create a new enum (or add to an existing one) conforming to `Endpoint`.
2. **Implement Requirements**:
   ```swift
   public enum MyFeature: Endpoint {
     case listItems
     
     public func path() -> String { "my_feature" }
     public func queryItems() -> [URLQueryItem]? { nil }
   }
   ```
3. **Execute**: Use the `MastodonClient` to perform the request:
   ```swift
   let items: [MyModel] = try await client.get(endpoint: MyFeature.listItems)
   ```

## Utilities
* **`String` Extensions**: Provides helpers for HTML entity escaping and URL-safe Base64 conversions.
* **`LinkHandler`**: Parses the `Link` header from Mastodon API responses to extract pagination tokens (`max_id`, `since_id`).
* **`URLData`**: Adds `base64UrlEncodedString()` to `Data` for push subscription payloads.