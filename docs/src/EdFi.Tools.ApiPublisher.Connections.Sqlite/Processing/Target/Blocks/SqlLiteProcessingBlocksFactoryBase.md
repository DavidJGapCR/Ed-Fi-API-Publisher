# SqlLiteProcessingBlocksFactoryBase<TProcessDataMessage>

**Purpose**: An abstract base class for creating dataflow processing blocks that handle inserting JSON data into SQLite tables.
**Architectural Role**: Factory, Service
**Design Patterns**: Factory Method, Template Method
**Key Responsibilities**:
*   Abstractly defines the creation of dataflow blocks for processing resource messages.
*   Manages the creation and retrieval of SQLite table schemas and names based on resource URLs.
*   Handles the insertion of JSON data into SQLite tables with retry logic.

## TECHNICAL DETAILS

### Dependencies

This class relies on several external components for its functionality:
*   **`Microsoft.Data.Sqlite`**: For interacting with SQLite databases.
*   **`Polly`**: For implementing resilient retry policies for database operations.
*   **`Serilog`**: For logging application events and errors.
*   **`System.Threading.Tasks.Dataflow`**: For building asynchronous dataflow pipelines.
*   **`EdFi.Tools.ApiPublisher.Core`**: Provides core processing interfaces, message types, configuration, and helper utilities.
*   **`EdFi.Tools.ApiPublisher.Connections.Sqlite`**: Provides SQLite-specific helper classes.

### Configuration

The behavior of the retry mechanism is configurable via `Options` passed in `CreateBlocksRequest`:
*   `RetryStartingDelayMilliseconds`: The initial delay for retries.
*   `MaxRetryAttempts`: The maximum number of retry attempts.

### Error Handling

Errors during the SQLite insertion process are caught, logged, and transformed into `ErrorItemMessage` objects. This allows the dataflow pipeline to propagate these errors for further handling.

### Performance Considerations

*   The `TransformManyBlock` is configured with `MaxDegreeOfParallelism = 1`. This ensures that operations within the block are serialized, which is often beneficial for database operations to avoid contention and manage resource usage, especially when creating tables.
*   The `GetOrAdd` operation for `_tableTupleByResourceUrl` ensures that table creation logic is executed only once per unique resource URL.

### Thread Safety

*   The `_tableTupleByResourceUrl` `ConcurrentDictionary` is used to safely manage concurrent access to the cache of table details across multiple threads.

## API REFERENCE

### Method Summary

| Method Signature | Description |
|---|---|
| `CreateProcessingBlocks(CreateBlocksRequest createBlocksRequest)` | Creates and returns the input and output blocks for the dataflow pipeline. |
| `CreateProcessDataMessages(StreamResourcePageMessage<TProcessDataMessage> message, string json)` | Creates a single `TProcessDataMessage` from a given resource page message and JSON string. |

## METHOD DOCUMENTATION

### `CreateProcessingBlocks(CreateBlocksRequest createBlocksRequest)`
<!-- METHOD: CreateProcessingBlocks -->

**Purpose**: Creates and configures the dataflow blocks necessary for processing resource messages, including an input block for receiving messages and an output block for reporting errors.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `createBlocksRequest` | `CreateBlocksRequest` | An object containing configuration and context for block creation. |

**Returns**: `(ITargetBlock<TProcessDataMessage>, ISourceBlock<ErrorItemMessage>)` - A tuple containing the input `ITargetBlock` and the output `ISourceBlock` for error messages.

**Throws**:
- `Exception`: Catches any exceptions that occur during message processing and logs them.

**Example**:
```csharp
var request = new CreateBlocksRequest(apiPublisherSettings, apiPublisherConfiguration, logger);
var (inputBlock, errorBlock) = factory.CreateProcessingBlocks(request);

// Link blocks to the pipeline
// ...
```

**Notes**:
*   This method sets up a `TransformManyBlock` to process incoming `ResourceJsonMessage` objects.
*   For each incoming message, it first ensures the corresponding SQLite table exists (creating it if necessary).
*   It then attempts to insert the JSON data into the SQLite table using a parameterized query.
*   A Polly retry policy is applied to the `ExecuteNonQueryAsync` operation to handle transient database errors.
*   If an error occurs during table creation or data insertion, an `ErrorItemMessage` is generated and returned.

<!-- END_METHOD: CreateProcessingBlocks -->

