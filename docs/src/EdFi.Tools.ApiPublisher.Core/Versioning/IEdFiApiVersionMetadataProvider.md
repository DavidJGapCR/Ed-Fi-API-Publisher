# IEdFiApiVersionMetadataProvider Interface

## CLASS OVERVIEW

**Purpose**: Provides metadata about the Ed-Fi API version.
**Architectural Role**: Service/Provider
**Design Patterns**: None explicitly recognizable.
**Key Responsibilities**:
*   Retrieving version-specific metadata for the Ed-Fi API.

## TECHNICAL DETAILS

### Dependencies

This interface depends on the `Newtonsoft.Json.Linq` namespace for working with JSON objects.

### Thread Safety

The interface itself does not dictate thread safety. Implementations must ensure thread-safe access to any shared resources if applicable.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `GetVersionMetadata` | Asynchronously retrieves the version metadata for the Ed-Fi API. |

## METHOD DOCUMENTATION

### `Task<JObject> GetVersionMetadata()`
<!-- METHOD: GetVersionMetadata -->

**Purpose**: Asynchronously retrieves the version metadata for the Ed-Fi API. This metadata typically includes information about the API's version, supported standards, and other relevant details.

**Parameters**:
None

**Returns**: `Task<JObject>` - A task that, when completed, contains a `JObject` representing the Ed-Fi API version metadata.

**Throws**:
- `Exception`: Potentially any exception that occurs during the retrieval process (e.g., network errors, parsing errors).

**Example**:
```csharp
// Assuming you have an instance of a class implementing IEdFiApiVersionMetadataProvider
IEdFiApiVersionMetadataProvider metadataProvider = /* ... get instance ... */;

JObject versionMetadata = await metadataProvider.GetVersionMetadata();

if (versionMetadata != null)
{
    Console.WriteLine($"API Version: {versionMetadata["version"]}");
    Console.WriteLine($"Api Mode: {versionMetadata["apiMode"]}");
}
```

**Notes**:
- The returned `JObject` is expected to contain key-value pairs describing the API version.
- Implementations should handle potential network issues or API unavailability gracefully.

<!-- END_METHOD: GetVersionMetadata -->

## USAGE EXAMPLES

### Retrieving API Version Information

This example demonstrates how to use an implementation of `IEdFiApiVersionMetadataProvider` to fetch and display the Ed-Fi API version.

```csharp
using EdFi.Tools.ApiPublisher.Core.Versioning;
using Newtonsoft.Json.Linq;
using System;
using System.Threading.Tasks;

public class ApiVersionDisplay
{
    private readonly IEdFiApiVersionMetadataProvider _metadataProvider;

    public ApiVersionDisplay(IEdFiApiVersionMetadataProvider metadataProvider)
    {
        _metadataProvider = metadataProvider;
    }

    public async Task DisplayApiVersionAsync()
    {
        try
        {
            JObject versionMetadata = await _metadataProvider.GetVersionMetadata();

            if (versionMetadata != null)
            {
                Console.WriteLine("--- Ed-Fi API Version Metadata ---");
                Console.WriteLine($"Version: {versionMetadata["version"] ?? "N/A"}");
                Console.WriteLine($"Api Mode: {versionMetadata["apiMode"] ?? "N/A"}");
                // Add more properties as needed based on the expected metadata structure
                Console.WriteLine("----------------------------------");
            }
            else
            {
                Console.WriteLine("Could not retrieve Ed-Fi API version metadata.");
            }
        }
        catch (Exception ex)
        {
            Console.Error.WriteLine($"An error occurred while retrieving API version metadata: {ex.Message}");
        }
    }
}

// Example of how to instantiate and use:
// var metadataProvider = new SomeEdFiApiVersionMetadataProviderImplementation(); // Replace with actual implementation
// var display = new ApiVersionDisplay(metadataProvider);
// await display.DisplayApiVersionAsync();
```

## RELATIONSHIPS

**Depends On**:
- `Newtonsoft.Json.Linq.JObject`: Used to represent the JSON metadata returned by the API.
- `System.Threading.Tasks.Task`: Used for asynchronous operation.

**Used By**:
- `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Likely uses this provider to determine compatibility or specific features based on API version.
- `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: May use this provider to obtain API version information relevant to resource processing.

**See Also**:
- `IEdFiApiVersionMetadataProvider` implementations (if any are documented elsewhere).