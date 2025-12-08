# SourceEdFiApiVersionMetadataProvider

## CLASS OVERVIEW

**Purpose**: Provides version metadata specifically for the source Ed-Fi API connection.
**Architectural Role**: Service
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
*   Retrieves version information for the source Ed-Fi API.
*   Acts as a specialized provider for source API version metadata, leveraging a base implementation.

## TECHNICAL DETAILS

### Dependencies

*   **`ISourceEdFiApiClientProvider`**: This dependency is crucial for obtaining an `EdFiApiClient` instance, which is necessary to interact with the Ed-Fi API and retrieve its version information. The `SourceEdFiApiVersionMetadataProvider` relies on this provider to establish a connection to the source API.
*   **`EdFiApiVersionMetadataProviderBase`**: This class serves as the foundation for retrieving API version metadata. `SourceEdFiApiVersionMetadataProvider` inherits from it, reusing common logic for version discovery and management.

### Thread Safety

The class itself does not appear to have any mutable state that would inherently make it unsafe for concurrent access. Its thread safety is likely dependent on the thread safety of its dependencies, particularly `ISourceEdFiApiClientProvider` and the underlying `EdFiApiClient` it provides.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `GetApiVersionAsync` | Asynchronously retrieves the API version metadata for the source Ed-Fi API. |

## METHOD DOCUMENTATION

### `GetApiVersionAsync`
<!-- METHOD: GetApiVersionAsync -->

**Purpose**: Asynchronously retrieves the API version metadata for the source Ed-Fi API. This method is inherited from `EdFiApiVersionMetadataProviderBase` and is specialized for the "Source" API context.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `cancellationToken` | `CancellationToken` | A token to monitor for cancellation requests. |

**Returns**: `Task<ApiVersionMetadata>` - A task that represents the asynchronous operation. The task result contains the `ApiVersionMetadata` for the source Ed-Fi API.

**Throws**:
- `EdFiApiException`: If there is an issue communicating with the source Ed-Fi API to retrieve version information.

**Example**:
```csharp
// Assuming 'sourceProvider' is an instance of SourceEdFiApiVersionMetadataProvider
var apiVersionMetadata = await sourceProvider.GetApiVersionAsync(CancellationToken.None);
Console.WriteLine($"Source API Version: {apiVersionMetadata.Version}");
```

**Notes**:
- This method internally uses the `ISourceEdFiApiClientProvider` to get an API client and then calls the appropriate endpoint to fetch version details.
- The "Source" identifier is hardcoded in the base class constructor, indicating this provider is specifically configured for the source API.

<!-- END_METHOD: GetApiVersionAsync -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to create an instance of `SourceEdFiApiVersionMetadataProvider` and retrieve the source API version.

```csharp
// Assume ISourceEdFiApiClientProvider is implemented and available
var sourceApiClientProvider = new SomeSourceEdFiApiClientProvider(); // Replace with actual implementation

var sourceVersionProvider = new SourceEdFiApiVersionMetadataProvider(sourceApiClientProvider);

try
{
    var versionMetadata = await sourceVersionProvider.GetApiVersionAsync(CancellationToken.None);
    Console.WriteLine($"Successfully retrieved source API version: {versionMetadata.Version}");
}
catch (Exception ex)
{
    Console.WriteLine($"Error retrieving source API version: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On

*   `EdFiApiVersionMetadataProviderBase`: Provides the core logic for retrieving API version metadata.
*   `ISourceEdFiApiClientProvider`: Used to obtain an `EdFiApiClient` instance to communicate with the Ed-Fi API.

### Used By

*   `[SourceEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Versioning\SourceEdFiApiVersionMetadataProvider.md)`: This class is the concrete implementation.
*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Likely used within connection configuration to establish and manage API connections.
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: May be used by processors that need to understand the version of the source API they are interacting with.

### See Also

*   `[ISourceEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceEdFiApiVersionMetadataProvider.md)`: The interface that this class implements.
*   `[EdFiApiVersionMetadataProviderBase](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Versioning\EdFiApiVersionMetadataProviderBase.md)`: The base class providing common functionality.
*   `[ISourceEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ISourceEdFiApiClientProvider.md)`: The interface for providing API clients.