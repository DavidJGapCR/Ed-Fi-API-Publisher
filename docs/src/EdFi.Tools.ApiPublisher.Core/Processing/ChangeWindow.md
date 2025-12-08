# ChangeWindow Class

## CLASS OVERVIEW

**Purpose**: Represents a range of change versions for data synchronization.
**Architectural Role**: Model
**Design Patterns**: None recognized.
**Key Responsibilities**:
- Define a minimum and maximum change version.
- Validate that change versions are non-negative.

## TECHNICAL DETAILS

### Error Handling

The `MinChangeVersion` and `MaxChangeVersion` properties throw an `ArgumentOutOfRangeException` if a negative value is assigned, as change versions are expected to be non-negative.

## API REFERENCE

### Property Summary

| Property Name | Type | Description |
|---|---|---|
| `MinChangeVersion` | `long` | Gets or sets the minimum change version in the window. |
| `MaxChangeVersion` | `long` | Gets or sets the maximum change version in the window. |

## METHOD DOCUMENTATION

### `MinChangeVersion` Property
<!-- PROPERTY: MinChangeVersion -->

**Purpose**: Gets or sets the minimum change version in the window.

**Notes**:
- Assigning a negative value will result in an `ArgumentOutOfRangeException`.

<!-- END_PROPERTY: MinChangeVersion -->

### `MaxChangeVersion` Property
<!-- PROPERTY: MaxChangeVersion -->

**Purpose**: Gets or sets the maximum change version in the window.

**Notes**:
- Assigning a negative value will result in an `ArgumentOutOfRangeException`.

<!-- END_PROPERTY: MaxChangeVersion -->

## USAGE EXAMPLES

### Basic Instantiation

```csharp
var window = new ChangeWindow
{
    MinChangeVersion = 100,
    MaxChangeVersion = 200
};

Console.WriteLine($"Change Window: {window.MinChangeVersion} - {window.MaxChangeVersion}");
```

### Handling Invalid Change Versions

```csharp
try
{
    var invalidWindow = new ChangeWindow
    {
        MinChangeVersion = -1
    };
}
catch (ArgumentOutOfRangeException ex)
{
    Console.WriteLine($"Error: {ex.Message}");
    // Expected output: Error: Change versions must be greater than 0. (Parameter 'value')
}
```

## RELATIONSHIPS

### Depends On

- `System.ArgumentOutOfRangeException`: Used for validating input values.

### Used By

- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses `ChangeWindow` to define the range of changes to process.

### See Also

- `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Potentially related to versioning concepts within the API Publisher.