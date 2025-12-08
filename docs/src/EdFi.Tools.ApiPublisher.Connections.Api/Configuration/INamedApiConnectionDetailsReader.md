# INamedApiConnectionDetailsReader Interface

## CLASS OVERVIEW

**Purpose**: Defines a contract for reading API connection details based on a given name and configuration section.
**Architectural Role**: Configuration Reader / Service Interface
**Design Patterns**: Strategy (implicitly, as different implementations could provide different reading strategies)
**Key Responsibilities**:
*   Abstracting the mechanism for retrieving API connection configurations.
*   Providing a standardized way to access connection details by name.
*   Facilitating the integration with various configuration sources.

## TECHNICAL DETAILS

### Dependencies

This interface depends on `Microsoft.Extensions.Configuration.IConfigurationSection` to access configuration data. It also depends on `ApiConnectionDetails` to define the structure of the returned connection information.

### Configuration

Implementations of this interface are expected to read configuration values from an `IConfigurationSection`. This section would typically contain properties like API URL, API key, API secret, and other relevant connection parameters.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `GetNamedApiConnectionDetails` | Retrieves API connection details for a specified connection name from a configuration section. |

## METHOD DOCUMENTATION

### `ApiConnectionDetails GetNamedApiConnectionDetails(string apiConnectionName, IConfigurationSection configurationStoreSection)`
<!-- METHOD: GetNamedApiConnectionDetails -->

**Purpose**: Retrieves the configuration details for a specific API connection, identified by its name, from a designated configuration section.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `apiConnectionName` | `string` | The unique name of the API connection to retrieve details for. |
| `configurationStoreSection` | `IConfigurationSection` | The section within the application's configuration that holds the API connection settings. |

**Returns**: `ApiConnectionDetails` - An object containing the details of the requested API connection.

**Throws**:
- `KeyNotFoundException`: If an API connection with the specified `apiConnectionName` is not found within the `configurationStoreSection`.
- `ConfigurationErrorsException`: If required properties for an API connection are missing or invalid within the configuration.

**Example**:

```csharp
// Assuming 'configuration' is an IConfiguration object and 'apiConnectionsSection' is a section like "ApiConnections"
var apiConnectionDetailsReader = new DefaultNamedApiConnectionDetailsReader(); // Example implementation
var apiConnectionName = "MyProductionApi";
var apiConnectionDetails = apiConnectionDetailsReader.GetNamedApiConnectionDetails(apiConnectionName, apiConnectionsSection);

Console.WriteLine($"API URL: {apiConnectionDetails.Url}");
Console.WriteLine($"API Key: {apiConnectionDetails.Key}");
```

**Notes**:
- Implementations are responsible for parsing the `configurationStoreSection` to extract the necessary properties (e.g., URL, Key, Secret) for the given `apiConnectionName`.
- Error handling for missing or malformed configuration is crucial for robust implementations.

<!-- END_METHOD: GetNamedApiConnectionDetails -->

## USAGE EXAMPLES

### Basic Retrieval of API Connection Details

This example demonstrates how to use an implementation of `INamedApiConnectionDetailsReader` to fetch connection details for a specific API.

```csharp
// Assume 'configuration' is an instance of IConfiguration loaded from appsettings.json
// Assume the configuration has a section like:
// {
//   "ApiConnections": {
//     "MyProductionApi": {
//       "Url": "https://api.example.com/v1",
//       "Key": "prod-api-key",
//       "Secret": "prod-api-secret"
//     },
//     "MyStagingApi": {
//       "Url": "https://staging-api.example.com/v1",
//       "Key": "staging-api-key",
//       "Secret": "staging-api-secret"
//     }
//   }
// }

// Get the configuration section for API connections
IConfigurationSection apiConnectionsSection = configuration.GetSection("ApiConnections");

// Instantiate a concrete implementation of the reader (e.g., DefaultNamedApiConnectionDetailsReader)
var connectionReader = new DefaultNamedApiConnectionDetailsReader(); // Replace with your actual implementation

try
{
    // Retrieve details for a specific API connection
    string apiNameToFetch = "MyProductionApi";
    ApiConnectionDetails productionApiDetails = connectionReader.GetNamedApiConnectionDetails(apiNameToFetch, apiConnectionsSection);

    Console.WriteLine($"Successfully retrieved details for '{apiNameToFetch}':");
    Console.WriteLine($"  URL: {productionApiDetails.Url}");
    Console.WriteLine($"  Key: {productionApiDetails.Key}");
    // Note: Avoid logging secrets in production environments.

    // Retrieve details for another API connection
    apiNameToFetch = "MyStagingApi";
    ApiConnectionDetails stagingApiDetails = connectionReader.GetNamedApiConnectionDetails(apiNameToFetch, apiConnectionsSection);

    Console.WriteLine($"Successfully retrieved details for '{apiNameToFetch}':");
    Console.WriteLine($"  URL: {stagingApiDetails.Url}");
    Console.WriteLine($"  Key: {stagingApiDetails.Key}");
}
catch (KeyNotFoundException)
{
    Console.WriteLine($"Error: API connection configuration not found.");
}
catch (ConfigurationErrorsException ex)
{
    Console.WriteLine($"Error: Invalid API connection configuration: {ex.Message}");
}
catch (Exception ex)
{
    Console.WriteLine($"An unexpected error occurred: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On

*   `Microsoft.Extensions.Configuration.IConfigurationSection`: Used to access configuration values.
*   `EdFi.Tools.ApiPublisher.Connections.Api.Configuration.ApiConnectionDetails`: Represents the structure of the returned API connection information.

### Used By

*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Likely uses this interface to resolve API connection details when setting up connections.
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: May use this interface to obtain connection details for streaming resources.

### See Also

*   `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: The data structure holding API connection parameters.