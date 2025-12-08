# Snapshot Class

## CLASS OVERVIEW

**Purpose**: Represents a snapshot of data within the Ed-Fi ODS database, typically used for tracking changes or creating point-in-time copies.
**Architectural Role**: Model
**Design Patterns**: None explicitly recognized.
**Key Responsibilities**:
*   Store unique identifier for a snapshot.
*   Store a human-readable identifier for the snapshot.
*   Store the timestamp when the snapshot was created.

## TECHNICAL DETAILS

### Dependencies

This class has dependencies on serialization components for handling GUIDs and JSON.

*   `[GuidConverter](docs\src\EdFi.Tools.ApiPublisher.Tests\Serialization\GuidConverter.md)`: Custom JSON converter for handling `Guid` types.
*   `Newtonsoft.Json`: A popular .NET JSON framework used for JSON serialization and deserialization.

## API REFERENCE

### Property Summary

| Property Name        | Type   | Description                                   |
|----------------------|--------|-----------------------------------------------|
| `Id`                 | `Guid` | The unique identifier for the Snapshot resource. |
| `SnapshotIdentifier` | `string` | The unique identifier of the snapshot.        |
| `SnapshotDateTime`   | `DateTime` | The date and time that the snapshot was initiated. |

## METHOD DOCUMENTATION

There are no public methods defined in this class. All functionality is exposed through its public properties.

## USAGE EXAMPLES

### Basic Snapshot Creation

This example demonstrates how to create and populate a `Snapshot` object.

```csharp
var snapshot = new Snapshot
{
    Id = Guid.NewGuid(),
    SnapshotIdentifier = "InitialSnapshot_20231027",
    SnapshotDateTime = DateTime.UtcNow
};

Console.WriteLine($"Snapshot ID: {snapshot.Id}");
Console.WriteLine($"Snapshot Identifier: {snapshot.SnapshotIdentifier}");
Console.WriteLine($"Snapshot Date/Time: {snapshot.SnapshotDateTime}");
```

## RELATIONSHIPS

### Depends On

*   `[GuidConverter](docs\src\EdFi.Tools.ApiPublisher.Tests\Serialization\GuidConverter.md)`: Used to customize the JSON serialization of the `Id` property.
*   `Newtonsoft.Json`: The underlying library used for JSON serialization and deserialization, enabling the use of attributes like `[JsonProperty]`.

### Used By

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: This class likely uses `Snapshot` objects to manage versioning information.
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This class might interact with `Snapshot` objects during the processing of streaming resources.

### See Also

*   `[GuidConverter](docs\src\EdFi.Tools.ApiPublisher.Tests\Serialization\GuidConverter.md)`: For details on custom GUID serialization.