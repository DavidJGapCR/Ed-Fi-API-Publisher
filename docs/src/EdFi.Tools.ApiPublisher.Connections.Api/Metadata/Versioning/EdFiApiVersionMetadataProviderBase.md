# `EdFiApiVersionMetadataProviderBase`

**Purpose**: Provides a base class for retrieving API version metadata from an Ed-Fi API endpoint.
**Architectural Role**: Service / Utility
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
*   Obtains an `IEdFiApiClientProvider` to interact with the Ed-Fi API.
*   Fetches API version information by making an HTTP GET request to the root of the API.
*   Parses the JSON response to extract version metadata.

## TECHNICAL DETAILS

### Dependencies

*   `EdFi.Tools.ApiPublisher.Connections.Api.ApiClientManagement.IEdFiApiClientProvider`: Injected to provide access to an `EdFiApiClient` instance, which is used to make HTTP requests to the Ed-Fi API.
*   `Newtonsoft.Json`: Used for parsing the JSON response containing API version metadata.
*   `Serilog`: Used for logging information about the API version retrieval process and any errors encountered.

### Error Handling

The class handles potential errors during the API call and JSON parsing:
*   If the API call to retrieve version information fails (non-success status code), a generic `Exception` is thrown, including the role, base address, and status code for context.
*   If the response content cannot be parsed as a `JObject`, a specific `Exception` is thrown indicating the failure to parse version information from the API.

## API REFERENCE

### Method Summary

| Method Name      | Description                                                              |
| ----------------- | ------------------------------------------------------------------------ |
| `GetVersionMetadata` | Asynchronously retrieves and parses the API version metadata from the Ed-Fi API. |

## METHOD DOCUMENTATION

### `GetVersionMetadata()`
<!-- METHOD: GetVersionMetadata -->

**Purpose**: Asynchronously retrieves and parses the API version metadata from the Ed-Fi API.

**Parameters**:
None

**Returns**: `Task<JObject>` - A `JObject` representing the parsed API version metadata.

**Throws**:
- `Exception`: If the API call to retrieve version information returns a non-success status code.
- `Exception`: If the response content cannot be parsed as a `JObject`.

**Example**:
```csharp
// Assuming 'apiClientProvider' is an instance of IEdFiApiClientProvider
var versionMetadataProvider = new EdFiApiVersionMetadataProviderBase("MyRole", apiClientProvider);
JObject versionInfo = await versionMetadataProvider.GetVersionMetadata();

// Use versionInfo for further processing
Console.WriteLine($"API Version: {versionInfo["version"]}");
```

**Notes**:
*   This method makes a GET request to the root of the `BaseAddress` configured in the `EdFiApiClient`.
*   The response is expected to be a JSON object containing version details.
*   The method logs the retrieved version information at the `Information` level using Serilog.

<!-- END_METHOD: GetVersionMetadata -->

## USAGE EXAMPLES

### Basic Retrieval of Version Metadata

This example demonstrates how to instantiate `EdFiApiVersionMetadataProviderBase` and retrieve the API version metadata.

```csharp
// Assume you have an implementation of IEdFiApiClientProvider, e.g., EdFiApiClientProvider
IEdFiApiClientProvider apiClientProvider = new EdFiApiClientProvider("https://api.example.com", "some-key", "some-secret");

var versionMetadataProvider = new EdFiApiVersionMetadataProviderBase("EdFiAPI", apiClientProvider);

try
{
    JObject versionMetadata = await versionMetadataProvider.GetVersionMetadata();
    Console.WriteLine($"Successfully retrieved API version metadata.");
    Console.WriteLine($"Version: {versionMetadata["version"]}");
    Console.WriteLine($"Build: {versionMetadata["build"]}");
    // Access other properties as needed
}
catch (Exception ex)
{
    Console.Error.WriteLine($"Failed to retrieve API version metadata: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On

*   `EdFi.Tools.ApiPublisher.Connections.Api.ApiClientManagement.IEdFiApiClientProvider`: Provides the mechanism to obtain an `EdFiApiClient` for making HTTP requests.
*   `Newtonsoft.Json.Linq.JObject`: Used to represent and parse the JSON response from the API.
*   `Serilog.ILogger`: Used for logging diagnostic information.

### Used By

*   `EdFi.Tools.ApiPublisher.Connections.Api.Metadata.Versioning.EdFiApiVersionMetadataProvider`: This class serves as a base class for `EdFiApiVersionMetadataProvider`.

### See Also

*   `[EdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Versioning\EdFiApiVersionMetadataProvider.md)`: The concrete implementation that inherits from this base class.
*   `[IEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\IEdFiApiClientProvider.md)`: The interface for providing API client instances.