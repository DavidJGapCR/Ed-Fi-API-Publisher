# IChangeVersionProcessedWriter Interface

## CLASS OVERVIEW

**Purpose**: Defines a contract for writing processed change versions to a persistent store.
**Architectural Role**: Service/Repository Abstraction
**Design Patterns**: Dependency Inversion Principle (through interface), potentially Strategy if multiple implementations exist.
**Key Responsibilities**:
*   Abstracting the mechanism for persisting the last successfully processed change version for a given data source and target.
*   Enabling different storage mechanisms (e.g., database, file system) for tracking processed versions.
*   Facilitating the resumption of processing from the last known checkpoint.

## TECHNICAL DETAILS

### Dependencies

This interface relies on the following external types:

*   `Microsoft.Extensions.Configuration.IConfigurationSection`: Used to provide configuration details for the storage mechanism.
*   `System.Threading.Tasks.Task`: Indicates that the operations are asynchronous.

### Configuration

Implementations of this interface will likely require configuration settings to determine how and where to store the processed change versions. These settings are passed via the `configurationStoreSection` parameter.

### Error Handling

Implementations should consider potential errors during the write operation, such as network issues, database connection failures, or insufficient permissions. These should be handled appropriately, potentially by throwing specific exceptions.

### Thread Safety

The interface itself does not dictate thread safety. Implementations must ensure their own thread safety if they are intended to be used concurrently.

## API REFERENCE

### Method Summary Table

| Method Name | Description |
|---|---|
| `SetProcessedChangeVersionAsync` | Asynchronously records the last successfully processed change version for a given source and target. |

## METHOD DOCUMENTATION

### `Task SetProcessedChangeVersionAsync(string sourceConnectionName, string targetConnectionName, long changeVersion, IConfigurationSection configurationStoreSection)`
<!-- METHOD: SetProcessedChangeVersionAsync -->

**Purpose**: Asynchronously records the last successfully processed change version for a given source and target connection pair. This allows for resuming processing from the last known point in case of interruptions.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `sourceConnectionName` | `string` | The name of the source connection configuration. |
| `targetConnectionName` | `string` | The name of the target connection configuration. |
| `changeVersion` | `long` | The change version that has been successfully processed up to this point. |
| `configurationStoreSection` | `IConfigurationSection` | A section of the application's configuration containing settings for the storage mechanism used to persist the processed change version. |

**Returns**: `Task` - A task representing the asynchronous operation.

**Throws**:
- `ArgumentNullException`: If `sourceConnectionName`, `targetConnectionName`, or `configurationStoreSection` is null.
- `InvalidOperationException`: If the `changeVersion` is negative.
- Custom exceptions related to storage failures (e.g., `StorageWriteException`).

**Example**:
```csharp
// Assuming 'writer' is an instance of a class implementing IChangeVersionProcessedWriter
// and 'configSection' is a valid IConfigurationSection.
await writer.SetProcessedChangeVersionAsync(
    "MySourceDb",
    "MyTargetApi",
    12345L,
    configSection);
```

**Notes**:
- Implementations are responsible for ensuring that the `changeVersion` is persisted reliably.
- The combination of `sourceConnectionName` and `targetConnectionName` should uniquely identify a processing context.
- The `configurationStoreSection` provides the necessary details for the implementation to connect to and write to its designated storage.

<!-- END_METHOD: SetProcessedChangeVersionAsync -->

## USAGE EXAMPLES

### Basic Persistence

This example demonstrates how a `StreamingResourceProcessor` might use an implementation of `IChangeVersionProcessedWriter` to record the last processed change version.

```csharp
// Assume 'processor' is an instance of StreamingResourceProcessor
// Assume 'writer' is an instance of a concrete IChangeVersionProcessedWriter implementation
// Assume 'configuration' is an IConfiguration object
// Assume 'sourceConnectionName' and 'targetConnectionName' are defined

long lastSuccessfullyProcessedChangeVersion = 0; // Initialize or retrieve from a checkpoint

// ... processing logic ...

// After successfully processing a batch of changes up to 'currentChangeVersion'
await writer.SetProcessedChangeVersionAsync(
    sourceConnectionName,
    targetConnectionName,
    currentChangeVersion,
    configuration.GetSection("ChangeVersionStore"));

lastSuccessfullyProcessedChangeVersion = currentChangeVersion;
```

## RELATIONSHIPS

### Depends On

*   `[IConfigurationSection](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationsection)`: Used to pass configuration settings for the storage mechanism.
*   `[Task](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task)`: Indicates that the primary operation is asynchronous.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this interface to persist the state of processed change versions.

### See Also

*   `[IChangeProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IChangeProcessor.md)`: Related interface for processing changes.
*   `[IChangeVersionProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IChangeVersionProvider.md)`: Interface for retrieving change versions.