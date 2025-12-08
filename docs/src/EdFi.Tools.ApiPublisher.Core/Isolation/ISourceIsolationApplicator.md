# ISourceIsolationApplicator Interface

**Purpose**: Defines a contract for applying source isolation to data.
**Architectural Role**: Service/Interface
**Design Patterns**: Strategy (implied, as different implementations would represent different isolation strategies)
**Key Responsibilities**:
*   Applying source snapshot identifiers to data.

## TECHNICAL DETAILS

### Dependencies
This interface depends on the `Version` helper class to represent API versions.

### Thread Safety
The interface itself does not dictate thread safety. Implementations must ensure their thread safety guarantees.

## API REFERENCE

### Method Summary

| Method Name                       | Description                                         |
| --------------------------------- | --------------------------------------------------- |
| ApplySourceSnapshotIdentifierAsync | Asynchronously applies a source snapshot identifier. |

## METHOD DOCUMENTATION

### `Task ApplySourceSnapshotIdentifierAsync(Version sourceApiVersion)`
<!-- METHOD: ApplySourceSnapshotIdentifierAsync -->

**Purpose**: Asynchronously applies a source snapshot identifier to the data based on the provided source API version.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| sourceApiVersion | `Version` | The version of the source API for which to apply the isolation. |

**Returns**: `Task` - A task representing the asynchronous operation.

**Throws**:
- `ArgumentNullException`: If `sourceApiVersion` is null.
- `Exception`: Potentially other exceptions depending on the specific implementation of the isolation logic.

**Example**:
```csharp
// Assuming 'applicator' is an instance of a class implementing ISourceIsolationApplicator
// and 'apiVersion' is a Version object representing the source API version.
await applicator.ApplySourceSnapshotIdentifierAsync(apiVersion);
```

**Notes**:
- This method is intended to be implemented by concrete classes that handle the specific logic for isolating data from a particular source API version.
- The exact mechanism of "applying a source snapshot identifier" will vary based on the implementation.

<!-- END_METHOD: ApplySourceSnapshotIdentifierAsync -->

## USAGE EXAMPLES

This interface is designed to be implemented by concrete classes. A typical usage pattern would involve dependency injection:

```csharp
// Example of how a service might use ISourceIsolationApplicator
public class DataProcessingService
{
    private readonly ISourceIsolationApplicator _isolationApplicator;
    private readonly Version _sourceVersion;

    public DataProcessingService(ISourceIsolationApplicator isolationApplicator, Version sourceVersion)
    {
        _isolationApplicator = isolationApplicator;
        _sourceVersion = sourceVersion;
    }

    public async Task ProcessDataAsync()
    {
        // Apply isolation before processing data
        await _isolationApplicator.ApplySourceSnapshotIdentifierAsync(_sourceVersion);

        // ... proceed with data processing ...
    }
}
```

## RELATIONSHIPS

### Depends On
- `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Used to represent the version of the source API.

### Used By
- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This interface is likely used by components that process streaming resources to manage data isolation.

### See Also
- `[EdFi.Tools.ApiPublisher.Core.Isolation](docs\src\EdFi.Tools.ApiPublisher.Core\Isolation\index.md)`: Namespace containing isolation-related interfaces and classes.