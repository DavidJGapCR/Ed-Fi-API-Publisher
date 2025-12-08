# SqliteSourceCurrentChangeVersionProvider

**Purpose**: Provides the current change version from a SQLite database.
**Architectural Role**: Data Access / Provider
**Design Patterns**: Dependency Injection (via `Func<SqliteConnection>`)
**Key Responsibilities**:
*   Retrieves the latest change version from the `PublishingMetadata` table in a SQLite database.
*   Abstracts the data access logic for obtaining the change version.

## TECHNICAL DETAILS

### Dependencies

*   `Microsoft.Data.Sqlite`: Used for interacting with the SQLite database.
*   `EdFi.Tools.ApiPublisher.Core.Versioning.ISourceCurrentChangeVersionProvider`: The interface this class implements, defining the contract for retrieving the current change version.

### Configuration

The class is configured via a `Func<SqliteConnection>` delegate, which is responsible for creating and providing `SqliteConnection` instances. This allows for flexible connection management, such as connection pooling or different connection string configurations.

### Error Handling

The `GetCurrentChangeVersionAsync` method handles cases where the `CurrentChangeVersion` might be null in the database by returning `null`. It does not explicitly handle database connection errors or SQL execution errors, which are expected to be handled by the caller or through broader exception handling mechanisms within the application.

### Performance Considerations

The method performs a single SQL query to retrieve the `CurrentChangeVersion`. For optimal performance, ensure that the `PublishingMetadata` table is appropriately indexed, particularly on the `CurrentChangeVersion` column if it's not the primary key.

### Thread Safety

The `SqliteSourceCurrentChangeVersionProvider` is thread-safe as long as the `SqliteConnection` instances provided by the `_createConnection` delegate are also thread-safe or managed appropriately (e.g., by using a connection pool). Each call to `GetCurrentChangeVersionAsync` creates a new `SqliteConnection` and disposes of it, preventing shared state issues within the method itself.

## API REFERENCE

### `GetCurrentChangeVersionAsync`

```csharp
public async Task<long?> GetCurrentChangeVersionAsync()
```

**Purpose**: Asynchronously retrieves the current change version from the SQLite database.

**Parameters**:
None

**Returns**: `Task<long?>` - A task that represents the asynchronous operation. The task result contains the current change version as a `long`, or `null` if no version is found.

**Throws**:
*   `SqliteException`: If an error occurs during the database operation.
*   `InvalidCastException`: If the retrieved `CurrentChangeVersion` cannot be converted to a `long`.

**Example**:
```csharp
// Assuming 'connectionFactory' is a Func<SqliteConnection>
var versionProvider = new SqliteSourceCurrentChangeVersionProvider(connectionFactory);
long? currentVersion = await versionProvider.GetCurrentChangeVersionAsync();

if (currentVersion.HasValue)
{
    Console.WriteLine($"Current change version: {currentVersion.Value}");
}
else
{
    Console.WriteLine("No change version found.");
}
```

**Notes**:
*   This method queries the `PublishingMetadata` table for the `CurrentChangeVersion`.
*   It uses `TOP 1` which is specific to SQL Server. For SQLite, `LIMIT 1` is the standard. This implementation might need adjustment for true SQLite compatibility if `TOP 1` is not supported or has different behavior.
*   The `SqliteConnection` is opened and closed within the method.

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to create an instance of `SqliteSourceCurrentChangeVersionProvider` and retrieve the current change version.

```csharp
// Assume a factory function that creates a SqliteConnection
Func<SqliteConnection> connectionFactory = () =>
{
    var connection = new SqliteConnection("Data Source=my_publisher.db");
    return connection;
};

var versionProvider = new SqliteSourceCurrentChangeVersionProvider(connectionFactory);

try
{
    long? currentVersion = await versionProvider.GetCurrentChangeVersionAsync();

    if (currentVersion.HasValue)
    {
        Console.WriteLine($"Successfully retrieved current change version: {currentVersion.Value}");
    }
    else
    {
        Console.WriteLine("No current change version found in the database.");
    }
}
catch (Exception ex)
{
    Console.WriteLine($"An error occurred while retrieving the change version: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On

*   `[ISourceCurrentChangeVersionProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceCurrentChangeVersionProvider.md)`: Implements this interface, adhering to its contract for providing the current change version.
*   `[Func<SqliteConnection>]`: Used for dependency injection to abstract the creation of `SqliteConnection` objects, allowing for flexible connection management.
*   `[Microsoft.Data.Sqlite.SqliteConnection]`: The underlying database connection object used to interact with the SQLite database.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this provider to determine the starting point for streaming resources.

### See Also

*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Related to connection configurations within the API Publisher.
*   `[Versioning](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceCurrentChangeVersionProvider.md)`: The domain of functionality related to managing and retrieving change versions.