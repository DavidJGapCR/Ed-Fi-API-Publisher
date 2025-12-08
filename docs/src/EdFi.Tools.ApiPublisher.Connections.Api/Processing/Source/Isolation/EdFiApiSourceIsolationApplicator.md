# EdFiApiSourceIsolationApplicator

**Purpose**: Applies source API isolation by configuring the source Ed-Fi API client to use snapshot identifiers or a specific snapshot header.
**Architectural Role**: Service
**Design Patterns**: Strategy (implements `ISourceIsolationApplicator`)
**Key Responsibilities**:
*   Determines the appropriate method for source API isolation based on the Ed-Fi API version.
*   Retrieves snapshot identifiers from the source API when required.
*   Configures the source API client's HTTP headers to enforce isolation.

## TECHNICAL DETAILS

### Dependencies

*   `ISourceEdFiApiClientProvider`: Used to obtain an `EdFiApiClient` instance for interacting with the source API.
*   `EdFiApiClient`: Represents a client for interacting with an Ed-Fi API instance.
*   `Version`: Represents the version of the Ed-Fi API.
*   `ILogger`: Used for logging information, warnings, and errors.

### Error Handling

This class handles several potential error scenarios:
*   **Snapshot Identifier Not Found**: If the source API does not support snapshots or no snapshots are available, and the `ignoreIsolation` option is not enabled, an `Exception` is thrown to prevent publishing without guaranteed isolation.
*   **API Not Found or Forbidden**: If the snapshots endpoint returns `HttpStatusCode.NotFound` or `HttpStatusCode.Forbidden`, warnings are logged, and `null` is returned, indicating that isolation cannot be applied.
*   **Unexpected API Response**: If the API returns a status code other than success or `NotFound`/`Forbidden` when requesting snapshots, an error is logged, and `null` is returned.
*   **Null Response Content**: If the response content for snapshots is unexpectedly null, a `NullReferenceException` is thrown.

### Performance Considerations

The `GetSourceSnapshotIdentifierAsync` method makes an HTTP GET request to the source API. The performance of this operation is dependent on the network latency and the response time of the source API.

### Thread Safety

The class is designed to be thread-safe as it relies on dependency injection for its dependencies and does not maintain any mutable instance state that is shared across threads. The `ILogger` instance is also thread-safe.

## API REFERENCE

### `ApplySourceSnapshotIdentifierAsync`
<!-- METHOD: ApplySourceSnapshotIdentifierAsync -->

**Purpose**: Configures the source Ed-Fi API client to use snapshot isolation.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `sourceApiVersion` | `Version` | The version of the source Ed-Fi API. |

**Returns**: `Task` - An asynchronous operation that applies source isolation.

**Throws**:
- `Exception`: If a snapshot identifier cannot be obtained from the source API and isolation is required.

**Example**:
```csharp
var apiVersion = new Version(7, 0); // Example version
await sourceIsolationApplicator.ApplySourceSnapshotIdentifierAsync(apiVersion);
```

**Notes**:
- For API versions 7.0 and above, it adds a "Use-Snapshot" header.
- For API versions below 7.0, it attempts to retrieve a "Snapshot-Identifier" from the source API and adds it as a header.

<!-- END_METHOD: ApplySourceSnapshotIdentifierAsync -->

### `GetSourceSnapshotIdentifierAsync`
<!-- METHOD: GetSourceSnapshotIdentifierAsync -->

**Purpose**: Retrieves the latest snapshot identifier from the source Ed-Fi API.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `sourceApiClient` | `EdFiApiClient` | The Ed-Fi API client for the source. |
| `sourceApiVersion` | `Version` | The version of the source Ed-Fi API. |

**Returns**: `Task<string>` - The snapshot identifier string, or `null` if no snapshot can be determined or if the API does not support snapshots.

**Throws**:
- `NullReferenceException`: If the response content for snapshots is null.

**Example**:
```csharp
var snapshotId = await sourceIsolationApplicator.GetSourceSnapshotIdentifierAsync(sourceClient, apiVersion);
```

**Notes**:
- The method dynamically determines the correct API endpoint for snapshots based on the `sourceApiVersion`.
- It parses the JSON response to find the latest snapshot based on `snapshotDateTime`.

<!-- END_METHOD: GetSourceSnapshotIdentifierAsync -->

## USAGE EXAMPLES

### Basic Application of Source Isolation

This example demonstrates how to use `EdFiApiSourceIsolationApplicator` to ensure that the source API client is configured for isolation before publishing.

```csharp
// Assume sourceEdFiApiClientProvider is already configured and available
var sourceEdFiApiClientProvider = new EdFiApiClientProvider(/* configuration */);
var sourceIsolationApplicator = new EdFiApiSourceIsolationApplicator(sourceEdFiApiClientProvider);

// Assume apiVersion is obtained from configuration or discovery
var apiVersion = new Version(6, 2); // Example: Ed-Fi API version 6.2

try
{
    await sourceIsolationApplicator.ApplySourceSnapshotIdentifierAsync(apiVersion);
    Console.WriteLine("Source API isolation applied successfully.");
    // Proceed with publishing operations using the configured sourceApiClient
}
catch (Exception ex)
{
    Console.Error.WriteLine($"Failed to apply source API isolation: {ex.Message}");
    // Handle the error, potentially by exiting or retrying with ignoreIsolation=true
}
```

### Handling API Versions Below 7.0

When working with older versions of the Ed-Fi API (prior to v7.0), the applicator needs to fetch a snapshot identifier. This example shows how that process is managed internally.

```csharp
// This is an internal example of how GetSourceSnapshotIdentifierAsync might be called
// within ApplySourceSnapshotIdentifierAsync for API versions < 7.0

// Assume sourceApiClient is obtained from _sourceEdFiApiClientProvider.GetApiClient()
// Assume sourceApiVersion is available

// Example of fetching the snapshot identifier
var snapshotIdentifier = await GetSourceSnapshotIdentifierAsync(sourceApiClient, sourceApiVersion);

if (snapshotIdentifier == null)
{
    // Handle the case where no snapshot could be obtained.
    // This might involve throwing an exception if ignoreIsolation is false.
    throw new Exception("Could not obtain snapshot identifier for source API.");
}

// The snapshotIdentifier would then be added as a header to the sourceApiClient.HttpClient.DefaultRequestHeaders
```

## RELATIONSHIPS

### Depends On

*   `[ISourceEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ISourceEdFiApiClientProvider.md)`: Provides the `EdFiApiClient` instance for the source API.
*   `[EdFiApiClient](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiClient.md)`: Represents the client used to interact with the Ed-Fi API.
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Represents the version of the Ed-Fi API, used to determine isolation strategy.
*   `[ISourceIsolationApplicator](docs\src\EdFi.Tools.ApiPublisher.Core\Isolation\ISourceIsolationApplicator.md)`: The interface implemented by this class.
*   `[ILogger](https://github.com/serilog/serilog/wiki/API-Reference#ilogger-interface)`: Used for logging diagnostic information.
*   `[JArray](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_Linq_JArray.htm)`: Used for parsing JSON responses from the API.

### Used By

*   This class is likely used by higher-level orchestration or processing components within the API Publisher that need to establish an isolated connection to the source API before performing operations like data synchronization or publishing.

### See Also

*   `[EdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiClientProvider.md)`: A potential implementation of `ISourceEdFiApiClientProvider`.
*   `[ApiConnectionConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Configuration related to API connections, which would include source API details.