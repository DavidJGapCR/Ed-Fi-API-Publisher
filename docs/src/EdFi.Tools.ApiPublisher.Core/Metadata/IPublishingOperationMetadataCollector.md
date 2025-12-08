# IPublishingOperationMetadataCollector Interface

## CLASS OVERVIEW

**Purpose**: Defines a contract for collecting and managing metadata related to a publishing operation.
**Architectural Role**: Service/Collector
**Design Patterns**: None explicitly recognizable. This interface defines a set of methods for setting and retrieving state, which could be part of a larger state management or builder pattern implementation.
**Key Responsibilities**:
*   Storing and retrieving version information for source and target APIs.
*   Managing change version tracking.
*   Recording the count of resource items processed.
*   Facilitating the retrieval of all collected metadata for a publishing operation.

## TECHNICAL DETAILS

### Dependencies

This interface depends on the following types:
*   `EdFi.Tools.ApiPublisher.Core.Processing.ChangeWindow`: Represents a window of changes to be processed.
*   `Newtonsoft.Json.Linq.JObject`: Used for representing version metadata, likely in JSON format.

### Thread Safety

The thread safety of implementations of this interface is not inherently guaranteed by the interface definition. Implementations must consider thread safety if they are to be used concurrently by multiple threads.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `SetCurrentChangeVersion` | Sets the current change version for the publishing operation. |
| `SetSourceVersionMetadata` | Sets the version metadata for the source API. |
| `SetTargetVersionMetadata` | Sets the version metadata for the target API. |
| `SetChangeWindow` | Sets the change window for the publishing operation. |
| `SetResourceItemCount` | Sets the count of items processed for a specific resource. |
| `GetMetadata` | Retrieves all collected publishing operation metadata. |

## METHOD DOCUMENTATION

### `void SetCurrentChangeVersion(long? changeVersion)`
<!-- METHOD: SetCurrentChangeVersion -->

**Purpose**: Sets the current change version that is being processed or has been processed. This is crucial for incremental updates and tracking progress.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `changeVersion` | `long?` | The current change version. Can be null if no specific version is applicable or known. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None explicitly defined by the interface. Implementations may throw exceptions for invalid input.

**Example**:
```csharp
// Assuming 'metadataCollector' is an instance of a class implementing IPublishingOperationMetadataCollector
metadataCollector.SetCurrentChangeVersion(12345L);
```

**Notes**:
- This method is typically called before or during the processing of a batch of changes.

<!-- END_METHOD: SetCurrentChangeVersion -->

### `void SetSourceVersionMetadata(JObject versionMetadata)`
<!-- METHOD: SetSourceVersionMetadata -->

**Purpose**: Stores the version metadata obtained from the source API. This metadata might include details about the source system's configuration or version.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `versionMetadata` | `JObject` | A JSON object containing the version metadata from the source. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None explicitly defined by the interface. Implementations may throw exceptions for null input.

**Example**:
```csharp
// Assuming 'metadataCollector' is an instance of a class implementing IPublishingOperationMetadataCollector
var sourceMetadata = JObject.Parse(@"{ ""version"": ""1.0"", ""build"": ""123"" }");
metadataCollector.SetSourceVersionMetadata(sourceMetadata);
```

**Notes**:
- `JObject` is used to allow for flexible and extensible version metadata structures.

<!-- END_METHOD: SetSourceVersionMetadata -->

### `void SetTargetVersionMetadata(JObject versionMetadata)`
<!-- METHOD: SetTargetVersionMetadata -->

**Purpose**: Stores the version metadata obtained from the target API. This metadata might include details about the target system's configuration or version.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `versionMetadata` | `JObject` | A JSON object containing the version metadata from the target. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None explicitly defined by the interface. Implementations may throw exceptions for null input.

**Example**:
```csharp
// Assuming 'metadataCollector' is an instance of a class implementing IPublishingOperationMetadataCollector
var targetMetadata = JObject.Parse(@"{ ""version"": ""2.1"", ""environment"": ""production"" }");
metadataCollector.SetTargetVersionMetadata(targetMetadata);
```

**Notes**:
- `JObject` is used to allow for flexible and extensible version metadata structures.

<!-- END_METHOD: SetTargetVersionMetadata -->

### `void SetChangeWindow(ChangeWindow changeWindow)`
<!-- METHOD: SetChangeWindow -->

**Purpose**: Sets the specific time window or range of changes that the current publishing operation is focused on.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `changeWindow` | `ChangeWindow` | An object representing the start and end points of the change window. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None explicitly defined by the interface. Implementations may throw exceptions for null input.

