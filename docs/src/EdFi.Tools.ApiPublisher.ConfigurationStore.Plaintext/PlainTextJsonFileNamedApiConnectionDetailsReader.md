# `PlainTextJsonFileNamedApiConnectionDetailsReader`

**Purpose**: Reads API connection details from a plaintext JSON file named `plainTextNamedConnections.json`.
**Architectural Role**: Configuration Reader / Service
**Design Patterns**: Strategy (implements `INamedApiConnectionDetailsReader` interface)
**Key Responsibilities**:
*   Reads API connection configurations from a predefined JSON file.
*   Retrieves specific API connection details by name, ignoring case.
*   Provides a default `ApiConnectionDetails` object if a named connection is not found.

## TECHNICAL DETAILS

### Dependencies

*   **`Microsoft.Extensions.Configuration`**: Used for building and reading configuration from JSON files.
*   **`EdFi.Tools.ApiPublisher.Connections.Api.Configuration.ApiConnectionDetails`**: Represents the structure of API connection details.
*   **`EdFi.Tools.ApiPublisher.Connections.Api.Configuration.INamedApiConnectionDetailsReader`**: The interface implemented by this class, defining the contract for reading named API connections.
*   **`EdFi.Tools.ApiPublisher.ConfigurationStore.Plaintext.PlainTextNamedConnectionConfiguration`**: A custom configuration model to deserialize the JSON file content.

### Configuration

This class reads configuration from a file named `plainTextNamedConnections.json` located in the application's execution directory. The structure of this file is expected to match the `PlainTextNamedConnectionConfiguration` model, which contains a list of named API connections.

### Error Handling

If the `plainTextNamedConnections.json` file is not found or is malformed, the `ConfigurationBuilder` might throw exceptions during the `Build()` or `Get<T>()` operations. The current implementation does not explicitly handle these exceptions, relying on the caller to manage them. If a specific `apiConnectionName` is not found within the loaded connections, a new `ApiConnectionDetails` object with only the `Name` property populated is returned.

### Thread Safety

The `GetNamedApiConnectionDetails` method is stateless and does not modify any shared state. The `ConfigurationBuilder` and `IConfiguration` objects are generally thread-safe for reading. Therefore, this class is considered thread-safe.

## API REFERENCE

### Method Summary

| Method Name                     | Description                                                                                                                             |
| :------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------- |
| `GetNamedApiConnectionDetails`  | Retrieves API connection details for a given connection name from a plaintext JSON file.                                                |

### Method Documentation

### `ApiConnectionDetails GetNamedApiConnectionDetails(string apiConnectionName, IConfigurationSection configurationStoreSection)`
<!-- METHOD: GetNamedApiConnectionDetails -->

**Purpose**: Retrieves API connection details for a given connection name from a plaintext JSON file named `plainTextNamedConnections.json`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `apiConnectionName` | `string` | The name of the API connection to retrieve. This lookup is case-insensitive. |
| `configurationStoreSection` | `IConfigurationSection` | This parameter is currently unused by the implementation but is part of the `INamedApiConnectionDetailsReader` interface. |

**Returns**: `ApiConnectionDetails` - An `ApiConnectionDetails` object populated with the found connection details, or a new `ApiConnectionDetails` object with only the `Name` property set if the connection is not found.

**Throws**:
- `Microsoft.Extensions.Configuration.ConfigurationException`: Potentially thrown if the `plainTextNamedConnections.json` file is malformed or cannot be read.

**Example**:
```csharp
// Assuming 'configurationStoreSection' is an IConfigurationSection obtained elsewhere
// and plainTextNamedConnections.json contains a connection named "MyApi"
var reader = new PlainTextJsonFileNamedApiConnectionDetailsReader();
var connectionDetails = reader.GetNamedApiConnectionDetails("MyApi", configurationStoreSection);

// connectionDetails will contain the details for "MyApi"
```

**Notes**:
- The `plainTextNamedConnections.json` file is expected to be in the application's current working directory.
- The search for the API connection name is case-insensitive.
- If no matching connection is found, a default `ApiConnectionDetails` object is returned with the `Name` property set to the requested `apiConnectionName`.

<!-- END_METHOD: GetNamedApiConnectionDetails -->

## USAGE EXAMPLES

### Basic Retrieval

This example demonstrates how to instantiate the reader and retrieve connection details for a specific API.

```csharp
// Assume 'configurationStoreSection' is an IConfigurationSection obtained from your application's configuration
// For demonstration purposes, we'll create a dummy one. In a real app, this comes from IConfiguration.
var configurationRoot = new Microsoft.Extensions.Configuration.ConfigurationBuilder()
    .AddInMemoryCollection() // Add a dummy configuration source
    .Build();
var configurationStoreSection = configurationRoot.GetSection("SomeSection"); // Dummy section

var apiConnectionName = "MyEdFiApi";
var connectionReader = new PlainTextJsonFileNamedApiConnectionDetailsReader();

try
{
    var apiConnectionDetails = connectionReader.GetNamedApiConnectionDetails(apiConnectionName, configurationStoreSection);

    if (apiConnectionDetails.Name != null && !apiConnectionDetails.Name.Equals(apiConnectionName, StringComparison.OrdinalIgnoreCase))
    {
        Console.WriteLine($"Successfully retrieved connection details for '{apiConnectionDetails.Name}'.");
        // Use apiConnectionDetails.Url, apiConnectionDetails.Key, apiConnectionDetails.Secret, etc.
    }
    else
    {
        Console.WriteLine($"Connection '{apiConnectionName}' not found. Using default details.");
        // Handle the case where the connection was not found and a default was returned.
    }
}
catch (Exception ex)
{
    Console.WriteLine($"An error occurred while reading API connection details: {ex.Message}");
    // Handle potential file reading or parsing errors
}
```

## RELATIONSHIPS

### Depends On

*   `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: Represents the structure of API connection details that are read and returned.
*   `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`: The interface this class implements, defining the contract for reading named API connections.
*   `[PlainTextNamedConnectionConfiguration](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Plaintext\PlainTextNamedConnectionConfiguration.md)`: A model used to deserialize the content of the `plainTextNamedConnections.json` file.
*   `[Microsoft.Extensions.Configuration.ConfigurationBuilder](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbuilder)`: Used to build the configuration object from the JSON file.
*   `[Microsoft.Extensions.Configuration.IConfigurationSection](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationsection)`: The interface for configuration sections, though the `configurationStoreSection` parameter is not utilized in this specific implementation.

### Used By

*   This class is likely used by higher-level services or processors that require API connection details based on a given name. Specific classes that depend on this are not detailed in the provided context but would typically be found in modules responsible for API interaction or configuration management.

### See Also

*   `[PlainTextNamedConnectionConfiguration](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Plaintext\PlainTextNamedConnectionConfiguration.md)`: The configuration model that defines the structure of the `plainTextNamedConnections.json` file.
*   `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`: The interface that defines the contract for reading named API connections, allowing for different implementations (e.g., from environment variables, Azure Key Vault, etc.).