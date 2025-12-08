# PostgreSqlConfigurationProvider

## CLASS OVERVIEW

**Purpose**: Provides configuration settings by retrieving them from a PostgreSQL database.
**Architectural Role**: Configuration Provider
**Design Patterns**: None explicitly recognizable. It implements the `IConfigurationProvider` interface, which is part of the .NET configuration system.
**Key Responsibilities**:
- Load configuration settings from a PostgreSQL database.
- Utilize a `PostgreSqlConfigurationSource` to obtain connection details and encryption information.
- Map retrieved database settings to the `Data` property for consumption by the .NET configuration system.

## TECHNICAL DETAILS

### Dependencies

- **Microsoft.Extensions.Configuration**: This class inherits from `Microsoft.Extensions.Configuration.ConfigurationProvider`, a core component of the .NET configuration system.
- **PostgreSqlConfigurationSource**: This class depends on `PostgreSqlConfigurationSource` to receive the necessary connection string, encryption password, and configuration key prefix.
- **PostgreSqlConfigurationValuesProvider**: This class relies on `PostgreSqlConfigurationValuesProvider` to perform the actual retrieval of configuration values from the PostgreSQL database.

### Configuration

This provider is configured via a `PostgreSqlConfigurationSource` object, which must be provided during instantiation. The source specifies:
- `ConnectionString`: The database connection string.
- `EncryptionPassword`: The password used for decrypting sensitive configuration values.
- `ConfigurationKeyPrefix`: An optional prefix to filter configuration keys retrieved from the database.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `Load()` | Loads configuration settings from the PostgreSQL database. |

### Property Summary

| Property Name | Type | Description |
|---|---|---|
| `Data` | `IDictionary<string, string>` | The dictionary containing the loaded configuration key-value pairs. |

## METHOD DOCUMENTATION

### `Load()`
<!-- METHOD: Load -->

**Purpose**: Loads configuration settings from the PostgreSQL database based on the provided `PostgreSqlConfigurationSource`.

**Parameters**:
None

**Returns**: `void` - This method does not return a value directly; it populates the `Data` property with the loaded configuration.

**Throws**:
- No specific exceptions are documented as being thrown by this method. However, underlying calls to `PostgreSqlConfigurationValuesProvider` or database operations could throw exceptions (e.g., `SqlException`, `InvalidOperationException`) if the database is inaccessible or malformed.

**Example**:
```csharp
// Assuming 'source' is an instance of PostgreSqlConfigurationSource
var provider = new PostgreSqlConfigurationProvider(source);
provider.Load(); // Configuration settings are now available in provider.Data
```

**Notes**:
- This method is the core of the configuration loading process for this provider.
- It instantiates `PostgreSqlConfigurationValuesProvider` to perform the actual data retrieval.
- The retrieved settings are assigned to the `Data` property, making them accessible through the `IConfiguration` interface.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

### Basic Integration with `IConfigurationBuilder`

This example demonstrates how to add the `PostgreSqlConfigurationProvider` to an `IConfigurationBuilder`.

```csharp
using Microsoft.Extensions.Configuration;
using EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql;

// ...

var configurationBuilder = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("appsettings.json"); // Add other configuration sources as needed

// Configure the PostgreSQL source
var postgreSqlSource = new PostgreSqlConfigurationSource
{
    ConnectionString = "Host=localhost;Database=EdFiApiPublisherConfig;Username=user;Password=password",
    EncryptionPassword = "YourSecretEncryptionPassword", // If encryption is used
    ConfigurationKeyPrefix = "ApiPublisher:" // Optional prefix
};

// Add the custom provider to the configuration builder
configurationBuilder.Add(postgreSqlSource);

// Build the configuration
IConfiguration configuration = configurationBuilder.Build();

// Now you can access configuration values
string apiEndpoint = configuration["MyApi:Endpoint"];
string username = configuration["MyApi:Username"];
```

## RELATIONSHIPS

### Depends On

- **`Microsoft.Extensions.Configuration.ConfigurationProvider`**: Base class providing the fundamental structure for configuration providers in .NET.
- **`EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql.PostgreSqlConfigurationSource`**: Provides the connection details and parameters required to connect to the PostgreSQL database and retrieve configuration.
- **`EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql.PostgreSqlConfigurationValuesProvider`**: A helper class responsible for the actual logic of querying the PostgreSQL database and fetching configuration values.

### Used By

- **`EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql.PostgreSqlConfigurationSource`**: The `PostgreSqlConfigurationSource` is used to create and configure an instance of `PostgreSqlConfigurationProvider`.

### See Also

- [`PostgreSqlConfigurationSource`](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\PostgreSqlConfigurationSource.md): The source object that configures this provider.
- [`PostgreSqlConfigurationValuesProvider`](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\PostgreSqlConfigurationValuesProvider.md): The underlying provider that fetches values from the database.
- [`Microsoft.Extensions.Configuration.IConfigurationBuilder`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationbuilder): The interface used to build configuration objects in .NET.