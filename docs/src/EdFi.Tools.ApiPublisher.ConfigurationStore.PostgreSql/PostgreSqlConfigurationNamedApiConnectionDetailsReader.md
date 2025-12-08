# PostgreSqlConfigurationNamedApiConnectionDetailsReader

**Purpose**: Reads named API connection details from a PostgreSQL configuration store.
**Architectural Role**: Configuration Reader / Service
**Design Patterns**: Strategy (implements `INamedApiConnectionDetailsReader`)
**Key Responsibilities**:
*   Retrieves API connection configurations stored in a PostgreSQL database.
*   Decrypts sensitive connection details using a provided encryption key.
*   Provides a standardized interface for accessing named API connection configurations.

## TECHNICAL DETAILS

### Dependencies
This class relies on several external components to function:
*   **`EdFi.Tools.ApiPublisher.Connections.Api.Configuration.INamedApiConnectionDetailsReader`**: This interface defines the contract for reading named API connection details, which this class implements.
*   **`EdFi.Tools.ApiPublisher.Core.Configuration.ApiConnectionDetails`**: This class represents the structure of the API connection details being read.
*   **`Microsoft.Extensions.Configuration`**: Used for building and accessing configuration settings. Specifically, it leverages `IConfigurationSection` and `ConfigurationBuilder`.
*   **`EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql.PostgresConfigurationStore`**: This class is used to deserialize the PostgreSQL configuration section, which contains connection string and encryption details.
*   **`EdFi.Tools.ApiPublisher.Core.Configuration.ConfigurationStoreHelper`**: This helper class is used to construct the appropriate key for retrieving configuration values from the PostgreSQL store.
*   **`EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql.AddConfigurationStoreForPostgreSqlExtensions`**: (Implicitly used via `AddConfigurationStoreForPostgreSql`) This extension method is crucial for integrating the PostgreSQL store into the `ConfigurationBuilder`.

### Configuration
The behavior of this class is dependent on the configuration provided through `IConfigurationSection configurationStoreSection`. Specifically, it expects a nested structure where `configurationStoreSection.Get<PostgresConfigurationStore>().PostgreSql` contains:
*   `ConnectionString`: The connection string for the PostgreSQL database.
*   `EncryptionPassword`: The password used to decrypt sensitive API connection details stored in the database.

### Error Handling
*   **Missing Encryption Password**: The class explicitly checks for a missing or empty `EncryptionPassword` within the PostgreSQL configuration. If not found, it throws a generic `Exception` with a descriptive message, indicating that the necessary key for decrypting API credentials is not provided. This is a critical security and operational requirement.

## API REFERENCE

### Method Summary

| Method Name                      | Description                                                              |
| :------------------------------- | :----------------------------------------------------------------------- |
| `GetNamedApiConnectionDetails` | Retrieves and deserializes API connection details for a given name from PostgreSQL. |

## METHOD DOCUMENTATION

### `ApiConnectionDetails GetNamedApiConnectionDetails(string apiConnectionName, IConfigurationSection configurationStoreSection)`
<!-- METHOD: GetNamedApiConnectionDetails -->

**Purpose**: Retrieves and deserializes API connection details for a given named API connection from a PostgreSQL configuration store.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `apiConnectionName` | `string` | The name of the API connection to retrieve details for. |
| `configurationStoreSection` | `IConfigurationSection` | The configuration section containing the PostgreSQL store settings (connection string and encryption password). |

**Returns**: `ApiConnectionDetails` - An object containing the details of the named API connection.

**Throws**:
- `Exception`: If the PostgreSQL Configuration Store encryption key (`EncryptionPassword`) is not provided.

