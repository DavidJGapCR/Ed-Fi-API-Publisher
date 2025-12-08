# SavePublishingOperationMetadataFinalizationActivity

**Purpose**: This class is responsible for saving the metadata of a publishing operation to a SQLite database as a finalization step.
**Architectural Role**: Service / Finalizer
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
*   Creates necessary tables in the SQLite database if they do not exist.
*   Saves the overall publishing operation metadata.
*   Saves the count of items processed for each resource.

## TECHNICAL DETAILS

### Dependencies

This class depends on the following external components:

*   `IPublishingOperationMetadataCollector`: To retrieve the metadata collected during the publishing process.
*   `Func<SqliteConnection>`: A factory function to create new SQLite database connections.

### Error Handling

The class relies on the underlying `SqliteConnection` and `SqliteCommand` operations to handle database-related errors. Specific exception handling for database operations is not explicitly implemented within this class, assuming that calling code will manage potential exceptions.

## API REFERENCE

### Method Summary

| Method Signature | Description |
|---|---|
| `Task Execute()` | Executes the finalization activity to save publishing operation metadata. |

## METHOD DOCUMENTATION

### `Task Execute()`
<!-- METHOD: Execute -->

**Purpose**: Executes the finalization activity to save publishing operation metadata to the SQLite database. This includes creating tables if they don't exist, and then inserting the collected publishing metadata and resource item counts.

**Parameters**:
None

**Returns**: `Task` - An asynchronous task representing the execution of the finalization activity.

**Throws**:
- `SqliteException`: If any SQLite database operation fails.
- Other exceptions originating from `SqliteConnection` or `SqliteCommand` execution.

**Example**:
```csharp
// Assuming 'metadataCollector' and 'connectionFactory' are properly initialized
var finalizer = new SavePublishingOperationMetadataFinalizationActivity(metadataCollector, connectionFactory);
await finalizer.Execute();
```

**Notes**:
- This method is designed to be called as part of a larger publishing process's finalization phase.
- It ensures that the `PublishingMetadata` and `ResourceItemCount` tables exist before attempting to insert data.
- Nullable values in the metadata are handled by inserting `DBNull.Value` into the database.

<!-- END_METHOD: Execute -->

## USAGE EXAMPLES

### Basic Instantiation and Execution

This example demonstrates how to instantiate and run the `SavePublishingOperationMetadataFinalizationActivity`.

```csharp
// Assume these are provided by the dependency injection container or manually
IPublishingOperationMetadataCollector metadataCollector = /* ... */;
Func<SqliteConnection> connectionFactory = () => new SqliteConnection("Data Source=publisher.db");

// Create an instance of the finalization activity
var finalizationActivity = new SavePublishingOperationMetadataFinalizationActivity(metadataCollector, connectionFactory);

// Execute the finalization process
await finalizationActivity.Execute();

Console.WriteLine("Publishing operation metadata saved successfully.");
```

## RELATIONSHIPS

### Depends On

*   `IFinalizationActivity`: This class implements the interface, signifying its role as a step in a finalization pipeline.
*   `IPublishingOperationMetadataCollector`: Used to retrieve the metadata that needs to be saved.
*   `Func<SqliteConnection>`: A factory delegate used to obtain new SQLite database connections.
*   `SqliteConnection`: The underlying database connection object used for all database operations.
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Used implicitly within the metadata.
*   `[ChangeWindow](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeWindow.md)`: Used implicitly within the metadata.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this class as part of its finalization steps.

### See Also

*   `IFinalizationActivity`: For understanding the contract of a finalization step.
*   `IPublishingOperationMetadataCollector`: For understanding how metadata is gathered.
*   `EdFi.Tools.ApiPublisher.Connections.Sqlite`: The namespace containing other SQLite-related functionalities.