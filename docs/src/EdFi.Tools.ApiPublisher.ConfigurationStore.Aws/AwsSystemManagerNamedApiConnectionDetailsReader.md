# AwsSystemManagerNamedApiConnectionDetailsReader

**Purpose**: Reads API connection details for a named API connection from AWS Systems Manager Parameter Store.
**Architectural Role**: Configuration Reader / Service
**Design Patterns**: Strategy (implements `INamedApiConnectionDetailsReader` interface)
**Key Responsibilities**:
*   Retrieves AWS configuration options from the provided `IConfigurationSection`.
*   Constructs an `IConfiguration` object using the AWS Systems Manager provider.
*   Deserializes API connection details from AWS Systems Manager into an `ApiConnectionDetails` object.

## TECHNICAL DETAILS

### Dependencies

This class depends on the following external components:

*   **Microsoft.Extensions.Configuration**: For configuration building and retrieval.
*   **EdFi.Tools.ApiPublisher.Connections.Api.Configuration**: For the `ApiConnectionDetails` model and `INamedApiConnectionDetailsReader` interface.
*   **EdFi.Tools.ApiPublisher.Core.Configuration**: For `ConfigurationStoreHelper` to construct the AWS Systems Manager parameter key.

### Configuration

This class relies on the `IConfigurationSection` passed to its `GetNamedApiConnectionDetails` method. Specifically, it expects a section that can provide AWS configuration, typically through an `AddAWSOptions` extension method, to configure the `SystemsManager` configuration provider.

## API REFERENCE

### `GetNamedApiConnectionDetails`

```csharp
public ApiConnectionDetails GetNamedApiConnectionDetails(string apiConnectionName, IConfigurationSection configurationStoreSection)
```

**Purpose**: Retrieves and deserializes API connection details for a specific named connection from AWS Systems Manager Parameter Store.

**Parameters**:
| Name | Type | Description |
|---|---|---|
| `apiConnectionName` | `string` | The name of the API connection to retrieve details for. |
| `configurationStoreSection` | `IConfigurationSection` | The configuration section containing AWS-specific settings for accessing Systems Manager. |

**Returns**: `ApiConnectionDetails` - An object containing the API connection details.

**Throws**:
- `Microsoft.Extensions.Configuration.Binder.ConfigurationException`: If the configuration values in AWS Systems Manager cannot be bound to the `ApiConnectionDetails` type.
- `Amazon.Runtime.AmazonServiceException`: If there are issues communicating with AWS Systems Manager.

**Example**:
```csharp
// Assuming 'config' is an IConfiguration object and 'configurationStoreSection' is a relevant section
var awsReader = new AwsSystemManagerNamedApiConnectionDetailsReader();
var connectionDetails = awsReader.GetNamedApiConnectionDetails("MyApiConnection", configurationStoreSection);
```

**Notes**:
*   The method constructs a configuration source that reads from AWS Systems Manager Parameter Store.
*   The key used to retrieve parameters from Systems Manager is derived from the `apiConnectionName` using `ConfigurationStoreHelper.Key()`.
*   The retrieved parameters are then deserialized into an `ApiConnectionDetails` object.
*   The `Name` property of the `ApiConnectionDetails` object is explicitly set to the provided `apiConnectionName`.

## USAGE EXAMPLES

### Basic Retrieval of API Connection Details

This example demonstrates how to instantiate `AwsSystemManagerNamedApiConnectionDetailsReader` and use it to fetch connection details for a specific API connection named "ProductionApi". It assumes you have an `IConfiguration` object set up with AWS Systems Manager integration and a configuration section named "AwsParameterStore".

```csharp
// Assume 'configuration' is an IConfiguration instance loaded with AWS Systems Manager provider
// Assume 'awsParameterStoreSection' is an IConfigurationSection pointing to the relevant part of the configuration

var awsConnectionReader = new AwsSystemManagerNamedApiConnectionDetailsReader();

try
{
    var apiConnectionDetails = awsConnectionReader.GetNamedApiConnectionDetails(
        "ProductionApi",
        awsParameterStoreSection);

    Console.WriteLine($"Successfully retrieved connection details for: {apiConnectionDetails.Name}");
    Console.WriteLine($"Endpoint: {apiConnectionDetails.Endpoint}");
    // ... access other properties like ApiKey, ClientId, etc.
}
catch (Exception ex)
{
    Console.WriteLine($"Error retrieving API connection details: {ex.Message}");
    // Handle exceptions appropriately
}
```

## RELATIONSHIPS

### Depends On
*   `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`: This class implements the interface, defining its contract for reading named API connection details.
*   `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: The class deserializes configuration data into instances of this type.
*   `[ConfigurationStoreHelper](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConfigurationStoreHelper.md)`: Used to generate the correct key for retrieving parameters from AWS Systems Manager.
*   `[Microsoft.Extensions.Configuration.IConfiguration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfiguration)`: The core interface for configuration management in .NET.
*   `[Microsoft.Extensions.Configuration.IConfigurationSection](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationsection)`: Represents a section of configuration, used here to get AWS-specific settings.
*   `[Microsoft.Extensions.Configuration.SystemsManager.SystemsManagerConfigurationExtensions](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.systemsmanager.systemsmangerconfigurationextensions)`: Provides the `AddSystemsManager` extension method for building the configuration.

### Used By
*   This class is likely used by components responsible for managing API connections, such as a configuration service or a connection factory, which need to dynamically load connection details based on a given name.

### See Also
*   `[AwsParameterStoreConfigurationProvider](https://github.com/aws/aws-sdk-net/blob/main/sdk/src/Services/SimpleSystemsManagement/SystemsManagerConfigurationProvider.cs)`: The underlying configuration provider that reads from AWS Systems Manager.
*   `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`: The interface this class implements, providing alternative implementations for different configuration stores.