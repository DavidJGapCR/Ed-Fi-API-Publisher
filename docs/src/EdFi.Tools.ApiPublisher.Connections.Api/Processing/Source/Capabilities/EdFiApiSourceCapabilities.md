# EdFiApiSourceCapabilities

**Purpose**: Determines the capabilities of a source Ed-Fi API, specifically its support for key changes and deletes.
**Architectural Role**: Service / Capability Checker
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
*   Probes the source Ed-Fi API to determine if it supports key change tracking.
*   Probes the source Ed-Fi API to determine if it supports delete operations.
*   Provides a static indication of support for retrieving items by ID.

## TECHNICAL DETAILS

### Dependencies

*   `ISourceEdFiApiClientProvider`: Injected to obtain an `EdFiApiClient` instance, which is used to interact with the source API. This dependency allows the class to be decoupled from the concrete implementation of API client retrieval.

### Error Handling

The `SupportsKeyChangesAsync` and `SupportsDeletesAsync` methods handle non-success HTTP status codes from the API probes. Instead of throwing exceptions, they log a warning and return `false`, indicating that the respective capability is not supported. This approach allows the calling code to gracefully degrade functionality if these features are unavailable.

### Performance Considerations

The methods `SupportsKeyChangesAsync` and `SupportsDeletesAsync` involve network requests to the source API. These operations are asynchronous and should be awaited. The `limit=1` query parameter is used in the probe requests to minimize the amount of data transferred, improving performance.

## API REFERENCE

### Method Summary Table

| Method Name              | Description                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------- |
| `SupportsKeyChangesAsync` | Asynchronously probes the source API to determine if it supports key change tracking for a given resource. |
| `SupportsDeletesAsync`   | Asynchronously probes the source API to determine if it supports delete operations for a given resource.  |

### Property Summary Table

| Property Name        | Type | Description                                                                                             |
| -------------------- | ---- | ------------------------------------------------------------------------------------------------------- |
| `SupportsGetItemById` | `bool` | Indicates whether the source API supports retrieving individual items by their unique identifier. This is always `true` for Ed-Fi APIs. |

## METHOD DOCUMENTATION

### `SupportsKeyChangesAsync(string probeResourceKey)`
<!-- METHOD: SupportsKeyChangesAsync -->

**Purpose**: Asynchronously probes the source API to determine if it supports key change tracking for a given resource. This is achieved by attempting to access the `keyChanges` child resource for the specified `probeResourceKey`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `probeResourceKey` | `string` | The resource key (e.g., "students", "educationOrganizations") to probe for key changes support. |

**Returns**: `Task<bool>` - `true` if the source API successfully responds to a probe for the `keyChanges` resource, `false` otherwise.

**Throws**:
- None explicitly thrown by this method. Network or API client errors would be handled by the underlying `HttpClient`.

**Example**:
```csharp
var capabilities = new EdFiApiSourceCapabilities(sourceApiClientProvider);
bool supportsKeyChanges = await capabilities.SupportsKeyChangesAsync("students");

if (supportsKeyChanges)
{
    // Proceed with key change processing
}
```

**Notes**:
- This method makes an HTTP GET request to the `/{resource}/{id}/keyChanges` endpoint.
- A `limit=1` query parameter is appended to the request to optimize performance by fetching minimal data.
- If the API returns a non-success status code, a warning is logged, and `false` is returned.

<!-- END_METHOD: SupportsKeyChangesAsync -->

### `SupportsDeletesAsync(string probeResourceKey)`
<!-- METHOD: SupportsDeletesAsync -->

**Purpose**: Asynchronously probes the source API to determine if it supports delete operations for a given resource. This is achieved by attempting to access the `deletes` child resource for the specified `probeResourceKey`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `probeResourceKey` | `string` | The resource key (e.g., "students", "educationOrganizations") to probe for delete support. |

**Returns**: `Task<bool>` - `true` if the source API successfully responds to a probe for the `deletes` resource, `false` otherwise.

**Throws**:
- None explicitly thrown by this method. Network or API client errors would be handled by the underlying `HttpClient`.

**Example**:
```csharp
var capabilities = new EdFiApiSourceCapabilities(sourceApiClientProvider);
bool supportsDeletes = await capabilities.SupportsDeletesAsync("students");

if (supportsDeletes)
{
    // Proceed with delete processing
}
```

**Notes**:
- This method makes an HTTP GET request to the `/{resource}/{id}/deletes` endpoint.
- A `limit=1` query parameter is appended to the request to optimize performance by fetching minimal data.
- If the API returns a non-success status code, a warning is logged, and `false` is returned.

<!-- END_METHOD: SupportsDeletesAsync -->

## USAGE EXAMPLES

### Basic Instantiation and Capability Check

This example demonstrates how to instantiate `EdFiApiSourceCapabilities` and check for support of key changes and deletes.

```csharp
// Assume sourceApiClientProvider is an instance of a class implementing ISourceEdFiApiClientProvider
// ISourceEdFiApiClientProvider sourceApiClientProvider = ...;

var sourceCapabilities = new EdFiApiSourceCapabilities(sourceApiClientProvider);

// Check for key changes support
bool supportsKeyChanges = await sourceCapabilities.SupportsKeyChangesAsync("students");
if (supportsKeyChanges)
{
    Log.Information("Source API supports key changes for students.");
}
else
{
    Log.Warning("Source API does NOT support key changes for students. Key change processing will be skipped.");
}

// Check for deletes support
bool supportsDeletes = await sourceCapabilities.SupportsDeletesAsync("educationOrganizations");
if (supportsDeletes)
{
    Log.Information("Source API supports deletes for education organizations.");
}
else
{
    Log.Warning("Source API does NOT support deletes for education organizations. Delete processing will be skipped.");
}

// Check for GetItemById support (always true)
if (sourceCapabilities.SupportsGetItemById)
{
    Log.Information("Source API supports retrieving items by ID.");
}
```

## RELATIONSHIPS

### Depends On
*   `[ISourceEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ISourceEdFiApiClientProvider.md)`: Provides the mechanism to obtain an `EdFiApiClient` instance, which is essential for making API calls to the source.
*   `[ISourceCapabilities](docs\src\EdFi.Tools.ApiPublisher.Core\Capabilities\ISourceCapabilities.md)`: This class implements the `ISourceCapabilities` interface, defining the contract for checking API capabilities.
*   `[EdFiApiConstants](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\EdFiApiConstants.md)`: Provides constants like `KeyChangesPathSuffix` and `DeletesPathSuffix` used in constructing API probe URLs.

### Used By
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses `ISourceCapabilities` to determine which processing strategies to employ based on the source API's features.
*   `[ConnectionConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: May indirectly depend on this to configure or validate connection capabilities.

### See Also
*   `[EdFiApiConstants](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\EdFiApiConstants.md)`: For details on API path suffixes.
*   `[ISourceEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ISourceEdFiApiClientProvider.md)`: For understanding how API clients are managed.