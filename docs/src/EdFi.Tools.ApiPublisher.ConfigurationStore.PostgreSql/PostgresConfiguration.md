# PostgresConfiguration

## CLASS OVERVIEW

**Purpose**: Represents the configuration settings for connecting to and interacting with a PostgreSQL database for storing API publisher configurations.
**Architectural Role**: Configuration Model
**Design Patterns**: None explicitly recognized.
**Key Responsibilities**:
*   Holds connection string details for a PostgreSQL database.
*   Stores an optional encryption password for sensitive data.

# PostgresConfigurationStore

## CLASS OVERVIEW

**Purpose**: A container class to hold the `PostgresConfiguration` object, typically used for deserializing configuration files.
**Architectural Role**: Configuration Model
**Design Patterns**: None explicitly recognized.
**Key Responsibilities**:
*   Provides a top-level property to access PostgreSQL-specific configuration.

## TECHNICAL DETAILS

### Configuration

The `PostgresConfigurationStore` and `PostgresConfiguration` classes are designed to be populated from configuration sources, such as JSON or XML files. The structure allows for a clear separation of database-specific settings.

## API REFERENCE

### Property Summary

| Name | Type | Description |
|---|---|---|
| `PostgreSql` | `PostgresConfiguration` | The configuration settings for the PostgreSQL database. |

## CLASS OVERVIEW

**Purpose**: A container class to hold the `PostgresConfiguration` object, typically used for deserializing configuration files.
**Architectural Role**: Configuration Model
**Design Patterns**: None explicitly recognized.
**Key Responsibilities**:
*   Provides a top-level property to access PostgreSQL-specific configuration.

## API REFERENCE

### Property Summary

| Name | Type | Description |
|---|---|---|
| `PostgreSql` | `PostgresConfiguration` | The configuration settings for the PostgreSQL database. |

## CLASS OVERVIEW

**Purpose**: Represents the configuration settings for connecting to and interacting with a PostgreSQL database for storing API publisher configurations.
**Architectural Role**: Configuration Model
**Design Patterns**: None explicitly recognized.
**Key Responsibilities**:
*   Holds connection string details for a PostgreSQL database.
*   Stores an optional encryption password for sensitive data.

## API REFERENCE

### Property Summary

| Name | Type | Description |
|---|---|---|
| `ConnectionString` | `string` | The connection string used to establish a connection to the PostgreSQL database. |
| `EncryptionPassword` | `string` | An optional password used for encrypting sensitive data stored in the configuration. |

## USAGE EXAMPLES

### Basic Configuration Loading

This example demonstrates how `PostgresConfigurationStore` and `PostgresConfiguration` might be used when loading settings from a configuration file (e.g., `appsettings.json`).

```csharp
// Assuming configuration is loaded from a source like appsettings.json
// Example JSON:
// {
//   "PostgreSql": {
//     "ConnectionString": "Host=localhost;Database=EdFiApiPublisherConfig;Username=user;Password=password",
//     "EncryptionPassword": "MySecretEncryptionKey"
//   }
// }

// In a .NET Core application, you might use IConfiguration:
// var configuration = new ConfigurationBuilder()
//     .AddJsonFile("appsettings.json")
//     .Build();
//
// var postgresConfigStore = configuration.GetSection("PostgreSql").Get<PostgresConfigurationStore>();
//
// if (postgresConfigStore?.PostgreSql != null)
// {
//     string connectionString = postgresConfigStore.PostgreSql.ConnectionString;
//     string encryptionPassword = postgresConfigStore.PostgreSql.EncryptionPassword;
//
//     Console.WriteLine($"Connection String: {connectionString}");
//     Console.WriteLine($"Encryption Password: {encryptionPassword ?? "Not Set"}");
// }

// Manual instantiation for demonstration:
var configStore = new PostgresConfigurationStore
{
    PostgreSql = new PostgresConfiguration
    {
        ConnectionString = "Host=my_db_host;Database=my_db;Username=my_user;Password=my_password",
        EncryptionPassword = "SuperSecretPassword123!"
    }
};

Console.WriteLine($"Connection String: {configStore.PostgreSql.ConnectionString}");
Console.WriteLine($"Encryption Password: {configStore.PostgreSql.EncryptionPassword}");
```

## RELATIONSHIPS

### Depends On

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: This dependency is noted in the provided context but is not directly utilized by the `PostgresConfiguration` or `PostgresConfigurationStore` classes themselves. It likely indicates a broader project dependency.

### Used By

*   Classes that require PostgreSQL database connection details for configuration storage operations. (Specific classes not provided in the snippet).

### See Also

*   Other configuration store implementations (e.g., `SqlServerConfigurationStore`, `FileConfigurationStore`) if they exist within the project.