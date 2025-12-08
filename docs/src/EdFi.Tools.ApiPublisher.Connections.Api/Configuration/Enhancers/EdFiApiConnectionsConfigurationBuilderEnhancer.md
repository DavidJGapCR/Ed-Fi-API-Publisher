# EdFiApiConnectionsConfigurationBuilderEnhancer

**Purpose**: Enhances the application's configuration by dynamically loading and validating API connection details for both source and target endpoints.

**Architectural Role**: Configuration Enhancer / Service

**Design Patterns**: Strategy (implicitly, by delegating connection detail retrieval to `INamedApiConnectionDetailsReader`)

**Key Responsibilities**:
*   Reads initial API connection configurations from `IConfigurationRoot`.
*   Retrieves detailed API connection information for source and target connections, potentially from external sources via `INamedApiConnectionDetailsReader`.
*   Validates that all necessary API connection parameters are present and correctly configured.
*   Adds enhanced configuration values to the `IConfigurationBuilder`.

## TECHNICAL DETAILS

### Dependencies

The `EdFiApiConnectionsConfigurationBuilderEnhancer` relies on several key components to perform its configuration enhancement:

*   **`IConfigurationRoot`**: Represents the initial configuration loaded from various sources (e.g., appsettings.json). This class reads from it to get initial connection settings.
*   **`IConfigurationBuilder`**: An interface used to build an `IConfiguration` object. This class adds dynamically generated configuration values to it.
*   **`INamedApiConnectionDetailsReader`**: An interface responsible for fetching detailed API connection information based on a connection name. This is crucial for retrieving details not directly present in the initial configuration.
*   **`ApiConnectionDetails`**: A model class representing the details of an API connection. This class uses it to deserialize configuration sections and hold connection properties.
*   **`ConnectionConfiguration`**: A model class that represents the overall connection configuration, including source and target connections.
*   **`ILogger`**: Used for logging diagnostic information during the enhancement process.

### Configuration

This enhancer operates on configuration sections named:
*   `Connections:Source`: For the source API connection details.
*   `Connections:Target`: For the target API connection details.
*   `configurationStore`: Used by `INamedApiConnectionDetailsReader` to locate named connection configurations.

The enhancer expects `ApiConnectionDetails` to be defined for both `Source` and `Target` within the `Connections` section. If these are not fully defined, it attempts to enrich them using `INamedApiConnectionDetailsReader`.

### Error Handling

The enhancer implements robust error handling to ensure that API connections are correctly configured before proceeding:

*   **Missing Connection Name**: If connection details are not fully defined and no connection name is provided, an `ArgumentException` is thrown.
*   **Incomplete Named Connection Details**: If `INamedApiConnectionDetailsReader` retrieves connection details that are still not fully defined, an `ArgumentException` is thrown, listing the missing configuration values.
*   **Finalized Connection Validation**: After attempting to enhance the configuration, the enhancer re-validates that both the source and target connections are fully defined. If either is still incomplete, an `ArgumentException` is thrown, indicating the specific connection name that is not fully configured.

## API REFERENCE

### `Enhance` Method Summary

| Method Signature | Description |
|---|---|
| `void Enhance(IConfigurationRoot initialConfiguration, IConfigurationBuilder configurationBuilder)` | Enhances the application's configuration by loading and validating API connection details for source and target endpoints. |

## METHOD DOCUMENTATION

### `Enhance`
<!-- METHOD: Enhance -->

**Purpose**: Enhances the application's configuration by dynamically loading and validating API connection details for both source and target endpoints. This method reads initial configuration, attempts to enrich it with details from named connections if necessary, and then validates the completeness of the source and target connection configurations.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `initialConfiguration` | `IConfigurationRoot` | The initial configuration root containing settings loaded from various sources. |
| `configurationBuilder` | `IConfigurationBuilder` | The configuration builder to which enhanced configuration values will be added. |

**Returns**: `void` - This method does not return a value; it modifies the `configurationBuilder` in place.

**Throws**:
- `ArgumentException`: If the source or target connection details are not fully defined after the enhancement process, or if a connection name is missing when attempting to retrieve named connection details.

**Example**:
```csharp
// Assuming you have an IConfigurationRoot and IConfigurationBuilder instance
var initialConfig = new ConfigurationBuilder().AddJsonFile("appsettings.json").Build();
var configBuilder = new ConfigurationBuilder().AddConfiguration(initialConfig);

// Instantiate the enhancer (assuming DI provides _logger and _namedApiConnectionDetailsReader)
var enhancer = new EdFiApiConnectionsConfigurationBuilderEnhancer(_logger, _namedApiConnectionDetailsReader);

enhancer.Enhance(initialConfig, configBuilder);

// The configBuilder now contains the enhanced configuration
var finalConfiguration = configBuilder.Build();
```

**Notes**:
*   This method is designed to be called early in the application's startup process, before the final `IConfiguration` is built.
*   It prioritizes configuration values provided directly in the `Connections` section. If these are incomplete, it attempts to fetch missing details using the `INamedApiConnectionDetailsReader` based on the provided connection name.
*   The `configurationStore` section is used by the `INamedApiConnectionDetailsReader` to locate and retrieve named connection configurations.
*   The `Force` property (derived from `IgnoreIsolation`) and `TreatForbiddenPostAsWarning` are only applied to the target connection.

