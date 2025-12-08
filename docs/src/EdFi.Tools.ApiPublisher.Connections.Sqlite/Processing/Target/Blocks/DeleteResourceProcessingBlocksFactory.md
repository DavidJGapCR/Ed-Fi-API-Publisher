# DeleteResourceProcessingBlocksFactory

**Purpose**: A factory responsible for creating processing blocks specifically for handling resource deletions in a SQLite database.
**Architectural Role**: Factory
**Design Patterns**: Factory Method, Template Method (inherits from `SqlLiteProcessingBlocksFactoryBase`)
**Key Responsibilities**:
*   Instantiate and configure processing blocks for delete operations.
*   Define the specific table suffix used for delete operations.

## TECHNICAL DETAILS

### Dependencies

This class relies on the following external components:

*   `Microsoft.Data.Sqlite`: For interacting with SQLite databases.
*   `EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Target.Messages.DeletesJsonMessage`: The message type processed by the blocks created by this factory.
*   `EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Target.Blocks.SqlLiteProcessingBlocksFactoryBase`: The base class providing common functionality for SQLite processing block factories.

### Configuration

The factory is configured via a `Func<SqliteConnection>` delegate, which is responsible for providing new SQLite connections. This allows for flexible connection management strategies.

## API REFERENCE

### Method Summary

| Method Signature | Description |
|---|---|
| `DeleteResourceProcessingBlocksFactory(Func<SqliteConnection> createConnection)` | Initializes a new instance of the `DeleteResourceProcessingBlocksFactory` class. |

### Property Summary

| Property Signature | Description |
|---|---|
| `TableSuffix` | Gets the suffix used for identifying delete-related tables in the SQLite database. |

## METHOD DOCUMENTATION

### `DeleteResourceProcessingBlocksFactory(Func<SqliteConnection> createConnection)`
<!-- METHOD: DeleteResourceProcessingBlocksFactory -->

**Purpose**: Initializes a new instance of the `DeleteResourceProcessingBlocksFactory` class with a provided SQLite connection factory.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `createConnection` | `Func<SqliteConnection>` | A delegate that creates and returns a new `SqliteConnection` instance. |

**Returns**: `void` - This is a constructor.

**Throws**:
- `ArgumentNullException`: If `createConnection` is null.

**Example**:
```csharp
var connectionFactory = () => new SqliteConnection("Data Source=myDatabase.db");
var factory = new DeleteResourceProcessingBlocksFactory(connectionFactory);
```

**Notes**:
- The `createConnection` delegate is crucial for managing the lifecycle and creation of database connections.

<!-- END_METHOD: DeleteResourceProcessingBlocksFactory -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This factory is typically used internally by the API publisher's processing pipeline. It's responsible for creating the specific processing blocks needed to handle delete operations.

```csharp
// Assume 'connectionFactory' is a Func<SqliteConnection> that provides SQLite connections.
// Assume 'resourceName' is the name of the resource being processed (e.g., "students").

// Instantiate the factory
var deleteFactory = new DeleteResourceProcessingBlocksFactory(connectionFactory);

// The factory would then be used by a higher-level component to create processing blocks.
// For example, a streaming resource processor might use this factory to get blocks
// for handling a stream of delete messages for a specific resource.

// Example of how a processing block might be obtained (internal logic not shown here):
// var processingBlocks = deleteFactory.CreateProcessingBlocks(resourceName);
```

## RELATIONSHIPS

### Depends On
*   `[SqlLiteProcessingBlocksFactoryBase](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Blocks\SqlLiteProcessingBlocksFactoryBase.md)`: This class inherits from `SqlLiteProcessingBlocksFactoryBase`, leveraging its common functionality for SQLite processing block creation.
*   `[DeletesJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: This is the specific message type that the processing blocks created by this factory are designed to handle.
*   `[Microsoft.Data.Sqlite.SqliteConnection]`: The underlying database connection type used for SQLite operations.

### Used By
*   This class is likely used by components responsible for orchestrating the processing of API changes, specifically when handling delete operations. Its role is to provide the specialized logic for SQLite-based delete processing.

### See Also
*   `[SqlLiteProcessingBlocksFactoryBase](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Blocks\SqlLiteProcessingBlocksFactoryBase.md)`: For understanding the base implementation and common patterns.
*   `[EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Target.Messages.DeletesJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: For understanding the data structure being processed.