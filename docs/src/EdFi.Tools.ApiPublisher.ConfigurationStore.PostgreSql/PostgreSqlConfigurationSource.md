# PostgreSqlConfigurationSource Class

**Purpose**: Represents a configuration source that reads settings from a PostgreSQL database.
**Architectural Role**: Configuration Source
**Design Patterns**: Factory (implicitly, as it builds a `PostgreSqlConfigurationProvider`)
**Key Responsibilities**:
*   Stores connection details and a prefix for retrieving configuration values from PostgreSQL.
*   Provides a mechanism to build a `PostgreSqlConfigurationProvider`.

## TECHNICAL DETAILS

### Dependencies

*   **Microsoft.Extensions.Configuration**: This class implements the `IConfigurationSource` interface from the .NET Core configuration system, enabling it to integrate with the standard configuration pipeline.

### Configuration

This class is configured via its constructor parameters:
*   `configurationKeyPrefix`: A string that acts as a base path for configuration keys stored in the database.
*   `connectionString`: The PostgreSQL connection string used to access the database.
*   `encryptionPassword`: A password used for decrypting sensitive configuration values stored in the database.

## API REFERENCE

### Method Summary

| Method Name | Description                                                              |
|-------------|--------------------------------------------------------------------------|
| `Build`     | Builds the `PostgreSqlConfigurationProvider` for this source.              |

### Property Summary

| Property Name        | Type   | Description                                                                                                                            |
|----------------------|--------|----------------------------------------------------------------------------------------------------------------------------------------|
| `ConfigurationKeyPrefix` | `string` | Gets the prefix used to scope configuration keys within the PostgreSQL database. It is guaranteed to end with a '/' separator. |
| `ConnectionString`   | `string` | Gets the connection string for the PostgreSQL database.                                                                                |
| `EncryptionPassword` | `string` | Gets the password used for decrypting configuration values.                                                                              |

## METHOD DOCUMENTATION

### `Build(IConfigurationBuilder builder)`
<!-- METHOD: Build -->

**Purpose**: Builds and returns a `PostgreSqlConfigurationProvider` instance that will be responsible for loading configuration values from the PostgreSQL database.

**Parameters**:
| Name    | Type                | Description                                                              |
|---------|---------------------|--------------------------------------------------------------------------|
| `builder` | `IConfigurationBuilder` | The configuration builder to which the provider will be associated. |

**Returns**: `IConfigurationProvider` - An instance of `PostgreSqlConfigurationProvider`.

**Example**:
```csharp
var configurationSource = new PostgreSqlConfigurationSource("MyApp/Settings", "Host=localhost;Database=ConfigDb;Username=user;Password=pass", "MySecretPassword");
var configurationProvider = configurationSource.Build(null); // The builder parameter is often ignored by custom providers
```

**Notes**:
*   This method is part of the `IConfigurationSource` contract and is invoked by the .NET configuration system when building the overall configuration.
*   The `builder` parameter is typically not used by custom configuration providers like this one, as they manage their own state and loading logic.

<!-- END_METHOD: Build -->

## USAGE EXAMPLES

### Basic Instantiation and Integration

This example demonstrates how to create an instance of `PostgreSqlConfigurationSource` and add it to an `IConfigurationBuilder`.

```csharp
using Microsoft.Extensions.Configuration;
using EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql;

// Assume you have your connection string and encryption password
string connectionString = "Host=localhost;Database=ConfigDb;Username=user;Password=pass";
string encryptionPassword = "YourSuperSecretEncryptionPassword";
string keyPrefix = "ApiPublisher/MyInstance";

var configurationBuilder = new ConfigurationBuilder();

// Add the PostgreSqlConfigurationSource
configurationBuilder.Add(new PostgreSqlConfigurationSource(keyPrefix, connectionString, encryptionPassword));

// Build the configuration
IConfiguration configuration = configurationBuilder.Build();

// Now you can access configuration values, which will be loaded from PostgreSQL
// For example, if you have a key "ApiPublisher/MyInstance/SomeSetting" in your DB:
string someSetting = configuration["SomeSetting"];
// Or if you want to be explicit about the prefix:
string anotherSetting = configuration.GetSection("ApiPublisher/MyInstance").Get<MySettingsObject>().AnotherSetting;
```

## RELATIONSHIPS

### Depends On

*   `[PostgreSqlConfigurationProvider](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\PostgreSqlConfigurationProvider.md)`: This class creates and returns an instance of `PostgreSqlConfigurationProvider` to handle the actual data retrieval.
*   `Microsoft.Extensions.Configuration.IConfigurationSource`: The interface this class implements, defining the contract for configuration sources in the .NET ecosystem.

### Used By

*   `[PostgreSqlConfigurationProvider](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\PostgreSqlConfigurationProvider.md)`: The `PostgreSqlConfigurationProvider` holds a reference to its `PostgreSqlConfigurationSource` to access its configuration details.
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: This class might indirectly use configuration loaded via this source.
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This indicates a potential usage or dependency relationship, though the exact nature is not detailed here.

### See Also

*   `[PostgreSqlConfigurationProvider](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\PostgreSqlConfigurationProvider.md)`: The provider that actually reads configuration from the database.