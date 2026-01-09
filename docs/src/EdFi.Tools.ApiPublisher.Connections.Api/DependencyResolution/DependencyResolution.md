## File: ApiSourceResourceItemProvider.cs

### 1. OVERVIEW
- **Purpose**: Retrieves individual resource items from a source API, handling retries and rate limiting.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Fetches a specific resource item from the Ed-Fi API.
    - Implements retry logic for transient API failures.
    - Integrates with rate limiting mechanisms to control API call frequency.
- **Design Patterns**: Policy-based retry and rate limiting.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ISourceEdFiApiClientProvider`, `Options`, `IRateLimiting<HttpResponseMessage>`, `Polly` for resilience policies.
- **Error Handling**: Catches `RateLimitRejectedException` and handles transient HTTP status codes with retries. Logs warnings and fatal errors.
- **Performance**: Utilizes exponential backoff for retries and configurable rate limiting to manage API load.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `ApiSourceResourceItemProvider(ISourceEdFiApiClientProvider sourceEdFiApiClientProvider, Options options, IRateLimiting<HttpResponseMessage> rateLimiter = null)` | Initializes a new instance of the `ApiSourceResourceItemProvider` class. |
| `Task<(bool success, string itemJson)> TryGetResourceItemAsync(string resourceItemUrl)` | Attempts to retrieve a resource item from the source API by its URL. |

### 4. MAIN METHODS
- **Signature**: `Task<(bool success, string itemJson)> TryGetResourceItemAsync(string resourceItemUrl)`
- **Purpose**: Asynchronously attempts to retrieve a single resource item from the source API.
- **Key Parameters**:
    - `resourceItemUrl`: The URL path to the specific resource item.
- **Returns**: A tuple containing a boolean indicating success and the JSON string of the resource item if successful, otherwise `false` and `null`.

### 5. RELATIONSHIPS
- **Depends On**: [`ISourceEdFiApiClientProvider`](../ApiClientManagement/ISourceEdFiApiClientProvider.md), [`Options`](../../EdFi.Tools.ApiPublisher.Core/Configuration/ApiPublisherSettings.md), [`IRateLimiting`](../../EdFi.Tools.ApiPublisher.Core/Configuration/IRateLimiting.md), [`HttpResponseMessage`](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpresponsemessage), [`HttpStatusCode`](https://learn.microsoft.com/en-us/dotnet/api/system.net.httpstatuscode), [`Polly`](https://github.com/Polly-Contrib/Polly.Contrib.WaitAndRetry), [`Serilog`](https://github.com/serilog/serilog)
- **Used By**: [`which`](../../EdFi.Tools.ApiPublisher.Tests/Models/Snapshot.md), [`Connections`](../../EdFi.Tools.ApiPublisher.Core/Configuration/ConnectionConfiguration.md), [`Version`](../../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md), [`using`](../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md)

## File: FallbackSourceResourceItemProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides a fallback implementation for retrieving resource items when the source API does not support the operation.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Implements the `ISourceResourceItemProvider` interface.
    - Returns a default "not found" result for any resource item retrieval request.
- **Design Patterns**: Fallback Pattern

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: [`ISourceResourceItemProvider`](ISourceResourceItemProvider.md)
- **Error Handling**: N/A
- **Performance**: N/A

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| TryGetResourceItemAsync | Attempts to retrieve a resource item asynchronously. |

### 4. MAIN METHODS
- **Signature**: `Task<(bool success, string itemJson)> TryGetResourceItemAsync(string resourceItemUrl)`
- **Purpose**: Attempts to retrieve a resource item asynchronously from a source.
- **Key Parameters**:
    - `resourceItemUrl`: The URL of the resource item to retrieve.
- **Returns**: A tuple indicating success and the JSON representation of the item. This implementation always returns `false` for success and `null` for the item.

### 5. RELATIONSHIPS
- **Depends On**: [`ISourceResourceItemProvider`](ISourceResourceItemProvider.md)
- **Used By**: Unknown

## File: ISourceResourceItemProvider.cs

### 1. OVERVIEW
- **Purpose**: Defines a contract for retrieving resource items from a source API.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Provide a mechanism to fetch individual resource items.
    - Support asynchronous retrieval of resource data.
- **Design Patterns**: Interface

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None explicitly listed in the provided code, but implied to interact with an API.
- **Error Handling**: Not explicitly defined in the interface; implementation details would handle errors.
- **Performance**: Asynchronous operations suggest a focus on non-blocking I/O.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `TryGetResourceItemAsync` | Asynchronously attempts to retrieve a resource item from a given URL. |

### 4. MAIN METHODS
- **Signature**: `Task<(bool success, string itemJson)> TryGetResourceItemAsync(string resourceItemUrl)`
- **Purpose**: Attempts to fetch a resource item from a specified URL and returns its JSON representation.
- **Key Parameters**:
    - `resourceItemUrl`: The URL of the resource item to retrieve.
- **Returns**: A tuple containing a boolean indicating success and the JSON string of the resource item if successful.

### 5. RELATIONSHIPS
- **Depends On**: [`Connections`](../../EdFi.Tools.ApiPublisher.Core/Configuration/ConnectionConfiguration.md), [`Version`](../../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md)
- **Used By**: Unknown (based on provided code)