<!-- END_METHOD: Enhance -->

## USAGE EXAMPLES

### Basic Configuration Enhancement

This example demonstrates how to use the `EdFiApiConnectionsConfigurationBuilderEnhancer` to load and validate API connection details.

```csharp
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Serilog; // Assuming Serilog for logging

// --- Setup ---
// 1. Configure logging (e.g., Serilog)
var loggerConfiguration = new LoggerConfiguration()
    .MinimumLevel.Debug()
    .WriteTo.Console();
var logger = loggerConfiguration.CreateLogger();

// 2. Mock or instantiate INamedApiConnectionDetailsReader
//    In a real application, this would be registered with DI.
//    For this example, we'll use a simple mock.
var mockNamedApiConnectionDetailsReader = new Mock<INamedApiConnectionDetailsReader>();
// Configure mock behavior as needed for your test scenario

// 3. Create initial configuration
var configurationBuilder = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", optional: true) // Load from file if exists
    .AddEnvironmentVariables(); // Load from environment variables

var initialConfiguration = configurationBuilder.Build();

// 4. Create a new configuration builder to add enhanced values
var enhancedConfigurationBuilder = new ConfigurationBuilder()
    .AddConfiguration(initialConfiguration); // Start with existing configuration

// --- Enhancement ---
// 5. Instantiate the enhancer
var apiConnectionsEnhancer = new EdFiApiConnectionsConfigurationBuilderEnhancer(
    logger,
    mockNamedApiConnectionDetailsReader.Object); // Pass the mock reader

// 6. Call the Enhance method
apiConnectionsEnhancer.Enhance(initialConfiguration, enhancedConfigurationBuilder);

// --- Finalization ---
// 7. Build the final configuration
var finalConfiguration = enhancedConfigurationBuilder.Build();

// Now 'finalConfiguration' contains the fully enhanced and validated connection details.
// You can access them like:
var sourceUrl = finalConfiguration["Connections:Source:Url"];
var targetKey = finalConfiguration["Connections:Target:Key"];

Console.WriteLine($"Source URL: {sourceUrl}");
Console.WriteLine($"Target Key: {targetKey}");
```

### Handling Incomplete Configuration

This example illustrates how the enhancer throws an exception when connection details are insufficient.

```csharp
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Serilog;
using Moq; // For mocking

// --- Setup ---
var logger = new LoggerConfiguration().CreateLogger();

// Mock INamedApiConnectionDetailsReader to return incomplete details
var mockNamedApiConnectionDetailsReader = new Mock<INamedApiConnectionDetailsReader>();
var incompleteApiConnectionDetails = new ApiConnectionDetails
{
    Name = "MyIncompleteConnection",
    Url = "http://example.com/api",
    // Missing Key, Secret, AuthUrl
    MissingConfigurationValues = () => new[] { "Key", "Secret", "AuthUrl" }
};

mockNamedApiConnectionDetailsReader
    .Setup(r => r.GetNamedApiConnectionDetails(It.IsAny<string>(), It.IsAny<IConfigurationSection>()))
    .Returns(incompleteApiConnectionDetails);

var configurationBuilder = new ConfigurationBuilder();
var initialConfiguration = configurationBuilder.Build(); // Empty initial config

var enhancedConfigurationBuilder = new ConfigurationBuilder()
    .AddConfiguration(initialConfiguration);

// --- Enhancement Attempt ---
var apiConnectionsEnhancer = new EdFiApiConnectionsConfigurationBuilderEnhancer(
    logger,
    mockNamedApiConnectionDetailsReader.Object);

try
{
    apiConnectionsEnhancer.Enhance(initialConfiguration, enhancedConfigurationBuilder);
    var finalConfiguration = enhancedConfigurationBuilder.Build(); // This line should not be reached
}
catch (ArgumentException ex)
{
    Console.WriteLine($"Caught expected exception: {ex.Message}");
    // Expected output will detail the missing configuration values.
}
```

## RELATIONSHIPS

### Depends On
*   `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: Represents the structure for API connection details.
*   `[ConnectionConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Represents the overall structure for connection configurations.
*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Represents the collection of source and target connections within `ConnectionConfiguration`.
*   `[IConfigurationBuilder](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationbuilder)`: Interface for building configuration objects.
*   `[IConfigurationRoot](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationroot)`: Represents the root of a configuration provider.
*   `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`: Interface for reading named API connection details.
*   `[IConfigurationBuilderEnhancer](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\Enhancers\IConfigurationBuilderEnhancer.md)`: Interface for configuration builder enhancers.
*   `[ConnectionRole](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionRole.md)`: Enum to specify the role of a connection (Source or Target).
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Likely used for versioning or related metadata, though not directly evident in the provided snippet.
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Indicates a dependency or usage context, possibly related to how this configuration is consumed.

### Used By
*   This class is an implementation of `IConfigurationBuilderEnhancer`, so any system that uses `IConfigurationBuilderEnhancer` implementations would use this class.

### See Also
*   `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`
*   `[ConnectionConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`
*   `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`