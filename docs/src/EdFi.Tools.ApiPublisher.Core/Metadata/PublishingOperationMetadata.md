# PublishingOperationMetadata

**Purpose**: Represents the metadata associated with a publishing operation, capturing state and configuration relevant to the process.
**Architectural Role**: Model
**Design Patterns**: None explicitly recognizable.
**Key Responsibilities**:
*   Stores information about the current change version.
*   Holds metadata related to source and target API versions.
*   Defines the change window for processing.
*   Tracks the count of processed items per resource path.

## TECHNICAL DETAILS

### Dependencies

*   `Newtonsoft.Json.Linq.JObject`: Used for storing version-specific metadata in a flexible JSON format.
*   `EdFi.Tools.ApiPublisher.Core.Processing.ChangeWindow`: Represents the time window for change tracking.

## API REFERENCE

### Property Summary

| Property Name | Type | Description |
|---|---|---|
| CurrentChangeVersion | `long?` | The current change version of the data source. Null if not yet determined or applicable. |
| SourceVersionMetadata | `JObject` | Metadata pertaining to the source API version. |
| TargetVersionMetadata | `JObject` | Metadata pertaining to the target API version. |
| ChangeWindow | `ChangeWindow` | The configured change window for the publishing operation. |
| ResourceItemCountByPath | `IReadOnlyDictionary<string, long>` | A read-only dictionary mapping resource paths to their respective item counts. |

## METHOD DOCUMENTATION

There are no public methods defined in this `record` type. All functionality is accessed via its properties.

## USAGE EXAMPLES

### Basic Instantiation and Population

```csharp
var metadata = new PublishingOperationMetadata
{
    CurrentChangeVersion = 12345L,
    SourceVersionMetadata = JObject.Parse(@"{""version"": ""2.0"", ""schema"": ""EdFi""}"),
    TargetVersionMetadata = JObject.Parse(@"{""version"": ""3.3"", ""schema"": ""EdFi""}"),
    ChangeWindow = new ChangeWindow(DateTime.UtcNow.AddDays(-1), DateTime.UtcNow),
    ResourceItemCountByPath = new Dictionary<string, long>
    {
        { "/students", 1000L },
        { "/schools", 50L }
    }
};

Console.WriteLine($"Current Change Version: {metadata.CurrentChangeVersion}");
Console.WriteLine($"Source Version: {metadata.SourceVersionMetadata["version"]}");
Console.WriteLine($"Student Count: {metadata.ResourceItemCountByPath["/students"]}");
```

## RELATIONSHIPS

### Depends On

*   `[ChangeWindow](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeWindow.md)`: Used to define the time frame for processing changes.
*   `Newtonsoft.Json.Linq.JObject`: Used for flexible storage of version metadata.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely used to store and retrieve publishing state during streaming operations.

### See Also

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`