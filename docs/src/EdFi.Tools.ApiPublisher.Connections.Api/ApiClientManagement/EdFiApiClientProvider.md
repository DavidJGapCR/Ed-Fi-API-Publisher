# EdFiApiClientProvider

**Purpose**: Provides an `EdFiApiClient` instance, managing its lazy initialization and connection establishment.
**Architectural Role**: Service / Factory (for `EdFiApiClient`)
**Design Patterns**: Dependency Injection, Lazy Initialization
**Key Responsibilities**:
*   Lazily initializes and provides an `EdFiApiClient`.
*   Logs the initiation of the API client connection.
*   Implements interfaces for both source and target API client provision.

## TECHNICAL DETAILS

### Dependencies

*   **`EdFiApiClient`**: The core client object that this provider is responsible for creating and managing.
*   **`Lazy<EdFiApiClient>`**: Used for deferred initialization of the `EdFiApiClient`, ensuring it's only created when first accessed.
*   **`ILogger`**: Used for logging information related to API client initialization.

### Thread Safety

The `EdFiApiClientProvider` is thread-safe due to the use of `Lazy<T>`. The `Lazy<T>` class ensures that the `EdFiApiClient` is initialized only once, even if `GetApiClient()` is called concurrently from multiple threads.

## API REFERENCE

### `EdFiApiClientProvider(Lazy<EdFiApiClient> apiClient)`
Initializes a new instance of the `EdFiApiClientProvider` class.

### `EdFiApiClient GetApiClient()`
Retrieves the `EdFiApiClient` instance. If the client has not been initialized yet, it will be initialized and its connection details will be logged.

## METHOD DOCUMENTATION

### `EdFiApiClientProvider(Lazy<EdFiApiClient> apiClient)`
<!-- METHOD: EdFiApiClientProvider -->

**Purpose**: Initializes a new instance of the `EdFiApiClientProvider` class.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| apiClient | `Lazy<EdFiApiClient>` | A lazy-initialized `EdFiApiClient` to be managed by this provider. |

**Returns**: `void` - This is a constructor.

**Throws**:
- None

**Example**:
```csharp
// Assuming apiClientFactory is a Func<EdFiApiClient> that creates EdFiApiClient
var lazyApiClient = new Lazy<EdFiApiClient>(apiClientFactory);
var apiClientProvider = new EdFiApiClientProvider(lazyApiClient);
```

**Notes**:
- This constructor uses Dependency Injection to receive the `Lazy<EdFiApiClient>`.

<!-- END_METHOD: EdFiApiClientProvider -->

### `EdFiApiClient GetApiClient()`
<!-- METHOD: GetApiClient -->

**Purpose**: Retrieves the `EdFiApiClient` instance. If the client has not been initialized yet, it will be initialized and its connection details will be logged.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| None | | |

**Returns**: `EdFiApiClient` - The initialized `EdFiApiClient` instance.

**Throws**:
- None

**Example**:
```csharp
var apiClient = apiClientProvider.GetApiClient();
// Now you can use apiClient to interact with the Ed-Fi API
```

**Notes**:
- The `EdFiApiClient` is initialized only on the first call to this method due to the use of `Lazy<T>`.
- A log message is generated upon the first initialization, indicating the connection details being used.

<!-- END_METHOD: GetApiClient -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to create and use the `EdFiApiClientProvider` when the `EdFiApiClient` is managed by a `Lazy<T>` instance.

```csharp
// Assume EdFiApiClient is properly configured and available
// For demonstration purposes, we'll create a mock EdFiApiClient and a Lazy wrapper
var mockApiClient = new EdFiApiClient(/* connection details */);
var lazyApiClient = new Lazy<EdFiApiClient>(() => mockApiClient);

// Instantiate the provider
var apiClientProvider = new EdFiApiClientProvider(lazyApiClient);

// Get the API client
var apiClient = apiClientProvider.GetApiClient();

// Use the apiClient to perform operations
// apiClient.GetResource(...);
```

## RELATIONSHIPS

### Depends On
*   `[EdFiApiClient](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiClient.md)`: The actual client used to communicate with the Ed-Fi API.
*   `[Lazy<EdFiApiClient>]`: Used for deferred initialization of the `EdFiApiClient`.
*   `[ILogger]`: For logging information during API client initialization.
*   `[ISourceEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ISourceEdFiApiClientProvider.md)`: Interface implemented by this class to provide source API clients.
*   `[ITargetEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ITargetEdFiApiClientProvider.md)`: Interface implemented by this class to provide target API clients.

### Used By
*   This class is typically used by components that require an `EdFiApiClient` instance, such as resource processors or data synchronization services. Specific examples might include:
    *   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)` (Implied by `using` directive in context)
    *   Configuration or setup classes that inject `ISourceEdFiApiClientProvider` or `ITargetEdFiApiClientProvider`.

### See Also
*   `[EdFiApiClient](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiClient.md)`: The client object itself.
*   `[ISourceEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ISourceEdFiApiClientProvider.md)`: Interface for providing source API clients.
*   `[ITargetEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ITargetEdFiApiClientProvider.md)`: Interface for providing target API clients.