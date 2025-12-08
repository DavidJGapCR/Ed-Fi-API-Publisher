# ConfigurationBuilderFactory

**Purpose**: Creates a configuration builder that incorporates settings from multiple sources, including JSON files, environment variables, and command-line arguments.

**Architectural Role**: Configuration Factory

**Design Patterns**: Factory Method

**Key Responsibilities**:
*   Constructs an `IConfigurationBuilder` instance.
*   Configures the builder to load settings from predefined JSON files (`apiPublisherSettings.json`, `configurationStoreSettings.json`).
*   Integrates environment variables with a specific prefix (`EdFi:ApiPublisher:`).
*   Maps command-line arguments to specific configuration keys, enabling flexible runtime configuration.

## TECHNICAL DETAILS

### Dependencies

This class leverages the `Microsoft.Extensions.Configuration` library to build the configuration. It relies on the following configuration providers:
*   `JsonConfigurationProvider`: For reading settings from JSON files.
*   `EnvironmentVariablesConfigurationProvider`: For reading settings from environment variables.
*   `CommandLineConfigurationProvider`: For reading settings from command-line arguments.

### Configuration

The `ConfigurationBuilderFactory` is designed to load configuration from the following sources in a specific order of precedence (later sources override earlier ones):
1.  `apiPublisherSettings.json`
2.  `configurationStoreSettings.json`
3.  Environment variables prefixed with `EdFi:ApiPublisher:`
4.  Command-line arguments

A comprehensive mapping is provided for command-line arguments to configuration keys, covering connection details for source and target systems (API and SQLite), publisher options, resource selection, and PostgreSQL configuration store settings.

## API REFERENCE

### `Create(string[] commandLineArgs)`

**Purpose**: Creates a configuration builder incorporating settings files, environment variables and command-line arguments.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| commandLineArgs | `string[]` | An array of strings representing the command-line arguments passed to the application. |

**Returns**: `IConfigurationBuilder` - An instance of `IConfigurationBuilder` pre-configured with various sources.

**Throws**:
- No specific exceptions are documented as being thrown by this method. However, underlying configuration provider methods might throw exceptions if files are missing or malformed, or if environment variables are inaccessible.

**Example**:
```csharp
var configurationBuilder = new ConfigurationBuilderFactory().Create(new[] { "--sourceUrl", "http://localhost:5000" });
var configuration = configurationBuilder.Build();
```

**Notes**:
- The order in which configuration sources are added to the builder determines their precedence. Later sources will override values from earlier sources if they share the same key.
- The `StringComparer.OrdinalIgnoreCase` is used for command-line argument parsing, making them case-insensitive.

<!-- END_METHOD: Create -->

## USAGE EXAMPLES

### Basic Configuration Loading

This example demonstrates how to use the `ConfigurationBuilderFactory` to create a configuration object that can be used to access application settings.

```csharp
using EdFi.Tools.ApiPublisher.Core.Configuration;
using Microsoft.Extensions.Configuration;

// Assume commandLineArgs are populated from the application's entry point
string[] commandLineArgs = new[] { "--sourceName", "MySourceApi", "--targetName", "MyTargetApi" };

var configurationBuilderFactory = new ConfigurationBuilderFactory();
var configurationBuilder = configurationBuilderFactory.Create(commandLineArgs);

// Build the final configuration object
IConfigurationRoot configuration = configurationBuilder.Build();

// Access settings
string sourceName = configuration["Connections:Source:Name"]; // Will be "MySourceApi"
string targetName = configuration["Connections:Target:Name"]; // Will be "MyTargetApi"
string bearerTokenRefreshMinutes = configuration["Options:BearerTokenRefreshMinutes"]; // From apiPublisherSettings.json or environment variables
```

### Loading with Environment Variables and JSON Files

This example shows how the factory combines settings from `apiPublisherSettings.json`, `configurationStoreSettings.json`, and environment variables.

```csharp
// Assume apiPublisherSettings.json contains:
// {
//   "Options": {
//     "MaxRetryAttempts": 5
//   }
// }
// And an environment variable EdFi:ApiPublisher:Options:MaxRetryAttempts is set to 10

string[] commandLineArgs = Array.Empty<string>();

var configurationBuilderFactory = new ConfigurationBuilderFactory();
var configurationBuilder = configurationBuilderFactory.Create(commandLineArgs);
IConfigurationRoot configuration = configurationBuilder.Build();

// The value from the environment variable will take precedence over the JSON file
int maxRetryAttempts = configuration.GetValue<int>("Options:MaxRetryAttempts"); // Will be 10
```

## RELATIONSHIPS

### Depends On
- `[IConfigurationBuilder](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConfigurationBuilderFactory.md)` - Used to construct the configuration object.
- `[AddJsonFile](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConfigurationBuilderFactory.md)` - Method used to add JSON configuration files.
- `[AddEnvironmentVariables](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConfigurationBuilderFactory.md)` - Method used to add environment variables as a configuration source.
- `[AddCommandLine](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConfigurationBuilderFactory.md)` - Method used to add command-line arguments as a configuration source.
- `[Dictionary<string, string>](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConfigurationBuilderFactory.md)` - Used to map command-line arguments to configuration keys.

### Used By
- `[ApiPublisherBootstrapper](docs\src\EdFi.Tools.ApiPublisher.Core\Bootstrapping\ApiPublisherBootstrapper.md)` - Likely uses this factory to build the configuration for the API publisher.

### See Also
- `[ApiPublisherSettings](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)` - Represents the strongly-typed settings loaded from the configuration.
- `[ConnectionConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)` - Represents connection details for source and target systems.