# KeyChange Class

## CLASS OVERVIEW

**Purpose**: Represents a change in the key values of a resource, storing both the old and new key values.
**Architectural Role**: Model
**Design Patterns**: N/A
**Key Responsibilities**:
*   Stores the unique identifier and change version of a resource.
*   Holds the old and new key values, which can be represented as objects or dictionaries.
*   Provides a mechanism to convert key value objects into dictionaries for easier serialization or processing.

## TECHNICAL DETAILS

### Dependencies

This class depends on the `EdFi.Tools.ApiPublisher.Tests.Extensions.ToDictionaryExtensions` method to convert the `OldKeyValuesObject` and `NewKeyValuesObject` into `IDictionary<string, object>`.

### Thread Safety

The `KeyChange<TKey>` class is not inherently thread-safe. If multiple threads are accessing and modifying instances of this class concurrently, synchronization mechanisms should be employed externally.

## API REFERENCE

### Property Summary

| Property Name | Type | Description |
|---|---|---|
| Id | `string` | Gets or sets the unique identifier of the resource. |
| ChangeVersion | `long` | Gets or sets the version number indicating the change. |
| OldKeyValuesObject | `TKey` | Gets or sets the object representing the old key values. This property is ignored by JSON serialization. |
| NewKeyValuesObject | `TKey` | Gets or sets the object representing the new key values. This property is ignored by JSON serialization. |
| OldKeyValues | `IDictionary<string, object>` | Gets or sets the dictionary representing the old key values. If not explicitly set, it is populated by converting `OldKeyValuesObject` to a dictionary. |
| NewKeyValues | `IDictionary<string, object>` | Gets or sets the dictionary representing the new key values. If not explicitly set, it is populated by converting `NewKeyValuesObject` to a dictionary. |

## METHOD DOCUMENTATION

There are no public methods defined in this class. All functionality is exposed through properties.

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to create a `KeyChange` object and populate its properties.

```csharp
// Assuming TKey is a class representing the key structure, e.g., SchoolKey
public class SchoolKey
{
    public string SchoolId { get; set; }
    public int GraduationYear { get; set; }
}

// Create an instance of KeyChange for SchoolKey
var keyChange = new KeyChange<SchoolKey>
{
    Id = "some-resource-id",
    ChangeVersion = 12345,
    OldKeyValuesObject = new SchoolKey { SchoolId = "OldSchool101", GraduationYear = 2022 },
    NewKeyValuesObject = new SchoolKey { SchoolId = "NewSchool101", GraduationYear = 2023 }
};

// Accessing the converted dictionary values
var oldValues = keyChange.OldKeyValues; // Will be populated from OldKeyValuesObject
var newValues = keyChange.NewKeyValues; // Will be populated from NewKeyValuesObject

// Example of accessing a specific value from the dictionary
var oldSchoolId = oldValues["SchoolId"]; // "OldSchool101"
var newGraduationYear = newValues["GraduationYear"]; // 2023
```

### Using with Explicit Dictionary Values

This example shows how to directly set the `OldKeyValues` and `NewKeyValues` properties as dictionaries.

```csharp
var keyChangeWithDict = new KeyChange<object> // Using object as TKey when not directly using object properties
{
    Id = "another-resource-id",
    ChangeVersion = 67890,
    OldKeyValues = new Dictionary<string, object>
    {
        { "StudentUniqueId", "student123" },
        { "SchoolYear", 2023 }
    },
    NewKeyValues = new Dictionary<string, object>
    {
        { "StudentUniqueId", "student123" },
        { "SchoolYear", 2024 }
    }
};

var oldStudentId = keyChangeWithDict.OldKeyValues["StudentUniqueId"]; // "student123"
```

## RELATIONSHIPS

### Depends On

*   `[EdFi.Tools.ApiPublisher.Tests.Extensions.ToDictionaryExtensions](docs\src\EdFi.Tools.ApiPublisher.Tests\Extensions\ToDictionaryExtensions.md)`: Used to convert key value objects into dictionaries.

### Used By

*   This class is likely used by components that process resource changes and need to track modifications to resource keys. Specific classes are not detailed in the provided context.

### See Also

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`