**Example**:
```csharp
// Assuming 'configuration' is an IConfiguration object and 'apiConnectionName' is "MyApi"
var configurationStoreSection = configuration.GetSection("ConfigurationStore"); // Example section name
var apiConnectionDetails = new PostgreSqlConfigurationNamedApiConnectionDetailsReader()
    .GetNamedApiConnectionDetails(apiConnectionName, configurationStoreSection);

Console.WriteLine($"API Name: {apiConnectionDetails.Name}");
Console.WriteLine($"API URL: {apiConnectionDetails.Url}");
```

**Notes**:
*   This method first deserializes the PostgreSQL configuration details from the provided `configurationStoreSection`.
*   It then constructs a `ConfigurationBuilder` and adds the PostgreSQL configuration store using the `AddConfigurationStoreForPostgreSql` extension method. This method is responsible for connecting to PostgreSQL, retrieving encrypted configuration values, and decrypting them.
*   The `ConfigurationStoreHelper.Key(apiConnectionName)` is used to generate the specific key under which the API connection details are stored in PostgreSQL.
*   Finally, it deserializes the decrypted configuration values into an `ApiConnectionDetails` object and assigns the `apiConnectionName` to it.

<!-- END_METHOD: GetNamedApiConnectionDetails -->

## USAGE EXAMPLES

### Basic Retrieval of Named API Connection Details

This example demonstrates how to instantiate the reader and retrieve connection details for a specific API.

```csharp
using Microsoft.Extensions.Configuration;
using EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql;
using EdFi.Tools.ApiPublisher.Core.Configuration;

// Assume 'configuration' is an IConfiguration object loaded from your appsettings.json or other sources.
// Example:
// var configuration = new ConfigurationBuilder()
//     .AddJsonFile("appsettings.json")
//     .Build();

string apiConnectionName = "MyEdFiApi"; // The name of the API connection to retrieve

// Get the section containing the PostgreSQL configuration store settings.
// This section should contain a nested 'PostgreSql' object with 'ConnectionString' and 'EncryptionPassword'.
IConfigurationSection configurationStoreSection = configuration.GetSection("ConfigurationStore"); // Adjust "ConfigurationStore" to your actual section name

try
{
    var postgresReader = new PostgreSqlConfigurationNamedApiConnectionDetailsReader();
    ApiConnectionDetails connectionDetails = postgresReader.GetNamedApiConnectionDetails(apiConnectionName, configurationStoreSection);

    Console.WriteLine($"Successfully retrieved details for API: {connectionDetails.Name}");
    Console.WriteLine($"API URL: {connectionDetails.Url}");
    Console.WriteLine($"Key: {connectionDetails.Key}");
    // Note: Avoid printing secrets like 'Secret' in production logs.
}
catch (Exception ex)
{
    Console.Error.WriteLine($"Error retrieving API connection details: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On
*   `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`: Implements this interface to provide a standardized way of reading API connection details.
*   `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: The type of object returned, representing the structure of API connection information.
*   `[PostgresConfigurationStore](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\PostgresConfiguration.md)`: Used to deserialize the configuration settings specific to the PostgreSQL store.
*   `[ConfigurationStoreHelper](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConfigurationStoreHelper.md)`: Utilized to generate the correct key for accessing configuration values within the PostgreSQL store.
*   `[Microsoft.Extensions.Configuration.IConfigurationSection]`: The input configuration source.
*   `[Microsoft.Extensions.Configuration.ConfigurationBuilder]`: Used internally to build a configuration provider for the PostgreSQL store.
*   `[AddConfigurationStoreForPostgreSqlExtensions]`: (Implicitly via extension method) Provides the functionality to add the PostgreSQL configuration store to the `ConfigurationBuilder`.

### Used By
*   This class is likely used by higher-level components responsible for managing API connections and orchestrating publishing processes, such as a service that selects the appropriate `INamedApiConnectionDetailsReader` based on configuration.

### See Also
*   `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`: The interface defining the contract for this reader.
*   `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: The data structure representing API connection details.
*   `[PostgresConfigurationStore](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\PostgresConfiguration.md)`: The configuration model for the PostgreSQL store.