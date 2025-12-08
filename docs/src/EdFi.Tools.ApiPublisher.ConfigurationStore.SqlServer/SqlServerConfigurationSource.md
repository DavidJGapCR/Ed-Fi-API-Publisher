# SqlServerConfigurationSource Class

**Purpose**: Represents a configuration source that reads settings from a SQL Server database.
**Architectural Role**: Configuration Source
**Design Patterns**: None explicitly recognized.
**Key Responsibilities**:
*   Stores the connection string and a configuration key for accessing SQL Server.
*   Provides a mechanism to build an `IConfigurationProvider` for SQL Server.

## TECHNICAL DETAILS

### Dependencies

*   `Microsoft.Extensions.Configuration`: This class implements `IConfigurationSource` from this namespace, indicating its role in the .NET configuration system.

### Configuration

This class is configured via its constructor parameters:
*   `configurationKey`: A string representing the prefix or key under which configuration values are stored in the SQL Server.
*   `connectionString`: A string containing the SQL Server connection details.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `Build(IConfigurationBuilder builder)` | Builds an `IConfigurationProvider` for this configuration source. |

### Property Summary

| Property | Type | Description |
|---|---|---|
| `ConfigurationKey` | `string` | Gets the configuration key used to scope settings within the SQL Server. |
| `ConnectionString` | `string` | Gets the SQL Server connection string. |

## METHOD DOCUMENTATION

### `Build(IConfigurationBuilder builder)`
<!-- METHOD: Build -->

**Purpose**: Creates and returns an `SqlServerConfigurationProvider` instance, which will be responsible for reading configuration values from the SQL Server.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `builder` | `IConfigurationBuilder` | The configuration builder to which the provider will be attached. |

**Returns**: `IConfigurationProvider` - An instance of `SqlServerConfigurationProvider`.

**Throws**:
- None explicitly documented.

**Example**:
```csharp
var configurationBuilder = new ConfigurationBuilder();
var sqlServerSource = new SqlServerConfigurationSource("MyApp/Settings/", "Server=myServer;Database=myDb;Integrated Security=True;");
var provider = sqlServerSource.Build(configurationBuilder);
// The provider would then typically be added to the builder.
```

**Notes**:
- This method is part of the `IConfigurationSource` interface and is called by the .NET configuration system to obtain the actual provider that fetches the data.

<!-- END_METHOD: Build -->

## USAGE EXAMPLES

### Basic SQL Server Configuration Integration

This example demonstrates how to add a SQL Server configuration source to an `IConfigurationBuilder`.

```csharp
using Microsoft.Extensions.Configuration;
using EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer;

// ...

var configurationBuilder = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true);

// Add SQL Server configuration source
var sqlServerConnectionString = "Server=your_server_name;Database=your_database_name;User ID=your_user;Password=your_password;";
var configurationKey = "ApiPublisher/Settings/"; // Example key

configurationBuilder.Add(new SqlServerConfigurationSource(configurationKey, sqlServerConnectionString));

IConfiguration configuration = configurationBuilder.Build();

// Now you can access configuration values that are stored in SQL Server
// For example, if you have a setting named 'ApiUrl' under the 'ApiPublisher/Settings/' key:
// string apiUrl = configuration["ApiUrl"];
```

## RELATIONSHIPS

### Depends On

*   `[IConfigurationSource](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationsource)`: Implements this interface, defining the contract for a configuration source.
*   `[SqlServerConfigurationProvider](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfigurationProvider.md)`: This source creates an instance of this provider to perform the actual data retrieval.

### Used By

*   `[SqlServerConfigurationProvider](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfigurationProvider.md)`: The provider takes an instance of `SqlServerConfigurationSource` to access its configuration details.

### See Also

*   `[SqlServerConfigurationProvider](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfigurationProvider.md)`: The corresponding provider that reads data from SQL Server.