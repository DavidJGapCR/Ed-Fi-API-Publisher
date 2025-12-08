# PostgreSqlConfigurationValuesProvider

## CLASS OVERVIEW

**Purpose**: Provides a mechanism to retrieve configuration values from a PostgreSQL database, supporting encrypted and unencrypted values.
**Architectural Role**: Configuration Provider / Data Access Layer
**Design Patterns**: None explicitly recognized.
**Key Responsibilities**:
* Connects to a PostgreSQL database using a provided connection string.
* Executes SQL queries to fetch configuration keys and their corresponding values.
* Handles decryption of encrypted configuration values using a provided password.
* Filters configuration values based on a specified key prefix.

## TECHNICAL DETAILS

### Dependencies

* **Npgsql**: Used for interacting with the PostgreSQL database. This is a direct dependency for database operations.
* **System.Data**: Provides fundamental data access interfaces and classes.

### Configuration

This class is configured at runtime via its constructor parameters:
* `connectionString`: The PostgreSQL connection string.
* `encryptionPassword`: The password used for decrypting encrypted configuration values.
* `configurationKeyPrefix`: A prefix to filter configuration keys. If empty, all keys are considered.

### Error Handling

The `GetConfigurationValues` method relies on the underlying Npgsql library for database-related errors (e.g., connection failures, invalid SQL, authentication issues). These exceptions are not explicitly caught or handled within this class and will propagate to the caller.

### Performance Considerations

The SQL query uses a `UNION` to combine encrypted and unencrypted values. For very large configuration tables, the performance of this query, especially with the `LIKE` clause on `configuration_key`, could be a consideration. Indexing on `configuration_key` and potentially `configuration_value_encrypted` would be beneficial. The decryption process also adds overhead.

### Thread Safety

The `PostgreSqlConfigurationValuesProvider` class is designed to be stateless. Each call to `GetConfigurationValues` creates its own `NpgsqlConnection` and `NpgsqlCommand`, and these resources are disposed of within the method's scope. Therefore, the class itself is thread-safe. However, callers must ensure that the `connectionString`, `encryptionPassword`, and `configurationKeyPrefix` passed to the method are managed safely if they are shared across threads.

## API REFERENCE

### Method Summary Table

| Method | Description |
|---|---|
| `GetConfigurationValues` | Retrieves configuration values from a PostgreSQL database. |

### Property Summary Table

This class has no public properties.

## METHOD DOCUMENTATION

### `GetConfigurationValues`
<!-- METHOD: GetConfigurationValues -->

**Purpose**: Retrieves configuration values from a PostgreSQL database, decrypting encrypted values if necessary.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `connectionString` | `string` | The connection string for the PostgreSQL database. |
| `encryptionPassword` | `string` | The password used to decrypt encrypted configuration values. |
| `configurationKeyPrefix` | `string` | A prefix to filter configuration keys. If null or empty, all keys matching the pattern will be returned. |

**Returns**: `IDictionary<string, string>` - A dictionary where keys are configuration names (with the prefix removed) and values are their corresponding configuration settings.

**Throws**:
- `NpgsqlException`: If there is an error connecting to the database, executing the query, or during data retrieval.
- `Exception`: Other potential exceptions during data processing or decryption.

**Example**:
```csharp
var connectionString = "Host=localhost;Username=myuser;Password=mypassword;Database=myconfigdb;";
var encryptionPassword = "mysecretencryptionkey";
var keyPrefix = "ApiPublisher.";

var configProvider = new PostgreSqlConfigurationValuesProvider();
var configuration = configProvider.GetConfigurationValues(connectionString, encryptionPassword, keyPrefix);

// Access a configuration value
if (configuration.TryGetValue("ApiUrl", out string apiUrl))
{
    Console.WriteLine($"API URL: {apiUrl}");
}
```

**Notes**:
- The method uses a SQL query that attempts to decrypt `configuration_value_encrypted` using `pgp_sym_decrypt`. If this column is null, it falls back to reading `configuration_value`.
- The `configurationKeyPrefix` is used to filter results using a `LIKE` clause. If the prefix is empty, it defaults to fetching all entries.
- The returned configuration keys have the `configurationKeyPrefix` trimmed from their beginning.
- The `StringComparer.OrdinalIgnoreCase` is used for the dictionary, meaning configuration keys are case-insensitive.

<!-- END_METHOD: GetConfigurationValues -->

## USAGE EXAMPLES

### Basic Retrieval

This example demonstrates how to instantiate the provider and retrieve a set of configuration values.

```csharp
using EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql;
using System;
using System.Collections.Generic;

// ...

var connectionString = "Host=my_db_host;Database=my_config_db;Username=my_user;Password=my_password;";
var encryptionPassword = "supersecretpassword123";
var configurationKeyPrefix = "EdFi.Tools.ApiPublisher.";

var configProvider = new PostgreSqlConfigurationValuesProvider();

try
{
    IDictionary<string, string> configuration = configProvider.GetConfigurationValues(
        connectionString,
        encryptionPassword,
        configurationKeyPrefix);

    Console.WriteLine("Retrieved Configuration Values:");
    foreach (var kvp in configuration)
    {
        Console.WriteLine($"- {kvp.Key}: {kvp.Value}");
    }
}
catch (Exception ex)
{
    Console.Error.WriteLine($"Error retrieving configuration: {ex.Message}");
}
```

### Retrieving All Configuration Values

To retrieve all configuration values without a specific prefix, pass an empty string or null for `configurationKeyPrefix`.

```csharp
using EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql;
using System;
using System.Collections.Generic;

// ...

var connectionString = "Host=my_db_host;Database=my_config_db;Username=my_user;Password=my_password;";
var encryptionPassword = "supersecretpassword123";

var configProvider = new PostgreSqlConfigurationValuesProvider();

IDictionary<string, string> allConfiguration = configProvider.GetConfigurationValues(
    connectionString,
    encryptionPassword,
    string.Empty); // Or null

Console.WriteLine("All Configuration Values:");
foreach (var kvp in allConfiguration)
{
    Console.WriteLine($"- {kvp.Key}: {kvp.Value}");
}
```

## RELATIONSHIPS

### Depends On

* **NpgsqlConnection**: Used to establish a connection to the PostgreSQL database.
* **NpgsqlCommand**: Used to execute SQL commands against the database.
* **NpgsqlParameter**: Used to parameterize SQL queries, preventing SQL injection and handling data types.
* **System.Data.IDbConnection**: Interface implemented by `NpgsqlConnection`.
* **System.Data.IDbCommand**: Interface implemented by `NpgsqlCommand`.
* **System.Data.IDataReader**: Interface used to read the results of a query.
* **System.Collections.Generic.IDictionary<TKey, TValue>**: Interface for the return type, representing a collection of key-value pairs.
* **System.Collections.Generic.Dictionary<TKey, TValue>**: Concrete implementation of `IDictionary<TKey, TValue>` used internally.

### Used By

* This class is likely used by components that require external configuration settings to be loaded from a PostgreSQL store. Specific classes are not detailed in the provided context.

### See Also

* `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`
* `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`