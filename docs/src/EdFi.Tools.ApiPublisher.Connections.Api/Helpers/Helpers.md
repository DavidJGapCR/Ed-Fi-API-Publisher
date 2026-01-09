## File: RequestHelpers.cs

### 1. OVERVIEW
- **Purpose**: Provides helper methods for constructing and sending HTTP requests to the Ed-Fi API, with support for profile-specific content types.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**:
    - Constructs and sends POST requests, applying profile-specific `Content-Type` headers for writable resources.
    - Constructs and sends GET requests, applying profile-specific `Accept` headers for readable resources.
    - Determines whether profile content types should be applied based on the request URI.
- **Design Patterns**: None explicitly apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `EdFiApiClient`, `CompositeTermInflector`, `StringSegment`, `MediaTypeWithQualityHeaderValue`.
- **Error Handling**: No explicit custom error handling patterns are evident; relies on `HttpClient`'s default behavior.
- **Performance**: Uses `ConcurrentDictionary` for caching profile content types to avoid repeated string manipulation and inflection logic.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `SendPostRequestAsync` | Sends a POST request (applying a Profile content type via the Content-Type header, if appropriate). |
| `SendGetRequestAsync` | Sends a GET request (applying an applied Profile content type via the Accept header, if appropriate). |

### 4. MAIN METHODS
- **`SendPostRequestAsync`**
    - **Signature**: `async Task<HttpResponseMessage> SendPostRequestAsync(EdFiApiClient edFiApiClient, string resourceUrl, string requestUri, string requestBodyJson, CancellationToken ct)`
    - **Purpose**: Sends a POST request, conditionally applying a profile-specific `Content-Type` header.
    - **Key Parameters**:
        - `edFiApiClient`: The Ed-Fi API client instance.
        - `resourceUrl`: The base resource URL.
        - `requestUri`: The specific request URI.
        - `requestBodyJson`: The JSON payload for the request.
    - **Returns**: An `HttpResponseMessage` representing the result of the POST operation.

- **`SendGetRequestAsync`**
    - **Signature**: `async Task<HttpResponseMessage> SendGetRequestAsync(EdFiApiClient edFiApiClient, string resourceUrl, string requestUri, CancellationToken ct)`
    - **Purpose**: Sends a GET request, conditionally applying a profile-specific `Accept` header.
    - **Key Parameters**:
        - `edFiApiClient`: The Ed-Fi API client instance.
        - `resourceUrl`: The base resource URL.
        - `requestUri`: The specific request URI.
    - **Returns**: An `HttpResponseMessage` representing the result of the GET operation.

### 5. RELATIONSHIPS
- **Depends On**: [`CompositeTermInflector`](../../EdFi.Tools.ApiPublisher.Core/Inflection/CompositeTermInflector.md), [`EdFiApiClient`](../ApiClientManagement/EdFiApiClient.md)
- **Used By**: Not explicitly defined in the provided context.