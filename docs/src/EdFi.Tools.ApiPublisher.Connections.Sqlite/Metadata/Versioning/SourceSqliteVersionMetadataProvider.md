# SqliteSourceEdFiApiVersionMetadataProvider

**Purpose**: Provides Ed-Fi API version metadata from a SQLite database.
**Architectural Role**: Data Access / Service
**Design Patterns**: Dependency Injection (via `Func<SqliteConnection>`)
**Key Responsibilities**:
*   Retrieves version metadata stored in a SQLite database.
*   Parses the retrieved metadata into a `JObject`.
*   Abstracts the underlying SQLite connection management.

## TECHNICAL DETAILS

### Dependencies
*   `Microsoft.Data.Sqlite`: Used for interacting with the SQLite database.
*   `Newtonsoft.Json`: Used for parsing JSON metadata.
*   `EdFi.Tools.ApiPublisher.Core.Versioning.ISourceEdFiApiVersionMetadataProvider`: The interface this class implements.

### Configuration
The provider is configured via a `Func<SqliteConnection>` delegate, which is responsible for creating and providing a `SqliteConnection` instance. This allows for flexible configuration of the database connection string and other connection-related settings.

### Error Handling
The `GetVersionMetadata` method does not explicitly implement custom error handling beyond what `Sqlite` and `Newtonsoft.Json` provide. Potential exceptions include:
*   `SqlException`: If there are issues connecting to the database or executing the SQL query.
*   `JsonReaderException`: If the `SourceVersionMetadata` stored in the database is not valid JSON.

### Performance Considerations
The method performs a single database query and JSON parsing. For very large metadata payloads, the JSON parsing could become a performance bottleneck. The database query itself is expected to be fast if the `PublishingMetadata` table is appropriately indexed.

### Thread Safety
The class itself is thread-safe as it does not maintain any mutable state that is shared across method calls. However, the thread safety of the `SqliteConnection` instances created by the provided `Func` is the responsibility of the caller.

## API REFERENCE

### Method Summary

| Method Name        | Description                                    |
|--------------------|------------------------------------------------|
| `GetVersionMetadata` | Retrieves and parses Ed-Fi API version metadata from the SQLite database. |

## METHOD DOCUMENTATION

### `GetVersionMetadata`
<!-- METHOD: GetVersionMetadata -->

**Purpose**: Retrieves the Ed-Fi API version metadata from the `PublishingMetadata` table in the configured SQLite database and parses it into a `JObject`.

**Parameters**:
None

**Returns**: `Task<JObject>` - A `JObject` representing the version metadata, or `null` if no metadata is found in the database.

**Throws**:
- `SqlException`: If an error occurs while connecting to the SQLite database or executing the query.
- `JsonReaderException`: If the `SourceVersionMetadata` stored in the database is not valid JSON.

**Example**:
```csharp
// Assuming 'connectionFactory' is a Func<SqliteConnection> that provides a valid connection
var metadataProvider = new SqliteSourceEdFiApiVersionMetadataProvider(connectionFactory);
JObject versionMetadata = await metadataProvider.GetVersionMetadata();

if (versionMetadata != null)
{
    Console.WriteLine($"Version Metadata: {versionMetadata.ToString()}");
}
else
{
    Console.WriteLine("No version metadata found.");
}
```

**Notes**:
- The method expects a table named `PublishingMetadata` with a column named `SourceVersionMetadata` of type `TEXT` to exist in the SQLite database.
- The `SourceVersionMetadata` column should contain a JSON string representing the version metadata.
- The connection is opened asynchronously and disposed of after the operation.

<!-- END_METHOD: GetVersionMetadata -->

## USAGE EXAMPLES

### Basic Instantiation and Retrieval

This example demonstrates how to create an instance of `SqliteSourceEdFiApiVersionMetadataProvider` and retrieve version metadata.

```csharp
using EdFi.Tools.ApiPublisher.Connections.Sqlite.Metadata.Versioning;
using Microsoft.Data.Sqlite;
using Newtonsoft.Json.Linq;

// Define a factory function to create SqliteConnection instances
Func<SqliteConnection> connectionFactory = () =>
{
    var connection = new SqliteConnection("Data Source=./publisher.db");
    // Ensure the table and column exist for demonstration purposes
    using (var cmd = connection.CreateCommand())
    {
        connection.Open();
        cmd.CommandText = @"
            CREATE TABLE IF NOT EXISTS PublishingMetadata (
                SourceVersionMetadata TEXT
            );
            INSERT OR IGNORE INTO PublishingMetadata (SourceVersionMetadata) VALUES ('{""version"": ""1.0"", ""api"": ""EdFi""}');
        ";
        cmd.ExecuteNonQuery();
    }
    return connection;
};

var metadataProvider = new SqliteSourceEdFiApiVersionMetadataProvider(connectionFactory);

try
{
    JObject versionMetadata = await metadataProvider.GetVersionMetadata();

    if (versionMetadata != null)
    {
        Console.WriteLine("Successfully retrieved version metadata:");
        Console.WriteLine(versionMetadata.ToString(Newtonsoft.Json.Formatting.Indented));
    }
    else
    {
        Console.WriteLine("No version metadata was found in the database.");
    }
}
catch (Exception ex)
{
    Console.WriteLine($"An error occurred: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On
*   `ISourceEdFiApiVersionMetadataProvider`: Interface implemented by this class.
*   `Microsoft.Data.Sqlite.SqliteConnection`: Used to establish a connection to the SQLite database.
*   `Newtonsoft.Json.Linq.JObject`: Used to represent the parsed version metadata.

### Used By
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this provider to obtain version information for API publishing.

### See Also
*   `[ISourceEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceEdFiApiVersionMetadataProvider.md)`: The interface defining the contract for version metadata providers.
*   `[EdFi.Tools.ApiPublisher.Connections.Sqlite](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\README.md)`: The namespace containing SQLite-specific implementations.