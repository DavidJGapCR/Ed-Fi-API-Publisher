# PublishingOperationMetadataCollector

**Purpose**: Collects and aggregates metadata related to a publishing operation, including change versions, source and target API metadata, change window information, and resource item counts.
**Architectural Role**: Service
**Design Patterns**: None explicitly, but exhibits characteristics of a Builder pattern for accumulating metadata.
**Key Responsibilities**:
*   Stores and retrieves the current change version of the source API.
*   Stores and retrieves metadata objects representing the source and target API versions.
*   Manages and retrieves the change window configuration for the operation.
*   Aggregates counts of items processed for individual resources.

## TECHNICAL DETAILS

### Thread Safety
The `PublishingOperationMetadataCollector` uses a `ConcurrentDictionary` for `_resourceItemCountByPath`, which ensures thread-safe additions and updates to resource item counts. Other fields (`_currentChangeVersion`, `_sourceVersionMetadata`, `_targetVersionMetadata`, `_changeWindow`) are not inherently thread-safe if accessed concurrently by multiple threads for modification. However, the typical usage pattern involves setting these values once before retrieving the final metadata, mitigating potential concurrency issues.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `SetCurrentChangeVersion` | Sets the current change version from the source API. |
| `SetSourceVersionMetadata` | Sets the version metadata object for the source API. |
| `SetTargetVersionMetadata` | Sets the version metadata object for the target API. |
| `SetChangeWindow` | Sets the change window configuration for the publishing operation. |
| `SetResourceItemCount` | Records the number of items processed for a specific resource path. |
| `GetMetadata` | Retrieves the aggregated publishing operation metadata. |

## METHOD DOCUMENTATION

### `SetCurrentChangeVersion(long? changeVersion)`
<!-- METHOD: SetCurrentChangeVersion -->

**Purpose**: Sets the current change version obtained from the source API. This is typically the highest change version encountered during a polling or synchronization cycle.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `changeVersion` | `long?` | The current change version number. Can be null if no change version is available. |

**Returns**: `void` - This method does not return a value.

**Example**:
```csharp
var metadataCollector = new PublishingOperationMetadataCollector();
metadataCollector.SetCurrentChangeVersion(1234567890L);
```

**Notes**:
- This value is crucial for tracking incremental changes between publishing operations.

<!-- END_METHOD: SetCurrentChangeVersion -->

### `SetSourceVersionMetadata(JObject versionMetadata)`
<!-- METHOD: SetSourceVersionMetadata -->

**Purpose**: Stores the version metadata object retrieved from the source API. This object typically contains detailed information about the source API's schema and configuration.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `versionMetadata` | `JObject` | A JSON object representing the source API's version metadata. |

**Returns**: `void` - This method does not return a value.

**Example**:
```csharp
var sourceMetadataJson = JObject.Parse(@"{ ""version"": ""3.3"", ""build"": 1234 }");
var metadataCollector = new PublishingOperationMetadataCollector();
metadataCollector.SetSourceVersionMetadata(sourceMetadataJson);
```

**Notes**:
- `JObject` is used to allow for flexible and dynamic metadata structures.

<!-- END_METHOD: SetSourceVersionMetadata -->

### `SetTargetVersionMetadata(JObject versionMetadata)`
<!-- METHOD: SetTargetVersionMetadata -->

**Purpose**: Stores the version metadata object retrieved from the target API. This object typically contains detailed information about the target API's schema and configuration.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `versionMetadata` | `JObject` | A JSON object representing the target API's version metadata. |

**Returns**: `void` - This method does not return a value.

**Example**:
```csharp
var targetMetadataJson = JObject.Parse(@"{ ""version"": ""3.3"", ""build"": 5678 }");
var metadataCollector = new PublishingOperationMetadataCollector();
metadataCollector.SetTargetVersionMetadata(targetMetadataJson);
```

**Notes**:
- `JObject` is used to allow for flexible and dynamic metadata structures.

<!-- END_METHOD: SetTargetVersionMetadata -->

### `SetChangeWindow(ChangeWindow changeWindow)`
<!-- METHOD: SetChangeWindow -->

**Purpose**: Sets the `ChangeWindow` object that defines the time frame for changes to be considered during the publishing operation.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `changeWindow` | `ChangeWindow` | An instance of the `ChangeWindow` class defining the start and end of the change window. |

**Returns**: `void` - This method does not return a value.

**Example**:
```csharp
var startTime = DateTime.UtcNow.AddHours(-1);
var endTime = DateTime.UtcNow;
var changeWindow = new ChangeWindow(startTime, endTime);
var metadataCollector = new PublishingOperationMetadataCollector();
metadataCollector.SetChangeWindow(changeWindow);
```

**Notes**:
- If `SetChangeWindow` is called multiple times, only the first call will effectively set the `_changeWindow` due to the null-coalescing assignment (`??=`). This ensures the change window is set only once.

<!-- END_METHOD: SetChangeWindow -->

### `SetResourceItemCount(string resourcePath, long count)`
<!-- METHOD: SetResourceItemCount -->

**Purpose**: Records the number of items processed for a specific resource path. This is useful for tracking the volume of data handled for each resource during the publishing process.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `resourcePath` | `string` | The path or name of the resource (e.g., "students", "teachers"). |
| `count` | `long` | The number of items processed for the specified resource. |

**Returns**: `void` - This method does not return a value.

**Example**:
```csharp
var metadataCollector = new PublishingOperationMetadataCollector();
metadataCollector.SetResourceItemCount("students", 500L);
metadataCollector.SetResourceItemCount("teachers", 150L);
```

**Notes**:
- Uses `ConcurrentDictionary` for thread-safe updates.
- If the `resourcePath` already exists, its count will be updated.

<!-- END_METHOD: SetResourceItemCount -->

