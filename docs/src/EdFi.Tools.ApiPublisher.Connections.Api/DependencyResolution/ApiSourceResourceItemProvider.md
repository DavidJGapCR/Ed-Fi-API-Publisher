# ApiSourceResourceItemProvider

**Purpose**: Provides a mechanism to retrieve individual resource items from an API source, handling retries and rate limiting.
**Architectural Role**: Service
**Design Patterns**: Dependency Injection, Strategy (implicitly via `ISourceEdFiApiClientProvider` and `IRateLimiting`)
**Key Responsibilities**:
*   Obtain an API client for the source Ed-Fi API.
*   Execute HTTP GET requests to retrieve specific resource items from the API.
*   Implement retry logic for transient API failures and rate limiting.

## TECHNICAL DETAILS

### Dependencies

*   `ISourceEdFiApiClientProvider`: Used to obtain an `EdFiApiClient` instance for interacting with the source API.
*   `Options`: Provides configuration settings for the API publisher, including retry delays, max retry attempts, and rate limiting enablement.
*   `IRateLimiting<HttpResponseMessage>`: An optional dependency for applying rate limiting policies to HTTP requests.

### Configuration

The behavior of `ApiSourceResourceItemProvider` is influenced by the `Options` object, specifically:
*   `RetryStartingDelayMilliseconds`: Configures the initial delay for exponential backoff retries.
*   `MaxRetryAttempts`: Sets the maximum number of retries for failed requests.
*   `EnableRateLimit`: A boolean flag to enable or disable rate limiting.

### Error Handling

The class employs Polly for robust error handling, specifically:
*   **Transient Failures**: It retries requests that result in potentially transient HTTP status codes (e.g., 5xx errors).
*   **Rate Limiting**: It catches `RateLimitRejectedException` to gracefully handle situations where the API rate limits are exceeded.
*   **Null Content**: It includes a check for null response content, which can occur during unit testing with improperly mocked responses, and throws a `NullReferenceException` with a descriptive message.

### Performance Considerations

The retry mechanism with exponential backoff is designed to prevent overwhelming the API during transient failures. The use of `ConfigureAwait(false)` in `ReadAsStringAsync` is a standard practice to avoid potential deadlocks in asynchronous operations.

## API REFERENCE

### `ApiSourceResourceItemProvider` Constructor

```csharp
public ApiSourceResourceItemProvider(ISourceEdFiApiClientProvider sourceEdFiApiClientProvider, Options options, IRateLimiting<HttpResponseMessage> rateLimiter = null)
```

**Purpose**: Initializes a new instance of the `ApiSourceResourceItemProvider` class.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| sourceEdFiApiClientProvider | `ISourceEdFiApiClientProvider` | The provider for obtaining the source Ed-Fi API client. |
| options | `Options` | The configuration options for the API publisher. |
| rateLimiter | `IRateLimiting<HttpResponseMessage>` | An optional rate limiter for HTTP responses. |

### `TryGetResourceItemAsync` Method

```csharp
public async Task<(bool success, string itemJson)> TryGetResourceItemAsync(string resourceItemUrl)
```

**Purpose**: Attempts to retrieve a specific resource item from the API source.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| resourceItemUrl | `string` | The URL path to the resource item to retrieve (e.g., "/ed-fi/students/v3/students/123"). |

**Returns**: `(bool success, string itemJson)` - A tuple where `success` indicates if the retrieval was successful, and `itemJson` contains the JSON representation of the resource item if successful, otherwise `null`.

**Throws**:
- `NullReferenceException`: If the content of the HTTP response is null.

**Example**:
```csharp
// Assuming you have an instance of ApiSourceResourceItemProvider named 'resourceItemProvider'
var (success, itemJson) = await resourceItemProvider.TryGetResourceItemAsync("/ed-fi/students/v3/students/abc-123");

if (success)
{
    Console.WriteLine("Successfully retrieved resource item:");
    Console.WriteLine(itemJson);
}
else
{
    Console.WriteLine("Failed to retrieve resource item.");
}
```

**Notes**:
*   This method utilizes Polly for implementing retry policies with exponential backoff and optional rate limiting.
*   It constructs the full API endpoint URL by combining the base address and data management segment from the obtained API client.
*   If the API returns `HttpStatusCode.OK`, the content is read as a string and returned. Otherwise, a warning is logged, and `(false, null)` is returned.
*   If a `RateLimitRejectedException` occurs, a fatal error is logged, and `(false, null)` is returned.

## USAGE EXAMPLES

### Basic Retrieval of a Resource Item

This example demonstrates how to instantiate `ApiSourceResourceItemProvider` and use it to fetch a single resource item.

```csharp
// Assuming necessary dependencies are resolved via Dependency Injection or manually
var sourceApiClientProvider = new YourSourceEdFiApiClientProvider(); // Replace with actual implementation
var apiPublisherOptions = new Options
{
    RetryStartingDelayMilliseconds = 100,
    MaxRetryAttempts = 5,
    EnableRateLimit = true
};
// You might use a pre-configured rate limiter or null if not needed
var rateLimiter = new PollyRateLimiter<HttpResponseMessage>(/* configuration */); // Replace with actual implementation

var resourceItemProvider = new ApiSourceResourceItemProvider(sourceApiClientProvider, apiPublisherOptions, rateLimiter);

string resourceUrl = "/ed-fi/students/v3/students/some-student-id";

var (success, itemJson) = await resourceItemProvider.TryGetResourceItemAsync(resourceUrl);

if (success)
{
    Console.WriteLine($"Successfully retrieved: {resourceUrl}");
    Console.WriteLine(itemJson);
}
else
{
    Console.WriteLine($"Failed to retrieve: {resourceUrl}");
}
```

## RELATIONSHIPS

### Depends On

*   `[ISourceEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ISourceEdFiApiClientProvider.md)`: Provides the mechanism to get an API client for the source Ed-Fi instance.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Contains configuration settings such as retry policies and rate limiting parameters.
*   `[IRateLimiting](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\IRateLimiting.md)`: An optional interface for applying rate limiting to API requests.
*   `[HttpResponseMessage](System.Net.Http.HttpResponseMessage.md)`: Represents an HTTP response, which is the target for retry and rate limiting policies.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this provider to fetch individual resource items during the streaming process.

### See Also

*   `[ISourceResourceItemProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\DependencyResolution\ISourceResourceItemProvider.md)`: The interface implemented by this class.
*   `[EdFi.Tools.ApiPublisher.Core.Configuration.Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: The configuration object used.
*   `[Polly](https://github.com/App-vNext/Polly)`: The resilience and transient-fault-handling library used for retries and rate limiting.