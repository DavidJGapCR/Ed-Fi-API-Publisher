# EdFiApiSourceCurrentChangeVersionProvider

**Purpose**: Provides the current change version from a source Ed-Fi API.
**Architectural Role**: Service
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
- Retrieves the latest change version from the Ed-Fi API's `availableChangeVersions` endpoint.
- Handles potential errors during the API call and returns `null` if the version cannot be determined.
- Parses the API response to extract the `NewestChangeVersion` or `newestChangeVersion` property.

## TECHNICAL DETAILS

### Dependencies

This class relies on `ISourceEdFiApiClientProvider` to obtain an API client for interacting with the source Ed-Fi API.

### Error Handling

The class includes error handling for the HTTP request to the `availableChangeVersions` endpoint. If the request fails (i.e., `IsSuccessStatusCode` is false), a warning is logged, and `null` is returned. This indicates that a full synchronization might be necessary, and concurrent changes could lead to unreliable results. Additionally, a `try-catch` block is used to handle exceptions during JSON parsing, specifically when attempting to extract the `newestChangeVersion` property. If parsing fails, a new `Exception` is thrown with a descriptive message.

### Performance Considerations

The method makes a single HTTP GET request to the source API. The performance will be dependent on the network latency and the response time of the source API.

### Thread Safety

The class itself is thread-safe as it does not maintain any mutable instance state that is shared across concurrent calls. The `ILogger` instance is thread-safe.

## API REFERENCE

### `GetCurrentChangeVersionAsync`
<!-- METHOD: GetCurrentChangeVersionAsync -->

**Purpose**: Asynchronously retrieves the current change version from the source Ed-Fi API.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| None | | |

**Returns**: `Task<long?>` - A task that represents the asynchronous operation. The task result is a `long` representing the newest change version, or `null` if the version could not be retrieved.

**Throws**:
- `Exception`: If the `newestChangeVersion` property cannot be parsed from the API response.

**Example**:
```csharp
var apiClientProvider = // ... obtain an instance of ISourceEdFiApiClientProvider
var versionProvider = new EdFiApiSourceCurrentChangeVersionProvider(apiClientProvider);

long? currentVersion = await versionProvider.GetCurrentChangeVersionAsync();

if (currentVersion.HasValue)
{
    Console.WriteLine($"Current change version: {currentVersion.Value}");
}
else
{
    Console.WriteLine("Could not retrieve current change version.");
}
```

**Notes**:
- This method calls the `availableChangeVersions` endpoint of the source Ed-Fi API.
- It attempts to parse both `NewestChangeVersion` and `newestChangeVersion` to accommodate different API versions.
- If the API call is unsuccessful, a warning is logged, and `null` is returned.

<!-- END_METHOD: GetCurrentChangeVersionAsync -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to instantiate `EdFiApiSourceCurrentChangeVersionProvider` and call its `GetCurrentChangeVersionAsync` method.

```csharp
// Assume you have a concrete implementation of ISourceEdFiApiClientProvider
// For example:
// var apiClientProvider = new MyEdFiApiClientProvider();

// var versionProvider = new EdFiApiSourceCurrentChangeVersionProvider(apiClientProvider);
// long? latestVersion = await versionProvider.GetCurrentChangeVersionAsync();

// if (latestVersion.HasValue)
// {
//     Console.WriteLine($"The latest change version from the source API is: {latestVersion}");
// }
// else
// {
//     Console.WriteLine("Failed to retrieve the latest change version from the source API.");
// }
```

### Handling Unsuccessful API Calls

This example illustrates how the provider handles cases where the source API is unavailable or returns an error status code.

```csharp
// Assume apiClientProvider is configured to simulate an API error
// var apiClientProvider = new MockEdFiApiClientProviderWithError();

// var versionProvider = new EdFiApiSourceCurrentChangeVersionProvider(apiClientProvider);
// long? latestVersion = await versionProvider.GetCurrentChangeVersionAsync();

// if (latestVersion == null)
// {
//     Console.WriteLine("As expected, the change version could not be retrieved due to an API error.");
//     // Further logic to handle full synchronization or retry
// }
```

## RELATIONSHIPS

### Depends On
- `[ISourceEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ISourceEdFiApiClientProvider.md)`: To obtain an API client for interacting with the source Ed-Fi API.
- `[ILogger](https://github.com/serilog/serilog/blob/dev/src/Serilog/Core/ILogger.cs)`: For logging information and warnings.
- `[JObject](https://www.newtonsoft.com/json/help/html/t_newtonsoft_json_linq_jobject.htm)`: For parsing the JSON response from the API.

### Used By
- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this provider to determine the starting point for streaming changes.

### See Also
- `[ISourceCurrentChangeVersionProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceCurrentChangeVersionProvider.md)`: The interface this class implements.
- `[EdFiApiSourceEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiSourceEdFiApiClientProvider.md)`: A potential concrete implementation of `ISourceEdFiApiClientProvider`.