### `CreateProcessDataMessages(StreamResourcePageMessage<TProcessDataMessage> message, string json)`
<!-- METHOD: CreateProcessDataMessages -->

**Purpose**: Creates a single `TProcessDataMessage` instance from a `StreamResourcePageMessage` and a JSON string.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `message` | `StreamResourcePageMessage<TProcessDataMessage>` | The source message containing resource URL information. |
| `json` | `string` | The JSON content to be included in the message. |

**Returns**: `IEnumerable<TProcessDataMessage>` - An enumerable containing a single `TProcessDataMessage`.

**Example**:
```csharp
var pageMessage = new StreamResourcePageMessage<MyResourceMessage>
{
    ResourceUrl = "/some/resource"
};
var jsonContent = "{ \"key\": \"value\" }";

var processMessage = factory.CreateProcessDataMessages(pageMessage, jsonContent).First();
```

**Notes**:
*   This is a helper method to construct the specific message type expected by the dataflow blocks.

<!-- END_METHOD: CreateProcessDataMessages -->

## USAGE EXAMPLES

### Basic Dataflow Pipeline Integration

This example demonstrates how `SqlLiteProcessingBlocksFactoryBase` can be integrated into a larger dataflow pipeline.

```csharp
// Assume apiPublisherSettings, apiPublisherConfiguration, and logger are initialized
var sqliteConnectionFactory = new Func<SqliteConnection>(() => new SqliteConnection("Data Source=my_database.db"));
var sqliteFactory = new UpsertProcessingBlocksFactory<ResourceJsonMessage>(sqliteConnectionFactory); // Assuming UpsertProcessingBlocksFactory is a concrete implementation

var createBlocksRequest = new CreateBlocksRequest(apiPublisherSettings, apiPublisherConfiguration, logger);
var (inputBlock, errorBlock) = sqliteFactory.CreateProcessingBlocks(createBlocksRequest);

// Link the error block to a handler
var errorLoggerBlock = new ActionBlock<ErrorItemMessage>(error =>
{
    logger.Error("Failed to process resource: {ResourceUrl} - {ResponseContent}", error.ResourceUrl, error.ResponseContent);
    // Handle the error appropriately, e.g., retry, dead-letter queue
});
errorBlock.LinkTo(errorLoggerBlock, new DataflowLinkOptions { PropagateCompletion = true });

// Post messages to the input block
var resourceMessage = new ResourceJsonMessage
{
    ResourceUrl = "/students/v2/students",
    Json = "{ \"studentUniqueId\": \"12345\", \"firstName\": \"Jane\", \"lastName\": \"Doe\" }"
};
await inputBlock.SendAsync(resourceMessage);

// Signal completion and wait for all blocks to finish
inputBlock.Complete();
await errorLoggerBlock.Completion;
```

## RELATIONSHIPS

### Depends On

*   `[SqliteTableNameHelper](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Helpers\SqliteTableNameHelper.md)`: Used to parse schema, table, and suffix information from resource URLs.
*   `[ResourceJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: The type of message processed by the dataflow blocks.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Used to report errors encountered during processing.
*   `[CreateBlocksRequest](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\CreateBlocksRequest.md)`: Contains configuration and context for creating processing blocks.
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: The interface implemented by this class.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Provides configuration settings, including retry parameters.
*   `[StreamResourcePageMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: Used in `CreateProcessDataMessages` to construct messages.
*   `[SqliteConnection](https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqliteconnection)`: Represents a connection to a SQLite database.
*   `[Polly.Policy](https://github.com/App-vNext/Polly)`: Used for implementing retry logic.
*   `[Serilog.ILogger](https://github.com/serilog/serilog)`: Used for logging.
*   `[System.Threading.Tasks.Dataflow.ITargetBlock](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.dataflow.itargetblock-1)`: Interface for dataflow blocks that accept messages.
*   `[System.Threading.Tasks.Dataflow.ISourceBlock](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.dataflow.isourceblock-1)`: Interface for dataflow blocks that produce messages.
*   `[System.Threading.Tasks.Dataflow.TransformManyBlock](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.dataflow.transformmanyblock-2)`: The dataflow block used for processing.

### Used By

*   `[UpsertProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Blocks\UpsertProcessingBlocksFactory.md)`: Likely inherits from this base class to provide concrete implementation.

### See Also

*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: The interface defining the contract for processing block factories.
*   `[SqliteTableNameHelper](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Helpers\SqliteTableNameHelper.md)`: Utility for handling SQLite table naming conventions.