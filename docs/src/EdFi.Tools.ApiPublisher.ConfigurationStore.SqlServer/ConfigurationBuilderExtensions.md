# ConfigurationBuilderExtensions Class

## CLASS OVERVIEW

**Purpose**: Extends `IConfigurationBuilder` to enable adding SQL Server as a configuration source.
**Architectural Role**: Configuration Extension
**Design Patterns**: Extension Method
**Key Responsibilities**:
- Provides a fluent API for integrating SQL Server into the .NET configuration system.
- Abstracts the creation and addition of `SqlServerConfigurationSource`.

## TECHNICAL DETAILS

### Dependencies

This class is an extension method and does not have direct runtime dependencies beyond the .NET configuration framework itself. Its functionality relies on the `SqlServerConfigurationSource` class.

### Configuration

This class facilitates the configuration of the application by allowing SQL Server to be used as a source for application settings. The specific configuration values are retrieved from SQL Server based on the provided `configurationKeyPath` and `connectionString`.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `AddConfigurationStoreForSqlServer` | Adds a SQL Server configuration source to the `IConfigurationBuilder`. |

## METHOD DOCUMENTATION

### `AddConfigurationStoreForSqlServer(this IConfigurationBuilder builder, string configurationKeyPath, string connectionString)`
<!-- METHOD: AddConfigurationStoreForSqlServer -->

**Purpose**: Adds a SQL Server configuration source to the `IConfigurationBuilder`, allowing application settings to be loaded from a SQL Server database.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | `IConfigurationBuilder` | The configuration builder to which the SQL Server source will be added. |
| configurationKeyPath | `string` | The path within the SQL Server configuration table to retrieve settings from. This acts as a prefix for configuration keys. |
| connectionString | `string` | The SQL Server connection string used to connect to the database. |

**Returns**: `IConfigurationBuilder` - The modified `IConfigurationBuilder` instance for fluent chaining.

**Example**:
```csharp
var configuration = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("appsettings.json")
    .AddConfigurationStoreForSqlServer(
        configurationKeyPath: "AppSettings/Production",
        connectionString: "Server=myServerAddress;Database=myDatabase;User Id=myUsername;Password=myPassword;")
    .Build();
```

**Notes**:
- This method is an extension method for `IConfigurationBuilder`.
- The `configurationKeyPath` is used to scope the configuration values retrieved from SQL Server. For example, if `configurationKeyPath` is "AppSettings/Production", only keys under that path in the SQL Server table will be loaded.
- The `connectionString` must be valid and provide sufficient permissions to read from the configuration table in the SQL Server database.

<!-- END_METHOD: AddConfigurationStoreForSqlServer -->

## USAGE EXAMPLES

### Basic Integration with `ConfigurationBuilder`

This example demonstrates how to integrate SQL Server as a configuration source during application startup.

```csharp
using Microsoft.Extensions.Configuration;
using System.IO;

// Assume this is part of your application's startup logic (e.g., Program.cs or Startup.cs)

var configuration = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory()) // Set the base path for relative file paths
    .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true) // Load settings from appsettings.json
    .AddEnvironmentVariables() // Load settings from environment variables
    .AddConfigurationStoreForSqlServer( // Add SQL Server as a configuration source
        configurationKeyPath: "MyApp/Settings", // Specify the key path in SQL Server
        connectionString: "Server=your_sql_server;Database=YourConfigDb;User ID=your_user;Password=your_password;") // Provide the connection string
    .Build();

// Now you can access configuration values from any of the sources
string? apiUrl = configuration["ApiUrl"];
string? logLevel = configuration["Logging:LogLevel:Default"];

Console.WriteLine($"API URL: {apiUrl}");
Console.WriteLine($"Log Level: {logLevel}");
```

## RELATIONSHIPS

**Depends On**:
- `[SqlServerConfigurationSource](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfigurationSource.md)`: This class creates and adds instances of `SqlServerConfigurationSource` to the configuration builder.

**Used By**:
- This class is an extension method and is used by any code that builds an `IConfiguration` object and wishes to include SQL Server as a configuration provider.

**See Also**:
- `[SqlServerConfigurationSource](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfigurationSource.md)`: The underlying source class that handles the actual retrieval of configuration from SQL Server.