# EdFiApiClient

**Purpose**: Manages the authentication and HTTP client for interacting with an Ed-Fi API.
**Architectural Role**: Service
**Design Patterns**:
- **Dependency Injection**: Likely used to inject dependencies like `ILogger` and `HttpClient`.
- **Singleton/Factory**: Potentially used to manage a single instance of the `HttpClient` and its bearer token.
**Key Responsibilities**:
- Handles the retrieval and refresh of OAuth bearer tokens.
- Configures the `HttpClient` with the appropriate authorization headers.
- Manages the lifecycle of the `HttpClient` and its associated resources.

## TECHNICAL DETAILS

### Dependencies

This class has several key dependencies that enable its functionality:

*   **`ILogger`**: Used for logging information, warnings, and errors related to token refresh and client operations.
*   **`HttpClient`**: The core dependency for making HTTP requests to the Ed-Fi API. This class manages the configuration and authorization of this client.
*   **`ApiConnectionDetails`**: Provides the necessary credentials (key, secret, scope) and configuration (isOdsAuthService) for obtaining an OAuth token.
*   **`EdFiApiConstants`**: Likely contains constants related to API endpoints or authentication schemes.

### Error Handling

The `RefreshBearerToken` method includes robust error handling to manage potential issues during token retrieval. It differentiates between initial token acquisition and subsequent refreshes, providing specific error messages and logging. Unhandled exceptions during the refresh process are also caught and logged to prevent silent failures.

### Thread Safety

The `RefreshBearerToken` method is designed to be called potentially from multiple threads, especially if the `HttpClient` is shared. The use of `ConfigureAwait(false)` and `GetAwaiter().GetResult()` within the `RefreshBearerToken` method indicates an attempt to manage synchronization context, but careful consideration should be given to how this client is instantiated and used in a multi-threaded environment to avoid race conditions when updating the `HttpClient.DefaultRequestHeaders.Authorization`.

## API REFERENCE

### `Base64Encode(string plainText)`
<!-- METHOD: Base64Encode -->

**Purpose**: Encodes a plain text string into a Base64 encoded string.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| plainText | `string` | The plain text string to encode. |

**Returns**: `string` - The Base64 encoded string.

**Throws**:
- `ArgumentNullException`: If `plainText` is null.

**Example**:
```csharp
var encodedString = EdFiApiClient.Base64Encode("mysecretstring");
// encodedString will be "bXlzZWNyZXRzdHJpbmc="
```

**Notes**:
- This is a private helper method used internally for encoding credentials.

<!-- END_METHOD: Base64Encode -->

### `RefreshBearerToken(object state)`
<!-- METHOD: RefreshBearerToken -->

**Purpose**: Retrieves or refreshes the OAuth bearer token for the API client.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| state | `object` | An optional object that can be used to pass state to the callback. Expected to be a boolean indicating if this is an initial retrieval. |

**Returns**: `void`

**Throws**:
- `InvalidOperationException`: If an initial bearer token cannot be obtained.

**Example**:
```csharp
// Assuming 'apiClient' is an instance of EdFiApiClient
// This method is typically called by a timer or an event handler.
apiClient.RefreshBearerToken(true); // For initial retrieval
```

**Notes**:
- This method is intended to be called by a timer or other asynchronous mechanism to keep the bearer token fresh.
- It logs the status of token retrieval and refresh operations.
- If an error occurs during initial retrieval, it throws an `InvalidOperationException`.
- If an error occurs during a refresh, it logs the error and warns that the token may expire, potentially leading to 401 responses.

<!-- END_METHOD: RefreshBearerToken -->

### `Dispose()`
<!-- METHOD: Dispose -->

**Purpose**: Releases all resources used by the `EdFiApiClient`.

**Parameters**:
- None

**Returns**: `void`

**Throws**:
- None

**Example**:
```csharp
var apiClient = new EdFiApiClient(...);
// ... use apiClient ...
apiClient.Dispose();
```

**Notes**:
- Implements the `IDisposable` interface.
- Calls `Dispose(true)` to release managed and unmanaged resources.
- Calls `GC.SuppressFinalize(this)` to prevent the finalizer from being called if the object is explicitly disposed.

<!-- END_METHOD: Dispose -->

## USAGE EXAMPLES

### Initializing and Obtaining a Bearer Token

This example demonstrates how an `EdFiApiClient` might be initialized and how its bearer token is initially obtained.

```csharp
using System;
using System.Net.Http;
using Microsoft.Extensions.Logging; // Assuming Microsoft.Extensions.Logging
using EdFi.Tools.ApiPublisher.Connections.Api.Configuration; // Assuming this namespace

// Mock dependencies for demonstration
var mockLogger = new Mock<ILogger<EdFiApiClient>>();
var mockHttpClient = new HttpClient();
var connectionDetails = new ApiConnectionDetails
{
    Key = "your_api_key",
    Secret = "your_api_secret",
    Scope = "your_scope",
    IsOdsAuthService = false // Or true depending on your Ed-Fi API setup
};

// Assuming EdFiApiClient has a constructor that accepts these
// var apiClient = new EdFiApiClient("MyApiClientName", mockLogger.Object, mockHttpClient, connectionDetails);

// To manually trigger the initial token refresh (typically done internally)
// apiClient.RefreshBearerToken(true);

// After token refresh, the HttpClient is ready to make authenticated requests
// var response = await apiClient.HttpClient.GetAsync("your_api_endpoint");
```

### Using the HttpClient for API Calls

Once the `EdFiApiClient` is initialized and has a valid bearer token, its `HttpClient` can be used to make authenticated requests to the Ed-Fi API.

```csharp
// Assuming 'apiClient' is an already initialized EdFiApiClient instance
// and its bearer token has been refreshed.

try
{
    var response = await apiClient.HttpClient.GetAsync("https://your.edfi.api/resource");

    if (response.IsSuccessStatusCode)
    {
        var content = await response.Content.ReadAsStringAsync();
        Console.WriteLine("API Response: " + content);
    }
    else
    {
        Console.WriteLine($"API Error: {response.StatusCode} - {response.ReasonPhrase}");
    }
}
catch (HttpRequestException ex)
{
    Console.WriteLine($"Network error: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On
- `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Used for versioning information, potentially in logging or user agent strings.
- `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: Holds the API key, secret, scope, and authentication service details required for token generation.
- `[EdFiApiConstants](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\EdFiApiConstants.md)`: Likely contains API-specific constants, such as endpoint paths or authentication grant types.
- `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Indicates a dependency or usage pattern related to streaming resource processing.
- `[Snapshot](docs\src\EdFi.Tools.ApiPublisher.Tests\Models\Snapshot.md)`: Suggests this class might be used in the context of API snapshots for testing or data management.
- `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Implies that `EdFiApiClient` instances are managed or configured within a broader connection management system.

### Used By
- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This class likely uses an `EdFiApiClient` to interact with the Ed-Fi API for processing streaming resources.

### See Also
- `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: For understanding the configuration required to establish an API connection.
- `[HttpClient](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient)`: For general information on making HTTP requests in .NET.