### `GetMetadata()`
<!-- METHOD: GetMetadata -->

**Purpose**: Retrieves a `PublishingOperationMetadata` object containing all the collected metadata for the current publishing operation.

**Parameters**:
- None

**Returns**: `PublishingOperationMetadata` - An object encapsulating the current change version, source and target version metadata, change window, and resource item counts.

**Example**:
```csharp
var metadataCollector = new PublishingOperationMetadataCollector();
// ... (set various metadata properties) ...
var metadata = metadataCollector.GetMetadata();

Console.WriteLine($"Current Change Version: {metadata.CurrentChangeVersion}");
Console.WriteLine($"Student Count: {metadata.ResourceItemCountByPath["students"]}");
```

**Notes**:
- This method should be called after all relevant metadata has been set.

<!-- END_METHOD: GetMetadata -->

## USAGE EXAMPLES

### Basic Metadata Collection

This example demonstrates how to instantiate the collector and set various pieces of metadata before retrieving the final `PublishingOperationMetadata` object.

```csharp
using EdFi.Tools.ApiPublisher.Core.Metadata;
using EdFi.Tools.ApiPublisher.Core.Processing;
using Newtonsoft.Json.Linq;
using System;

// Assume ChangeWindow and PublishingOperationMetadata are defined elsewhere
// For demonstration, we'll use placeholder definitions if they aren't in scope.
// In a real scenario, these would be imported.

// Placeholder for ChangeWindow if not in scope
public class ChangeWindow
{
    public DateTime StartTime { get; }
    public DateTime EndTime { get; }
    public ChangeWindow(DateTime start, DateTime end)
    {
        StartTime = start;
        EndTime = end;
    }
}

// Placeholder for PublishingOperationMetadata if not in scope
public class PublishingOperationMetadata
{
    public long? CurrentChangeVersion { get; set; }
    public JObject SourceVersionMetadata { get; set; }
    public JObject TargetVersionMetadata { get; set; }
    public ChangeWindow ChangeWindow { get; set; }
    public System.Collections.Concurrent.ConcurrentDictionary<string, long> ResourceItemCountByPath { get; set; }
}

// Placeholder for IPublishingOperationMetadataCollector if not in scope
public interface IPublishingOperationMetadataCollector
{
    void SetCurrentChangeVersion(long? changeVersion);
    void SetSourceVersionMetadata(JObject versionMetadata);
    void SetTargetVersionMetadata(JObject versionMetadata);
    void SetChangeWindow(ChangeWindow changeWindow);
    void SetResourceItemCount(string resourcePath, long count);
    PublishingOperationMetadata GetMetadata();
}


// --- Actual Example Usage ---
var metadataCollector = new PublishingOperationMetadataCollector();

// Set change version
metadataCollector.SetCurrentChangeVersion(9876543210L);

// Set source and target API version metadata
var sourceMetadata = JObject.Parse(@"{ ""version"": ""3.3"", ""apiVersion"": ""3.3.0"" }");
metadataCollector.SetSourceVersionMetadata(sourceMetadata);

var targetMetadata = JObject.Parse(@"{ ""version"": ""3.3"", ""apiVersion"": ""3.3.0"" }");
metadataCollector.SetTargetVersionMetadata(targetMetadata);

// Set the change window
var startTime = DateTime.UtcNow.AddHours(-2);
var endTime = DateTime.UtcNow.AddMinutes(-5);
var changeWindow = new ChangeWindow(startTime, endTime);
metadataCollector.SetChangeWindow(changeWindow);

// Record item counts for resources
metadataCollector.SetResourceItemCount("students", 1200L);
metadataCollector.SetResourceItemCount("staff", 350L);
metadataCollector.SetResourceItemCount("schools", 100L);

// Retrieve the aggregated metadata
PublishingOperationMetadata collectedMetadata = metadataCollector.GetMetadata();

Console.WriteLine($"--- Publishing Operation Metadata ---");
Console.WriteLine($"Current Change Version: {collectedMetadata.CurrentChangeVersion}");
Console.WriteLine($"Source Metadata Version: {collectedMetadata.SourceVersionMetadata?["version"]}");
Console.WriteLine($"Target Metadata Version: {collectedMetadata.TargetVersionMetadata?["version"]}");
Console.WriteLine($"Change Window Start: {collectedMetadata.ChangeWindow?.StartTime:yyyy-MM-dd HH:mm:ss}");
Console.WriteLine($"Change Window End: {collectedMetadata.ChangeWindow?.EndTime:yyyy-MM-dd HH:mm:ss}");
Console.WriteLine($"Resource Counts:");
foreach (var kvp in collectedMetadata.ResourceItemCountByPath)
{
    Console.WriteLine($"  - {kvp.Key}: {kvp.Value}");
}
```

## RELATIONSHIPS

### Depends On
- `[IPublishingOperationMetadataCollector](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\IPublishingOperationMetadataCollector.md)`: The interface that this class implements, defining the contract for metadata collection.
- `[ChangeWindow](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeWindow.md)`: Represents the time window for changes being processed.
- `[PublishingOperationMetadata](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\PublishingOperationMetadata.md)`: The data transfer object that holds the aggregated metadata.
- `[ConcurrentDictionary](System.Collections.Concurrent.ConcurrentDictionary)`: Used for thread-safe storage of resource item counts.
- `[JObject](Newtonsoft.Json.Linq.JObject)`: Used to represent flexible version metadata from APIs.

### Used By
- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this collector to gather metadata during streaming operations.

### See Also
- `[PublishingOperationMetadata](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\PublishingOperationMetadata.md)`: The structure that holds the collected metadata.
- `[IPublishingOperationMetadataCollector](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\IPublishingOperationMetadataCollector.md)`: The interface defining the collection contract.