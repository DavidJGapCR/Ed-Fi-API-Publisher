# ChangeResourceKeyProcessingBlocksFactory

**Purpose**: A factory responsible for creating processing blocks specifically for handling changes to resource keys within a SQLite database.
**Architectural Role**: Factory
**Design Patterns**: Factory Method
**Key Responsibilities**:
*   Instantiate and configure processing blocks for resource key changes.
*   Provide a mechanism to create SQLite connections for processing.
*   Define the specific table suffix used for key change data.

## TECHNICAL DETAILS

### Dependencies

This class relies on the following external components:

*   `Microsoft.Data.Sqlite`: For interacting with SQLite databases.
*   `EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Target.Messages.KeyChangesJsonMessage`: The message type that this factory is designed to process.
*   `EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Target.Blocks.SqlLiteProcessingBlocksFactoryBase<TMessage>`: The base class from which this factory inherits, providing core SQLite processing block creation logic.

### Configuration

The factory is configured via a `Func<SqliteConnection>` delegate, which is responsible for providing new SQLite connections when needed. This allows for flexible connection management strategies.

## API REFERENCE

### Constructor

#### `ChangeResourceKeyProcessingBlocksFactory(Func<SqliteConnection> createConnection)`
**Purpose**: Initializes a new instance of the `ChangeResourceKeyProcessingBlocksFactory` class.

**Parameters**:
| Name | Type | Description |
|---|---|---|
| createConnection | `Func<SqliteConnection>` | A function that creates and returns a new `SqliteConnection` instance. |

**Example**:
```csharp
var connectionFactory = () => new SqliteConnection("Data Source=my_database.db");
var factory = new ChangeResourceKeyProcessingBlocksFactory(connectionFactory);
```

### Properties

#### `TableSuffix`
**Purpose**: Gets the suffix used for identifying tables related to key changes.

**Returns**: `string` - The string "KeyChanges".

**Example**:
```csharp
string suffix = factory.TableSuffix; // suffix will be "KeyChanges"
```

## USAGE EXAMPLES

### Basic Instantiation

This example demonstrates how to create an instance of the factory with a simple SQLite connection provider.

```csharp
using EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Target.Blocks;
using Microsoft.Data.Sqlite;

// Define a function to create SQLite connections
Func<SqliteConnection> createSqliteConnection = () =>
{
    // Replace with your actual SQLite connection string
    var connectionString = "Data Source=./api-publisher.db";
    return new SqliteConnection(connectionString);
};

// Instantiate the factory
var keyChangesFactory = new ChangeResourceKeyProcessingBlocksFactory(createSqliteConnection);

// The factory can now be used to create processing blocks for key changes.
// For example, to get the table name:
// string tableName = $"SomeResource{keyChangesFactory.TableSuffix}";
```

## RELATIONSHIPS

### Depends On
*   `[SqlLiteProcessingBlocksFactoryBase](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Blocks\SqlLiteProcessingBlocksFactoryBase.md)`: Provides the base implementation for creating SQLite processing blocks.
*   `[KeyChangesJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: Specifies the message type that this factory is designed to handle.
*   `[Microsoft.Data.Sqlite.SqliteConnection]`: Represents a connection to a SQLite database.

### Used By
*   (This information is not directly available from the provided code snippet but would typically be found by analyzing call sites.)

### See Also
*   `[SqlLiteProcessingBlocksFactoryBase](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Blocks\SqlLiteProcessingBlocksFactoryBase.md)`: For understanding the base class functionality.
*   `[KeyChangesJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: For understanding the data structure being processed.