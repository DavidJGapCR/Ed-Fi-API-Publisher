# SqlServerConfigurationNamedApiConnectionDetailsReader

**Purpose**: Reads API connection details from a SQL Server-based configuration store for a named API connection.
**Architectural Role**: Configuration Reader / Service
**Design Patterns**: Strategy (implements `INamedApiConnectionDetailsReader`)
**Key Responsibilities**:
*   Retrieves SQL Server connection string from the main configuration.
*   Loads specific API connection details from a SQL Server configuration store using a provided key.
*   Parses and returns the loaded API connection details.

## TECHNICAL DETAILS

### Dependencies

This class relies on the following external components:

*   **`EdFi.Tools.ApiPublisher.Connections.Api.Configuration.INamedApiConnectionDetailsReader`**: This interface defines the contract for reading named API connection details, which this class implements.
*   **`EdFi.Tools.ApiPublisher.Core.Configuration.ApiConnectionDetails`**: This class represents the structure of API connection details that are read and returned.
*   **`Microsoft.Extensions.Configuration.IConfigurationSection`**: Represents a section of configuration data, used to access the SQL Server configuration settings.
*   **`Microsoft.Extensions.Configuration.ConfigurationBuilder`**: Used to build a configuration object, specifically to add configuration from the SQL Server store.
*   **`EdFi.Tools.ApiPublisher.Core.Configuration.ConfigurationStoreHelper`**: Provides utility methods for constructing keys used to access configuration data.
*   **`EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer.SqlServerConfigurationStore`**: Represents the structure of the configuration stored in SQL Server, from which the connection string is derived.

### Configuration

The class reads configuration from `IConfigurationSection` which is expected to contain a `SqlServer` property. This `SqlServer` property should have a `ConnectionString` property that points to the SQL Server instance where the API connection details are stored. The specific API connection details are then retrieved using a key derived from the `apiConnectionName`.

## API REFERENCE

### `GetNamedApiConnectionDetails` Method Summary

| Method Name | Description |
|---|---|
| `GetNamedApiConnectionDetails` | Retrieves API connection details for a specific named connection from a SQL Server configuration store. |

## METHOD DOCUMENTATION

### `GetNamedApiConnectionDetails`
<!-- METHOD: GetNamedApiConnectionDetails -->

**Purpose**: Retrieves API connection details for a specific named connection from a SQL Server configuration store.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `apiConnectionName` | `string` | The name of the API connection to retrieve details for. |
| `configurationStoreSection` | `IConfigurationSection` | The configuration section containing the SQL Server connection details. |

**Returns**: `ApiConnectionDetails` - An object containing the details for the specified API connection.

**Throws**:
- `Microsoft.Extensions.Configuration.Binder.ConfigurationException`: If the configuration structure is invalid or required values are missing.
- `System.Data.SqlClient.SqlException` (or similar data provider exceptions): If there are issues connecting to or querying the SQL Server configuration store.

**Example**:

```csharp
// Assuming 'configuration' is an IConfiguration object and 'apiConnectionName' is a string
var configurationStoreSection = configuration.GetSection("ConfigurationStore"); // Example section
var apiConnectionDetailsReader = new SqlServerConfigurationNamedApiConnectionDetailsReader();
var apiConnectionDetails = apiConnectionDetailsReader.GetNamedApiConnectionDetails("MyApiConnection", configurationStoreSection);

Console.WriteLine($"API Name: {apiConnectionDetails.Name}");
Console.WriteLine($"API URL: {apiConnectionDetails.Url}");
```

**Notes**:
- This method constructs a temporary `IConfiguration` object specifically for reading the named API connection details from SQL Server.
- The `ConfigurationStoreHelper.Key(apiConnectionName)` method is used to generate the specific key under which the API connection details are stored in SQL Server.
- The `connectionDetails.Name` is explicitly assigned after retrieval to ensure the name is correctly set on the returned object.

<!-- END_METHOD: GetNamedApiConnectionDetails -->

## USAGE EXAMPLES

### Basic Retrieval of Named API Connection Details

This example demonstrates how to use `SqlServerConfigurationNamedApiConnectionDetailsReader` to fetch connection details for a specific API.

```csharp
// Assume 'configuration' is an instance of IConfiguration loaded from your appsettings.json or other sources.
// Example:
// {
//   "ConfigurationStore": {
//     "SqlServer": {
//       "ConnectionString": "Server=your_server;Database=your_db;User ID=your_user;Password=your_password;"
//     }
//   }
// }

var configuration = new Microsoft.Extensions.Configuration.ConfigurationBuilder()
    .AddJsonFile("appsettings.json")
    .Build();

var configurationStoreSection = configuration.GetSection("ConfigurationStore");
var apiConnectionName = "EdFiApiProduction"; // The name of the API connection to retrieve

var reader = new SqlServerConfigurationNamedApiConnectionDetailsReader();

try
{
    var apiConnectionDetails = reader.GetNamedApiConnectionDetails(apiConnectionName, configurationStoreSection);

    Console.WriteLine($"Successfully retrieved details for API: {apiConnectionDetails.Name}");
    Console.WriteLine($"URL: {apiConnectionDetails.Url}");
    Console.WriteLine($"Key: {apiConnectionDetails.Key}");
    Console.WriteLine($"Secret: {apiConnectionDetails.Secret}");
    // ... other properties
}
catch (Exception ex)
{
    Console.WriteLine($"Error retrieving API connection details: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On

*   `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`: Implements this interface.
*   `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: The type of object returned by the `GetNamedApiConnectionDetails` method.
*   `[SqlServerConfigurationStore](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfiguration.md)`: Used to deserialize the SQL Server configuration settings.
*   `[ConfigurationStoreHelper](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConfigurationStoreHelper.md)`: Used to generate the key for retrieving specific connection details from the SQL Server store.
*   `[Microsoft.Extensions.Configuration.IConfigurationSection](xref:Microsoft.Extensions.Configuration.IConfigurationSection)`: Represents a section of the application's configuration.
*   `[Microsoft.Extensions.Configuration.ConfigurationBuilder](xref:Microsoft.Extensions.Configuration.ConfigurationBuilder)`: Used to build the configuration object that reads from the SQL Server store.
*   `[Microsoft.Extensions.Configuration.IConfiguration](xref:Microsoft.Extensions.Configuration.IConfiguration)`: The interface for configuration objects.

### Used By

*   This class is likely used by higher-level configuration management or service orchestration components that need to dynamically load API connection details based on a name.

### See Also

*   `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`: The interface defining the contract for reading named API connections.
*   `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: The data structure representing API connection information.
*   `[SqlServerConfiguration](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfiguration.md)`: The model for SQL Server specific configuration.