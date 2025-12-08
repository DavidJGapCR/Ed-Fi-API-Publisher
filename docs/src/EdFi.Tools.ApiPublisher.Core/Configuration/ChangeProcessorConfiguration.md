# ChangeProcessorConfiguration Class

## Class Overview

**Purpose**: Holds configuration settings for the change processing pipeline.
**Architectural Role**: Configuration Model
**Design Patterns**: None explicitly, but acts as a data holder for configuration.
**Key Responsibilities**:
*   Stores authorization failure handling strategies.
*   Manages lists of resources with updatable keys.
*   Provides access to API version information and configuration store.

## Technical Details

### Dependencies

*   **`Microsoft.Extensions.Configuration.IConfigurationSection`**: Used to access configuration values from a specific section of the application's configuration.
*   **`Serilog.ILogger`**: Used for logging within the class.
*   **`EdFi.Tools.ApiPublisher.Core.Helpers.Version`**: Represents API version information.
*   **`EdFi.Tools.ApiPublisher.Core.Configuration.AuthorizationFailureHandling`**: Enum defining strategies for handling authorization failures.
*   **`EdFi.Tools.ApiPublisher.Core.Configuration.Options`**: Holds general options for the API publisher.

### Configuration

This class is designed to be populated with configuration values, likely from an `IConfiguration` source. The `ConfigurationStoreSection` property allows for further nested configuration to be accessed.

### Error Handling

The class itself does not implement complex error handling logic. Error handling strategies are defined by the `AuthorizationFailureHandling` enum, which is passed into the constructor.

### Thread Safety

The class is immutable after construction, with all properties being read-only. Therefore, it is thread-safe.

## API Reference

### Property Summary

| Property Name                 | Type                                     | Description                                                              |
|-------------------------------|------------------------------------------|--------------------------------------------------------------------------|
| `AuthorizationFailureHandling`| `AuthorizationFailureHandling[]`         | An array of strategies to handle authorization failures.                 |
| `ResourcesWithUpdatableKeys`  | `string[]`                               | An array of resource names that support updatable keys.                  |
| `JavascriptModuleFactory`     | `Func<string>`                           | A factory function that returns JavaScript module content.               |
| `Options`                     | `Options`                                | General options for the API publisher.                                   |
| `ConfigurationStoreSection`   | `IConfigurationSection`                  | The configuration section for the data store.                            |
| `SourceApiVersion`            | `Version`                                | The version of the source API.                                           |
| `TargetApiVersion`            | `Version`                                | The version of the target API.                                           |

## Method Documentation

### `ChangeProcessorConfiguration`
<!-- METHOD: ChangeProcessorConfiguration -->

**Purpose**: Initializes a new instance of the `ChangeProcessorConfiguration` class.

**Parameters**:

| Name                        | Type                                     | Description                                                                                             |
|-----------------------------|------------------------------------------|---------------------------------------------------------------------------------------------------------|
| `options`                   | `Options`                                | General options for the API publisher.                                                                  |
| `authorizationFailureHandling`| `AuthorizationFailureHandling[]`         | An array of strategies to handle authorization failures.                                                |
| `resourcesWithUpdatableKeys`| `string[]`                               | An array of resource names that support updatable keys.                                                 |
| `configurationStoreSection` | `IConfigurationSection`                  | The configuration section for the data store.                                                           |
| `javascriptModuleFactory`   | `Func<string>`                           | A factory function that returns JavaScript module content.                                              |

**Returns**: `void` - This is a constructor.

**Throws**:
- None explicitly documented.

**Example**:
```csharp
// Assuming 'options', 'authFailures', 'updatableResources', 'configSection', and 'jsFactory' are defined
var config = new ChangeProcessorConfiguration(
    options: options,
    authorizationFailureHandling: authFailures,
    resourcesWithUpdatableKeys: updatableResources,
    configurationStoreSection: configSection,
    javascriptModuleFactory: jsFactory);
```

**Notes**:
- This constructor is used to set up the core configuration for the change processor.

<!-- END_METHOD: ChangeProcessorConfiguration -->

## Usage Examples

### Basic Instantiation

This example demonstrates how to create an instance of `ChangeProcessorConfiguration` with sample data.

```csharp
// Assuming necessary using statements and definitions for Options, AuthorizationFailureHandling, etc.

// Sample data
var apiPublisherOptions = new Options { /* ... initialize options ... */ };
var authFailureStrategies = new[] { AuthorizationFailureHandling.Retry };
var resourcesWithUpdatableKeys = new[] { "Student", "Section" };
var mockConfigurationSection = new Mock<IConfigurationSection>().Object; // Using Moq for example
Func<string> jsModuleProvider = () => "// Sample JavaScript module content";

// Instantiate the configuration
var changeProcessorConfig = new ChangeProcessorConfiguration(
    options: apiPublisherOptions,
    authorizationFailureHandling: authFailureStrategies,
    resourcesWithUpdatableKeys: resourcesWithUpdatableKeys,
    configurationStoreSection: mockConfigurationSection,
    javascriptModuleFactory: jsModuleProvider);

// Set API versions (example)
changeProcessorConfig.SourceApiVersion = new Version("2.0");
changeProcessorConfig.TargetApiVersion = new Version("2.1");

// Accessing configuration
Console.WriteLine($"Source API Version: {changeProcessorConfig.SourceApiVersion}");
Console.WriteLine($"Target API Version: {changeProcessorConfig.TargetApiVersion}");
Console.WriteLine($"Number of resources with updatable keys: {changeProcessorConfig.ResourcesWithUpdatableKeys.Length}");
```

## Relationships

### Depends On

*   [`AuthorizationFailureHandling`](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md) - Defines strategies for handling authorization failures.
*   [`Func<string>`](https://learn.microsoft.com/en-us/dotnet/api/system.func-1) - Represents a delegate that returns a string, used here for a JavaScript module factory.
*   [`IConfigurationSection`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationsection) - Represents a section of configuration data.
*   [`Options`](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md) - Holds general options for the API publisher.
*   [`Version`](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md) - Represents an API version.
*   [`ILogger`](https://github.com/serilog/serilog/wiki/API-Reference#ilogger-interface) - Interface for logging.

### Used By

*   [`StreamingResourceProcessor`](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md) - This class is used by `StreamingResourceProcessor`.

### See Also

*   [`ApiPublisherSettings`](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md) - Likely contains related configuration types like `Options` and `AuthorizationFailureHandling`.
*   [`Version`](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md) - For understanding API version representation.