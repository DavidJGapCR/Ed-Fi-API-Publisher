# IPlugin Interface

## CLASS OVERVIEW

**Purpose**: Defines the contract for plugins that can extend the functionality of the Ed-Fi API Publisher.
**Architectural Role**: Plugin Interface
**Design Patterns**: Strategy (allows different implementations of plugin logic), Dependency Injection (used to inject configuration and dependencies).
**Key Responsibilities**:
*   Applying initial configuration from command-line arguments.
*   Registering plugin-specific services and configurations with the dependency injection container.
*   Performing final registrations after all configurations have been loaded.

## TECHNICAL DETAILS

### Dependencies

This interface relies on the following external libraries for its functionality:
*   `Autofac`: A popular dependency injection container for .NET.
*   `Microsoft.Extensions.Configuration`: Provides configuration management capabilities.

## API REFERENCE

### Method Summary Table

| Method Name | Description |
|---|---|
| `ApplyConfiguration` | Applies configuration settings from command-line arguments. |
| `PerformConfigurationRegistrations` | Registers plugin-specific services and configurations during the initial setup phase. |
| `PerformFinalRegistrations` | Performs final registrations after all configurations have been loaded. |

## METHOD DOCUMENTATION

### `ApplyConfiguration`
<!-- METHOD: ApplyConfiguration -->

**Purpose**: Allows a plugin to process command-line arguments and apply them to the configuration builder. This is typically used for setting up plugin-specific settings or overriding default behaviors.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| args | `string[]` | An array of command-line arguments passed to the application. |
| configBuilder | `IConfigurationBuilder` | The configuration builder to which settings can be added or modified. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- No specific exceptions are documented as being thrown by this method's contract. However, underlying configuration operations might throw exceptions.

**Example**:
```csharp
// Assuming 'plugin' is an instance of a class implementing IPlugin
plugin.ApplyConfiguration(new[] { "--plugin-setting", "value" }, configurationBuilder);
```

**Notes**:
- Plugins should parse the `args` array to identify and process their specific configuration parameters.
- The `configBuilder` can be used to add configuration providers (e.g., from JSON files, environment variables, or directly from the arguments).

<!-- END_METHOD: ApplyConfiguration -->

### `PerformConfigurationRegistrations`
<!-- METHOD: PerformConfigurationRegistrations -->

**Purpose**: Enables a plugin to register its services and dependencies with the `ContainerBuilder` during the initial configuration phase. This method is called before the final configuration is fully resolved.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| containerBuilder | `ContainerBuilder` | The Autofac container builder used to register services. |
| initialConfigurationRoot | `IConfigurationRoot` | The configuration root object containing settings resolved up to this point. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- No specific exceptions are documented as being thrown by this method's contract. However, dependency registration operations might throw exceptions.

**Example**:
```csharp
// Assuming 'plugin' is an instance of a class implementing IPlugin
var containerBuilder = new ContainerBuilder();
var initialConfig = new ConfigurationBuilder().Build(); // Example initial configuration

plugin.PerformConfigurationRegistrations(containerBuilder, initialConfig);
```

**Notes**:
- This is the primary method for a plugin to make its components available for dependency injection.
- Plugins can register their own types, third-party libraries, or custom configurations.
- The `initialConfigurationRoot` can be used to inject configuration values into registered services.

<!-- END_METHOD: PerformConfigurationRegistrations -->

### `PerformFinalRegistrations`
<!-- METHOD: PerformFinalRegistrations -->

**Purpose**: Allows a plugin to perform any final service registrations after all configurations have been loaded and initial registrations are complete. This is useful for registrations that depend on the complete configuration.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| containerBuilder | `ContainerBuilder` | The Autofac container builder used to register services. |
| finalConfigurationRoot | `IConfigurationRoot` | The configuration root object containing all resolved settings. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- No specific exceptions are documented as being thrown by this method's contract. However, dependency registration operations might throw exceptions.

**Example**:
```csharp
// Assuming 'plugin' is an instance of a class implementing IPlugin
var containerBuilder = new ContainerBuilder();
var finalConfig = new ConfigurationBuilder().AddJsonFile("appsettings.json").Build(); // Example final configuration

plugin.PerformFinalRegistrations(containerBuilder, finalConfig);
```

**Notes**:
- This method is called after `PerformConfigurationRegistrations` and after all configuration sources have been applied.
- It's suitable for registrations that require access to the complete set of configuration values.

<!-- END_METHOD: PerformFinalRegistrations -->

## USAGE EXAMPLES

### Basic Plugin Integration

This example demonstrates how a hypothetical plugin might be integrated into the application's startup process.

```csharp
// In the application's main startup logic:

// 1. Create a configuration builder
var configBuilder = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true);

// 2. Apply plugin-specific configuration from arguments
//    (This would typically be handled by the application's argument parsing logic)
string[] args = { "--myplugin:setting1", "value1", "--myplugin:setting2", "value2" };
// Assume a plugin instance is created and its ApplyConfiguration is called
// myPluginInstance.ApplyConfiguration(args, configBuilder);

// 3. Build the initial configuration
IConfigurationRoot initialConfiguration = configBuilder.Build();

// 4. Set up the dependency injection container
var containerBuilder = new ContainerBuilder();

// 5. Register core services (e.g., API publisher services)
//    containerBuilder.RegisterModule<ApiPublisherModule>();

// 6. Register plugin services
//    Assume a plugin instance is created and its PerformConfigurationRegistrations is called
// myPluginInstance.PerformConfigurationRegistrations(containerBuilder, initialConfiguration);

// 7. Build the container
var container = containerBuilder.Build();

// 8. Resolve the final configuration (potentially after more sources are added)
//    This might involve re-building the configuration or using a different approach
//    depending on the application's lifecycle. For simplicity, let's assume
//    initialConfiguration is sufficient for this example's final registrations.
IConfigurationRoot finalConfiguration = initialConfiguration; // In a real app, this might be more complex

// 9. Perform final plugin registrations
//    Assume a plugin instance is created and its PerformFinalRegistrations is called
// myPluginInstance.PerformFinalRegistrations(containerBuilder, finalConfiguration);

// 10. Re-build the container with final registrations
//     container = containerBuilder.Build(); // Or update the existing container if supported

// Now, services registered by the plugin can be resolved from the container.
```

## RELATIONSHIPS

**Depends On**:
*   `[Autofac.ContainerBuilder](https://autofac.org/api/Autofac.ContainerBuilder.html)`: Used for registering plugin services and dependencies.
*   `[Microsoft.Extensions.Configuration.IConfigurationBuilder](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationbuilder)`: Used to build the application's configuration.
*   `[Microsoft.Extensions.Configuration.IConfigurationRoot](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationroot)`: Represents the resolved configuration settings.

**Used By**:
*   Classes that implement the plugin loading and initialization logic within the Ed-Fi API Publisher.

**See Also**:
*   `[Plugin](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Aws\Plugin.md)`
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`