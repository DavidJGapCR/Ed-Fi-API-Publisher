# SqliteSourceTotalCountProvider

**Purpose**: Provides the total count of resources from a SQLite database for a given resource URL.
**Architectural Role**: Service/Repository
**Design Patterns**: Dependency Injection (constructor injection of `Func<SqliteConnection>`)
**Key Responsibilities**:
*   Connects to a SQLite database.
*   Queries a `ResourceItemCount` table to retrieve the total count for a specified resource path.
*   Returns the count and a boolean indicating success.

## TECHNICAL DETAILS

### Dependencies

*   **Microsoft.Data.Sqlite**: Used for interacting with the SQLite database.
*   **EdFi.Tools.ApiPublisher.Core**: Provides core abstractions and types like `ISouceTotalCountProvider`, `Options`, and `ChangeWindow`.

### Error Handling

The `TryGetTotalCountAsync` method returns a tuple where the first element indicates success (`true` if count is non-negative, `false` otherwise). The `errorHandlingBlock` parameter is available for more sophisticated error reporting if needed, though it is not explicitly used in the current implementation for error propagation. A return value of `-1` for the count signifies that the resource path was not found in the `ResourceItemCount` table.

### Performance Considerations

The method executes a single SQL query. Performance is dependent on the SQLite database's indexing of the `ResourceItemCount` table on the `ResourcePath` column.

### Thread Safety

The `SqliteSourceTotalCountProvider` is designed to be thread-safe. Each call to `TryGetTotalCountAsync` creates a new `SqliteConnection` and `SqliteCommand`, ensuring that operations do not interfere with each other. The `Func<SqliteConnection>` delegate is expected to provide new, independent connections.

## API REFERENCE

### `TryGetTotalCountAsync`
<!-- METHOD: TryGetTotalCountAsync -->

**Purpose**: Attempts to retrieve the total count of items for a given resource URL from the SQLite source.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| resourceUrl | `string` | The URL path of the resource to count (e.g., "/students"). |
| options | `Options` | Configuration options for the API publisher. |
| changeWindow | `ChangeWindow` | The time window for changes, not directly used in this count retrieval logic. |
| errorHandlingBlock | `ITargetBlock<ErrorItemMessage>` | A dataflow block for handling and reporting errors. |
| cancellationToken | `CancellationToken` | A token to signal cancellation of the asynchronous operation. |

**Returns**: `Task<(bool, long)>` - A tuple where the first element is a boolean indicating whether a valid count was found (true if count >= 0), and the second element is the total count (or -1 if not found).

**Throws**:
- `SqliteException`: If an error occurs during SQLite database operations.
- `OperationCanceledException`: If the operation is cancelled via the `cancellationToken`.

**Example**:
```csharp
// Assuming 'sqliteConnectionFactory' is a Func<SqliteConnection>
// and 'options', 'changeWindow', 'errorBlock' are properly initialized.
var countProvider = new SqliteSourceTotalCountProvider(sqliteConnectionFactory);
var (success, totalCount) = await countProvider.TryGetTotalCountAsync(
    "/students",
    options,
    changeWindow,
    errorBlock,
    CancellationToken.None);

if (success)
{
    Console.WriteLine($"Total student count: {totalCount}");
}
else
{
    Console.WriteLine("Could not retrieve student count.");
}
```

**Notes**:
- The method queries a table named `ResourceItemCount` for a row where `ResourcePath` matches the provided `resourceUrl`.
- If no matching `ResourcePath` is found, `ExecuteScalar` will return `DBNull.Value`, which is then cast to `-1` for the count.
- The `options` and `changeWindow` parameters are not utilized within this specific implementation for counting, but are part of the `ISourceTotalCountProvider` interface contract.

<!-- END_METHOD: TryGetTotalCountAsync -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to create an instance of `SqliteSourceTotalCountProvider` and use it to get a resource count.

```csharp
using EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Source.Counting;
using EdFi.Tools.ApiPublisher.Core.Configuration;
using EdFi.Tools.ApiPublisher.Core.Processing;
using Microsoft.Data.Sqlite;
using System.Threading.Tasks.Dataflow;

// Assume 'connectionString' is defined and valid for your SQLite database
string connectionString = "Data Source=my_api_publisher.db";

// Factory function to create new SQLite connections
Func<SqliteConnection> sqliteConnectionFactory = () => new SqliteConnection(connectionString);

// Mock or actual instances for other parameters
var options = new Options(); // Populate with necessary configuration
var changeWindow = new ChangeWindow(DateTime.MinValue, DateTime.MaxValue); // Example change window
var errorBlock = new ActionBlock<ErrorItemMessage>(msg => Console.WriteLine($"Error: {msg.Message}")); // Simple error handler

var countProvider = new SqliteSourceTotalCountProvider(sqliteConnectionFactory);

try
{
    var (success, totalCount) = await countProvider.TryGetTotalCountAsync(
        "/students",
        options,
        changeWindow,
        errorBlock,
        CancellationToken.None);

    if (success)
    {
        Console.WriteLine($"Successfully retrieved total count for /students: {totalCount}");
    }
    else
    {
        Console.WriteLine("Resource path '/students' not found in ResourceItemCount table or an error occurred.");
    }
}
catch (Exception ex)
{
    Console.WriteLine($"An exception occurred: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On
*   `[Func<SqliteConnection>]`: Used to create new SQLite database connections on demand.
*   `[SqliteConnection]`: Represents a connection to a SQLite database.
*   `[SqliteCommand]`: Represents a SQL command to be executed against the SQLite database.
*   `[Options]`: Core configuration settings for the API publisher.
*   `[ChangeWindow]`: Defines the time range for change tracking.
*   `[ISourceTotalCountProvider]`: The interface this class implements, defining the contract for source total count providers.
*   `[ITargetBlock<ErrorItemMessage>]`: A dataflow block used for asynchronous error reporting.
*   `[ErrorItemMessage]`: Represents an error message to be processed.

### Used By
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this provider to determine the total number of resources to fetch.

### See Also
*   `[ISourceTotalCountProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Counting\ISourceTotalCountProvider.md)`: The interface defining the contract for total count providers.
*   `[SqliteSourceDataPusher](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Source\SqliteSourceDataPusher.md)`: Another component likely interacting with the SQLite source.