**Example**:
```csharp
// Assuming 'metadataCollector' is an instance of a class implementing IPublishingOperationMetadataCollector
// and 'changeWindow' is a valid ChangeWindow object
var startTime = DateTime.UtcNow.AddHours(-1);
var endTime = DateTime.UtcNow;
var changeWindow = new ChangeWindow(startTime, endTime);
metadataCollector.SetChangeWindow(changeWindow);
```

**Notes**:
- This is essential for incremental synchronization and ensuring all relevant changes are captured.

<!-- END_METHOD: SetChangeWindow -->

### `void SetResourceItemCount(string resourcePath, long count)`
<!-- METHOD: SetResourceItemCount -->

**Purpose**: Records the total number of items processed for a specific resource during the publishing operation.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `resourcePath` | `string` | The path or identifier of the resource (e.g., "students", "teachers/v2/edorgs"). |
| `count` | `long` | The total number of items for the specified resource that were processed. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None explicitly defined by the interface. Implementations may throw exceptions for invalid input (e.g., empty `resourcePath`).

**Example**:
```csharp
// Assuming 'metadataCollector' is an instance of a class implementing IPublishingOperationMetadataCollector
metadataCollector.SetResourceItemCount("students", 5000L);
metadataCollector.SetResourceItemCount("teachers", 1200L);
```

**Notes**:
- This can be useful for reporting, auditing, and understanding the scope of data processed.

<!-- END_METHOD: SetResourceItemCount -->

### `PublishingOperationMetadata GetMetadata()`
<!-- METHOD: GetMetadata -->

**Purpose**: Retrieves a consolidated object containing all the metadata that has been collected for the current publishing operation.

**Parameters**:
- None

**Returns**: `PublishingOperationMetadata` - An object encapsulating all collected metadata.

**Throws**:
- None explicitly defined by the interface.

**Example**:
```csharp
// Assuming 'metadataCollector' is an instance of a class implementing IPublishingOperationMetadataCollector
var metadata = metadataCollector.GetMetadata();
Console.WriteLine($"Source Version: {metadata.SourceVersion}");
Console.WriteLine($"Target Version: {metadata.TargetVersion}");
Console.WriteLine($"Change Window: {metadata.ChangeWindow}");
```

**Notes**:
- This method is typically called at the end of a publishing operation to summarize its execution.

<!-- END_METHOD: GetMetadata -->

## USAGE EXAMPLES

### Basic Metadata Collection

This example demonstrates how to instantiate a hypothetical implementation of `IPublishingOperationMetadataCollector` and populate it with data.

```csharp
// Assume 'MockPublishingOperationMetadataCollector' is a concrete implementation
var metadataCollector = new MockPublishingOperationMetadataCollector();

// Set version information
metadataCollector.SetSourceVersionMetadata(JObject.Parse(@"{ ""version"": ""1.0"" }"));
metadataCollector.SetTargetVersionMetadata(JObject.Parse(@"{ ""version"": ""2.0"" }"));

// Set change tracking information
metadataCollector.SetCurrentChangeVersion(5000L);
var startTime = DateTime.UtcNow.AddDays(-1);
var endTime = DateTime.UtcNow;
metadataCollector.SetChangeWindow(new ChangeWindow(startTime, endTime));

// Record resource counts
metadataCollector.SetResourceItemCount("students", 10000L);
metadataCollector.SetResourceItemCount("schools", 200L);

// Retrieve the collected metadata
var operationMetadata = metadataCollector.GetMetadata();

Console.WriteLine($"Collected Metadata:");
Console.WriteLine($"  Source Version: {operationMetadata.SourceVersion}");
Console.WriteLine($"  Target Version: {operationMetadata.TargetVersion}");
Console.WriteLine($"  Current Change Version: {operationMetadata.CurrentChangeVersion}");
Console.WriteLine($"  Change Window: {operationMetadata.ChangeWindow}");
Console.WriteLine($"  Student Count: {operationMetadata.ResourceItemCounts.GetValueOrDefault("students", 0)}");
```

## RELATIONSHIPS

**Depends On**:
*   `[ChangeWindow](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeWindow.md)`: Used to define the time range for changes.
*   `[PublishingOperationMetadata](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\PublishingOperationMetadata.cs)`: The return type of `GetMetadata`, representing the aggregated metadata.
*   `Newtonsoft.Json.Linq.JObject`: Used for flexible representation of version metadata.

**Used By**:
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this interface to collect metadata during the streaming processing of resources.

**See Also**:
*   `[PublishingOperationMetadata](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\PublishingOperationMetadata.cs)`: The data structure that holds the collected metadata.