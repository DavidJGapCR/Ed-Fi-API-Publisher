# SqlServerConfigurationProvider Class

**Purpose**: Provides configuration values by querying a SQL Server database using a stored procedure.
**Architectural Role**: Configuration Provider
**Design Patterns**: None explicitly recognized.
**Key Responsibilities**:
*   Loads configuration settings from a SQL Server database.
*   Executes a stored procedure (`dbo.GetConfigurationValues`) to retrieve configuration data.
*   Applies a configurable prefix to filter and format configuration keys.

## TECHNICAL DETAILS

### Dependencies

*   **Microsoft.Data.SqlClient**: Used for establishing a connection to SQL Server and executing commands.
*   **Microsoft.Extensions.Configuration**: Base class for configuration providers.
*   **System.Data**: Provides fundamental ADO.NET types for data access.

### Configuration

This provider relies on `SqlServerConfigurationSource` to obtain the SQL Server connection string and an optional configuration key prefix.

### Error Handling

The `Load` method does not explicitly implement custom error handling. Exceptions thrown by `SqlConnection`, `SqlCommand`, or `SqlDataReader` will propagate up the call stack.

### Performance Considerations

The performance of this provider is directly tied to the execution time of the `dbo.GetConfigurationValues` stored procedure in SQL Server. Inefficient stored procedure logic or large result sets can impact application startup performance.

### Thread Safety

The `Load` method is not inherently thread-safe as it modifies the `Data` property, which is inherited from `ConfigurationProvider`. However, in typical ASP.NET Core application startup scenarios, configuration loading occurs before the application is fully initialized and accessed by multiple threads.

## API REFERENCE

### `Load()`
<!-- METHOD: Load -->

**Purpose**: Loads configuration data from the SQL Server database.

**Parameters**:
None

**Returns**: `void` - This method does not return a value; it populates the `Data` property of the `ConfigurationProvider`.

**Throws**:
- `SqlException`: If an error occurs during SQL Server connection or command execution.
- `InvalidOperationException`: If the SQL Server stored procedure returns unexpected data types or column names.

**Example**:
```csharp
// This method is typically called internally by the configuration system.
// Direct instantiation and calling Load() is not a common usage pattern.
var source = new SqlServerConfigurationSource { ConnectionString = "Server=.;Database=MyDb;Trusted_Connection=True;", ConfigurationKey = "MyApp:" };
var provider = new SqlServerConfigurationProvider(source);
provider.Load();
// The configuration data is now available in provider.Data
```

**Notes**:
- This method is the core of the configuration loading process.
- It opens a connection, executes the stored procedure, and populates the `Data` dictionary.
- The `ConfigurationKey` from the source is used to filter and trim keys from the database.

<!-- END_METHOD: Load -->

### `SqlServerConfigurationProvider(SqlServerConfigurationSource)`
<!-- METHOD: SqlServerConfigurationProvider -->

**Purpose**: Initializes a new instance of the `SqlServerConfigurationProvider` class.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `sqlServerConfigurationSource` | `SqlServerConfigurationSource` | The source object containing connection details and configuration key prefix. |

**Returns**: `void`

**Throws**:
- `ArgumentNullException`: If `sqlServerConfigurationSource` is null.

**Example**:
```csharp
var source = new SqlServerConfigurationSource { ConnectionString = "Server=.;Database=MyDb;Trusted_Connection=True;" };
var provider = new SqlServerConfigurationProvider(source);
```

**Notes**:
- This is the constructor for the class.

<!-- END_METHOD: SqlServerConfigurationProvider -->

## USAGE EXAMPLES

### Basic Configuration Loading

To use this provider, you would typically register it within your application's configuration setup:

```csharp
using Microsoft.Extensions.Configuration;
using EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer;

// ...

var configurationBuilder = new ConfigurationBuilder();

// Add other configuration sources if needed (e.g., appsettings.json)
// configurationBuilder.AddJsonFile("appsettings.json");

// Add the SQL Server configuration provider
configurationBuilder.Add(new SqlServerConfigurationSource
{
    ConnectionString = "Server=YourServerName;Database=YourDatabaseName;Integrated Security=True;",
    ConfigurationKey = "ApiPublisher:" // Optional: Prefix to filter configuration keys
});

IConfiguration configuration = configurationBuilder.Build();

// Now you can access configuration values
string apiUrl = configuration["ApiPublisher:ApiUrl"];
string apiKey = configuration["ApiPublisher:ApiKey"];
```

## RELATIONSHIPS

### Depends On

*   `[SqlServerConfigurationSource](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfigurationSource.md)`: Provides the necessary connection string and configuration key prefix to the provider.
*   `Microsoft.Data.SqlClient.SqlConnection`: Used to establish and manage the connection to the SQL Server database.
*   `Microsoft.Data.SqlClient.SqlCommand`: Used to create and execute the SQL command (stored procedure).
*   `Microsoft.Extensions.Configuration.ConfigurationProvider`: The base class that this provider inherits from.

### Used By

*   The .NET Core configuration system, when `SqlServerConfigurationSource` is added to a `ConfigurationBuilder`.

### See Also

*   `[SqlServerConfigurationSource](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfigurationSource.md)`: The source object that configures this provider.