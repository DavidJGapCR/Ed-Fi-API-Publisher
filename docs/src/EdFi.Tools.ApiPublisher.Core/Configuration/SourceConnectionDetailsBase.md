# SourceConnectionDetailsBase Class

## CLASS OVERVIEW

**Purpose**: Represents the base configuration details for a data source connection, including filtering and change version tracking.
**Architectural Role**: Configuration Model
**Design Patterns**: None explicitly recognizable.
**Key Responsibilities**:
*   Stores connection-specific settings for data sources.
*   Manages filtering criteria (include/exclude patterns) for data synchronization.
*   Tracks and serializes the last processed change versions for specific target connections.

## TECHNICAL DETAILS

### Dependencies

*   **Newtonsoft.Json**: Used for JSON serialization and deserialization of change version data.
*   **System.Collections.Generic**: Provides `IDictionary` and `Dictionary` for managing change versions.
*   **System.Linq**: Used for LINQ operations on dictionary properties.

### Configuration

This class is designed to be serialized and deserialized from configuration sources (e.g., JSON files). The `LastChangeVersionsProcessed` property handles the conversion between a JSON string representation and an internal dictionary.

### Thread Safety

The `LastChangeVersionsProcessed` property's getter and setter are not inherently thread-safe if multiple threads attempt to modify the `LastChangeVersionProcessedByTargetName` dictionary concurrently without external synchronization. The `LastChangeVersionProcessedByTargetName` is initialized with `StringComparer.OrdinalIgnoreCase`, which is thread-safe. However, concurrent modifications to the dictionary itself would require explicit locking mechanisms.

## API REFERENCE

### Method Summary Table

| Method Signature | Description |
|---|---|
| `SourceConnectionDetailsBase()` | Initializes a new instance of the `SourceConnectionDetailsBase` class. |

### Property Summary Table

| Property Name | Type | Description |
|---|---|---|
| `IgnoreIsolation` | `bool?` | Gets or sets a value indicating whether to ignore isolation settings for this source. |
| `LastChangeVersionProcessed` | `long?` | Gets or sets the explicitly provided value to use for the last change version processed. |
| `LastChangeVersionsProcessed` | `string` | Gets or sets a JSON object representing the change versions processed by target connection name. |
| `LastChangeVersionProcessedByTargetName` | `IDictionary<string, long>` | Internal dictionary storing the last change version processed for each target connection. |
| `Include` | `string` | Gets or sets a pattern for resources to include. |
| `IncludeOnly` | `string` | Gets or sets a pattern for resources to include exclusively. |
| `Exclude` | `string` | Gets or sets a pattern for resources to exclude. |
| `ExcludeOnly` | `string` | Gets or sets a pattern for resources to exclude exclusively. |

## METHOD DOCUMENTATION

### `SourceConnectionDetailsBase()`
<!-- METHOD: SourceConnectionDetailsBase -->

**Purpose**: Initializes a new instance of the `SourceConnectionDetailsBase` class with default values.

**Parameters**:
None

**Returns**: `void` - This is a constructor.

**Example**:
```csharp
var connectionDetails = new SourceConnectionDetailsBase();
```

**Notes**:
*   Initializes the `LastChangeVersionProcessedByTargetName` dictionary with a case-insensitive comparer.

<!-- END_METHOD: SourceConnectionDetailsBase -->

## USAGE EXAMPLES

### Basic Source Configuration

This example demonstrates how to create and populate a `SourceConnectionDetailsBase` object, including setting filtering and change version information.

```csharp
var sourceConfig = new SourceConnectionDetailsBase
{
    Name = "EdFiApiSource",
    IgnoreIsolation = false,
    LastChangeVersionProcessed = 12345L, // Explicitly set a global last processed version
    Include = "Students,Assessments",
    Exclude = "StaffEducationOrganizationAssignmentAssociation",
    LastChangeVersionsProcessed = @"{ ""EdFiApiTarget1"": 5000, ""EdFiApiTarget2"": 6500 }" // JSON string for target-specific versions
};

// Accessing the parsed target-specific versions
Console.WriteLine($"Last processed for EdFiApiTarget1: {sourceConfig.LastChangeVersionProcessedByTargetName["EdFiApiTarget1"]}");
Console.WriteLine($"Last processed for EdFiApiTarget2: {sourceConfig.LastChangeVersionProcessedByTargetName["EdFiApiTarget2"]}");
```

### Handling Empty or Null Change Version JSON

When deserializing `LastChangeVersionsProcessed`, the system gracefully handles empty or null JSON strings.

```csharp
var sourceConfigEmpty = new SourceConnectionDetailsBase
{
    Name = "EmptySource",
    LastChangeVersionsProcessed = "" // Empty JSON string
};

Console.WriteLine($"Initial count for EmptySource: {sourceConfigEmpty.LastChangeVersionProcessedByTargetName.Count}"); // Output: 0

var sourceConfigNull = new SourceConnectionDetailsBase
{
    Name = "NullSource",
    LastChangeVersionsProcessed = null // Null JSON string
};

Console.WriteLine($"Initial count for NullSource: {sourceConfigNull.LastChangeVersionProcessedByTargetName.Count}"); // Output: 0
```

## RELATIONSHIPS

### Depends On

*   `[NamedConnectionDetailsBase](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\NamedConnectionDetailsBase.md)`: Inherits common named connection properties.
*   `[ISourceConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ISourceConnectionDetails.md)`: Implements the interface defining source connection details.
*   `[Newtonsoft.Json.JsonConvert]`: Used for JSON serialization/deserialization.
*   `[Newtonsoft.Json.Linq.JObject]`: Used for manipulating JSON objects.
*   `[System.Collections.Generic.IDictionary]`: Interface for key-value collections.
*   `[System.Collections.Generic.Dictionary]`: Concrete implementation of `IDictionary`.
*   `[System.Linq.Enumerable]`: Provides LINQ extension methods.
*   `[System.StringComparer]`: Used for case-insensitive dictionary comparisons.

### Used By

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`

### See Also

*   `[ISourceConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ISourceConnectionDetails.md)`
*   `[NamedConnectionDetailsBase](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\NamedConnectionDetailsBase.md)`