## File: ChangeResourceKeyProcessingBlocksFactory.cs

### 1. OVERVIEW
- **Purpose**: Factory for creating processing blocks specifically for handling key changes in SQLite.
- **Architectural Role**: Factory
- **Key Responsibilities**:
    - Instantiates `SqlLiteProcessingBlocksFactoryBase` for key change messages.
    - Defines the specific table suffix for key change data.
- **Design Patterns**: Factory Method

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `SqlLiteProcessingBlocksFactoryBase`, `KeyChangesJsonMessage`, `SqliteConnection`
- **Error Handling**: Inherited from base class.
- **Performance**: Not explicitly detailed, relies on base class implementation.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| ChangeResourceKeyProcessingBlocksFactory | Constructor for the factory. |

### 4. MAIN METHODS
- **Signature**: `ChangeResourceKeyProcessingBlocksFactory(Func<SqliteConnection> createConnection)`
- **Purpose**: Initializes the factory with a connection creation delegate.
- **Key Parameters**: `createConnection`: A function that provides new SQLite connections.
- **Returns**: N/A

### 5. RELATIONSHIPS
- **Depends On**: [`SqlLiteProcessingBlocksFactoryBase`](SqlLiteProcessingBlocksFactoryBase.md), [`KeyChangesJsonMessage`](../Messages/ResourceJsonMessage.md)
- **Used By**: Unknown

## File: UpsertProcessingBlocksFactory.cs

### 1. OVERVIEW
- **Purpose**: Factory for creating SQL Lite processing blocks specifically for upsert operations.
- **Architectural Role**: Factory
- **Key Responsibilities**:
    - Instantiates and configures SQL Lite processing blocks for upserts.
    - Provides a mechanism to generate table suffixes for upsert-related tables.
- **Design Patterns**: Factory Method

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `SqlLiteProcessingBlocksFactoryBase`, `UpsertsJsonMessage`, `Microsoft.Data.Sqlite`
- **Error Handling**: Inherits error handling from `SqlLiteProcessingBlocksFactoryBase`.
- **Performance**: Optimized for SQL Lite upsert operations.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| UpsertProcessingBlocksFactory | Constructor for the factory. |

### 4. MAIN METHODS
- **Signature**: `UpsertProcessingBlocksFactory(Func<SqliteConnection> createConnection)`
- **Purpose**: Initializes the factory with a connection creation delegate.
- **Key Parameters**: `createConnection`: A function that provides a new `SqliteConnection`.
- **Returns**: N/A (Constructor)

### 5. RELATIONSHIPS
- **Depends On**: [`SqlLiteProcessingBlocksFactoryBase`](SqlLiteProcessingBlocksFactoryBase.md), [`UpsertsJsonMessage`](../Messages/ResourceJsonMessage.md)
- **Used By**: Unknown

## File: SqlLiteProcessingBlocksFactoryBase.cs

## 1. OVERVIEW
- **Purpose**: Provides a base implementation for creating dataflow blocks to process and insert JSON data into SQLite tables.
- **Architectural Role**: Factory/Service
- **Key Responsibilities**:
    - Dynamically creates SQLite tables for resources if they don't exist.
    - Inserts JSON data into the appropriate SQLite table with retry logic.
    - Handles errors during data insertion and reports them.
- **Design Patterns**: Factory Method (abstract `CreateProcessingBlocks` and `CreateProcessDataMessages`), Template Method (base class provides structure, derived classes provide specific table suffixes).

## 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Microsoft.Data.Sqlite`, `Polly` for resilience, `Serilog` for logging, `System.Threading.Tasks.Dataflow` for asynchronous processing.
- **Error Handling**: Implements a retry policy for SQLite INSERT operations and catches general exceptions, logging errors and returning `ErrorItemMessage` objects.
- **Performance**: Uses `TransformManyBlock` with `MaxDegreeOfParallelism = 1` to ensure sequential processing of messages for a given resource to avoid race conditions during table creation and insertion.

## 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `CreateProcessingBlocks` | Creates the dataflow blocks for processing `ResourceJsonMessage` and outputting `ErrorItemMessage`. |
| `CreateProcessDataMessages` | Creates `TProcessDataMessage` instances from a `StreamResourcePageMessage`. |

## 4. MAIN METHODS
### `CreateProcessingBlocks`
- **Signature**: `(ITargetBlock<TProcessDataMessage>, ISourceBlock<ErrorItemMessage>) CreateProcessingBlocks(CreateBlocksRequest createBlocksRequest)`
- **Purpose**: Creates and returns the target and source blocks for the dataflow pipeline.
- **Key Parameters**: `createBlocksRequest` - Contains options and configuration for block creation.
- **Returns**: A tuple containing the `ITargetBlock<TProcessDataMessage>` for receiving messages and the `ISourceBlock<ErrorItemMessage>` for outputting errors.

### `CreateProcessDataMessages`
- **Signature**: `IEnumerable<TProcessDataMessage> CreateProcessDataMessages(StreamResourcePageMessage<TProcessDataMessage> message, string json)`
- **Purpose**: Creates a single `TProcessDataMessage` from a streaming message and its JSON content.
- **Key Parameters**: `message` - The incoming streaming message. `json` - The JSON payload to be processed.
- **Returns**: An enumerable containing a single `TProcessDataMessage`.

## 5. RELATIONSHIPS
- **Depends On**: `SqliteTableNameHelper`, `CreateBlocksRequest`, `ErrorItemMessage`, `IProcessingBlocksFactory`, `ResourceJsonMessage`, `StreamResourcePageMessage`, `SqliteConnection`, `Polly`, `Serilog`.
- **Used By**: `UpsertProcessingBlocksFactory`.

## File: DeleteResourceProcessingBlocksFactory.cs

### 1. OVERVIEW
- **Purpose**: Factory for creating processing blocks specifically for deleting resources from a SQLite database.
- **Architectural Role**: Factory
- **Key Responsibilities**:
    - Instantiates `SqlLiteProcessingBlocksFactoryBase` for delete operations.
    - Defines the table suffix for delete-related data.
- **Design Patterns**: Factory Method

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `SqlLiteProcessingBlocksFactoryBase`, `DeletesJsonMessage`, `SqliteConnection`
- **Error Handling**: Inherited from base class.
- **Performance**: Not explicitly detailed, relies on base class implementation.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| DeleteResourceProcessingBlocksFactory | Constructor for the factory. |

### 4. MAIN METHODS
- **Signature**: `DeleteResourceProcessingBlocksFactory(Func<SqliteConnection> createConnection)`
- **Purpose**: Initializes the factory with a connection creation delegate.
- **Key Parameters**: `createConnection`: A function that provides new SQLite connections.
- **Returns**: N/A (Constructor)

### 5. RELATIONSHIPS
- **Depends On**: [`SqlLiteProcessingBlocksFactoryBase`](SqlLiteProcessingBlocksFactoryBase.md), [`DeletesJsonMessage`](../Messages/ResourceJsonMessage.md)
- **Used By**: Unknown