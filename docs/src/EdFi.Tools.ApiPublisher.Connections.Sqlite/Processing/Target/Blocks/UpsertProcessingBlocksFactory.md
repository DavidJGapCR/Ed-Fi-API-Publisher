# UpsertProcessingBlocksFactory

**Purpose**: A factory responsible for creating processing blocks specifically for upsert operations within the SQLite connection context.
**Architectural Role**: Factory
**Design Patterns**: Factory Method
**Key Responsibilities**:
*   Instantiates and configures processing blocks tailored for upserting data into SQLite tables.
*   Defines the specific table suffix used for upsert-related operations.

## TECHNICAL DETAILS

### Dependencies

*   `Microsoft.Data.Sqlite`: Used for interacting with SQLite databases.
*   `EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Target.Blocks.SqlLiteProcessingBlocksFactoryBase<UpsertsJsonMessage>`: The base class providing common functionality for SQLite processing block factories.
*   `EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Target.Messages.UpsertsJsonMessage`: The message type that this factory is designed to process.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `CreateProcessingBlocks` | Creates a collection of processing blocks for handling upsert operations. |

### Property Summary

| Property Name | Type | Description |
|---|---|---|
| `TableSuffix` | `string` | Gets the suffix appended to table names for upsert operations. |

## METHOD DOCUMENTATION

### `CreateProcessingBlocks(UpsertsJsonMessage message)`
<!-- METHOD: CreateProcessingBlocks -->

**Purpose**: Creates a collection of processing blocks designed to handle the upserting of data from the provided `UpsertsJsonMessage` into SQLite tables.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| message | `UpsertsJsonMessage` | The message containing the data to be upserted. |

**Returns**: `IEnumerable<IProcessingBlock>` - An enumerable collection of processing blocks responsible for the upsert operation.

**Throws**:
- `ArgumentNullException`: If the provided `message` is null.

**Example**:
```csharp
var upsertMessage = new UpsertsJsonMessage(/* ... data ... */);
var factory = new UpsertProcessingBlocksFactory(() => new SqliteConnection("Data Source=mydatabase.db"));
var processingBlocks = factory.CreateProcessingBlocks(upsertMessage);

foreach (var block in processingBlocks)
{
    block.Process();
}
```

**Notes**:
*   This method leverages the base class's functionality to construct the appropriate processing blocks.
*   The `TableSuffix` property is used internally to determine the target table for upserts.

<!-- END_METHOD: CreateProcessingBlocks -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to create an instance of `UpsertProcessingBlocksFactory` and use it to generate processing blocks for an `UpsertsJsonMessage`.

```csharp
using EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Target.Blocks;
using EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Target.Messages;
using Microsoft.Data.Sqlite;

// Assume a SqliteConnection factory function is available
Func<SqliteConnection> connectionFactory = () => new SqliteConnection("Data Source=myapi.db");

// Create an instance of the factory
var upsertFactory = new UpsertProcessingBlocksFactory(connectionFactory);

// Prepare an UpsertsJsonMessage (replace with actual data population)
var upsertMessage = new UpsertsJsonMessage
{
    ResourceName = "Student",
    Data = new List<object> { new { StudentUniqueId = "123", FirstName = "John", LastName = "Doe" } }
};

// Create the processing blocks
var processingBlocks = upsertFactory.CreateProcessingBlocks(upsertMessage);

// Execute the processing blocks
foreach (var block in processingBlocks)
{
    block.Process();
}
```

## RELATIONSHIPS

### Depends On

*   `[SqlLiteProcessingBlocksFactoryBase](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Blocks\SqlLiteProcessingBlocksFactoryBase.md)`: Provides the foundational logic for creating SQLite processing blocks.
*   `[UpsertsJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: The specific message type this factory is designed to handle, containing data for upsert operations.
*   `[Microsoft.Data.Sqlite.SqliteConnection](xref:Microsoft.Data.Sqlite.SqliteConnection)`: The underlying database connection object used to interact with the SQLite database.

### Used By

*   This class is typically used by components responsible for orchestrating the data publishing process, which need to create specific processing logic based on the type of data operation (e.g., upsert).

### See Also

*   `[SqlLiteProcessingBlocksFactoryBase](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Blocks\SqlLiteProcessingBlocksFactoryBase.md)`: For understanding the commonalities in SQLite processing block creation.
*   `[UpsertsJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: For understanding the structure of data processed by this factory.