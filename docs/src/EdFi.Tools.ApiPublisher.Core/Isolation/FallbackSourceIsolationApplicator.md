# FallbackSourceIsolationApplicator

**Purpose**: A fallback implementation of `ISourceIsolationApplicator` that performs no action.
**Architectural Role**: Service
**Design Patterns**: None
**Key Responsibilities**:
*   Provides a no-operation implementation for source isolation.
*   Satisfies the `ISourceIsolationApplicator` interface contract.

## TECHNICAL DETAILS

### Dependencies

This class has no significant external dependencies beyond the .NET framework itself.

### Thread Safety

The `FallbackSourceIsolationApplicator` is thread-safe as it contains no mutable state and its methods are idempotent.

## API REFERENCE

### Method Summary

| Method Name                                 | Description                                                              |
| ------------------------------------------- | ------------------------------------------------------------------------ |
| `ApplySourceSnapshotIdentifierAsync`        | Applies a source snapshot identifier asynchronously (no-operation).      |

## METHOD DOCUMENTATION

### `ApplySourceSnapshotIdentifierAsync(Version sourceApiVersion)`
<!-- METHOD: ApplySourceSnapshotIdentifierAsync -->

**Purpose**: Applies a source snapshot identifier asynchronously. This implementation is a no-operation and completes immediately.

**Parameters**:
| Name | Type | Description |
|---|---|---|
| sourceApiVersion | `Version` | The version of the source API for which to apply the snapshot identifier. This parameter is not used by this implementation. |

**Returns**: `Task` - A completed task representing the asynchronous operation.

**Throws**:
- None

**Example**:
```csharp
var applicator = new FallbackSourceIsolationApplicator();
await applicator.ApplySourceSnapshotIdentifierAsync(new Version("11.0"));
// The operation completes immediately with no side effects.
```

**Notes**:
- This method is intended to be used when source isolation is not required or is handled by another mechanism.
- It fulfills the contract of the `ISourceIsolationApplicator` interface without introducing any specific logic.

<!-- END_METHOD: ApplySourceSnapshotIdentifierAsync -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This class is typically instantiated when a concrete implementation of `ISourceIsolationApplicator` is required, but no actual isolation logic needs to be applied.

```csharp
// Assume this is part of a larger system where an ISourceIsolationApplicator is injected.
// If no specific isolation is needed, FallbackSourceIsolationApplicator can be used.

ISourceIsolationApplicator isolationApplicator = new FallbackSourceIsolationApplicator();

// Later in the process, when applying snapshot identifiers:
await isolationApplicator.ApplySourceSnapshotIdentifierAsync(new Version("11.0"));
```

## RELATIONSHIPS

### Depends On

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Used as a parameter type for the `ApplySourceSnapshotIdentifierAsync` method.
*   `[ISourceIsolationApplicator](docs\src\EdFi.Tools.ApiPublisher.Core\Isolation\ISourceIsolationApplicator.md)`: This class implements this interface.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This class may use `FallbackSourceIsolationApplicator` when source isolation is not configured or required.

### See Also

*   `[ISourceIsolationApplicator](docs\src\EdFi.Tools.ApiPublisher.Core\Isolation\ISourceIsolationApplicator.md)`: The interface that this class implements.