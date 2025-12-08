# Plugin Class

**Purpose**: Implements the `IPlugin` interface to integrate AWS Systems Manager Parameter Store as a configuration source for the Ed-Fi API Publisher.

**Architectural Role**: Plugin Configuration

**Design Patterns**: Dependency Injection (via Autofac)

**Key Responsibilities**:
* Registers the AWS Parameter Store configuration module with the dependency injection container when selected.
* Provides an extension point for applying command-line arguments to the configuration builder (currently a no-op).

## TECHNICAL DETAILS

### Dependencies

* **Autofac**: Used for dependency injection container management.
* **EdFi.Tools.ApiPublisher.ConfigurationStore.Aws.Modules.PluginModule**: Contains the Autofac module responsible for registering AWS Parameter Store related services.
* **EdFi.Tools.ApiPublisher.Core.Configuration.IConfigurationRootExtensions**: Provides extension methods for checking if a specific configuration provider is selected.
* **EdFi.Tools.ApiPublisher.Core.Plugin.IPlugin**: The interface this class implements, defining the plugin contract.
* **Microsoft.Extensions.Configuration.IConfigurationBuilder**: Used to build the application's configuration.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `ApplyConfiguration` | Applies command-line arguments to the configuration builder. |
| `PerformConfigurationRegistrations` | Registers Autofac modules based on the selected configuration provider. |
| `PerformFinalRegistrations` | Performs final registrations after all configurations are loaded (currently a no-op). |

## METHOD DOCUMENTATION

### `ApplyConfiguration(string[] args, IConfigurationBuilder configBuilder)`
<!-- METHOD: ApplyConfiguration -->

**Purpose**: This method is intended to allow plugins to apply specific configurations based on command-line arguments. In this implementation, it is a no-operation as AWS Parameter Store configuration is not directly controlled by command-line arguments at this stage.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `args` | `string[]` | An array of command-line arguments passed to the application. |
| `configBuilder` | `IConfigurationBuilder` | The configuration builder to which settings can be applied. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None

**Example**:
```csharp
// This method is called by the core application during startup.
// Manual invocation is not typically required.
// var plugin = new Plugin();
// plugin.ApplyConfiguration(new string[] { "--some-arg" }, configurationBuilder);
```

**Notes**:
- The functionality for this method is not implemented in this plugin.

<!-- END_METHOD: ApplyConfiguration -->

### `PerformConfigurationRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot initialConfigurationRoot)`
<!-- METHOD: PerformConfigurationRegistrations -->

**Purpose**: This method is responsible for registering services with the Autofac dependency injection container. It checks if the "awsParameterStore" is selected as a configuration provider and, if so, registers the `PluginModule` which sets up the necessary services for interacting with AWS Systems Manager Parameter Store.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `containerBuilder` | `ContainerBuilder` | The Autofac container builder to register services with. |
| `initialConfigurationRoot` | `IConfigurationRoot` | The configuration root object containing the initial configuration settings. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None

**Example**:
```csharp
// This method is called by the core application during startup.
// Manual invocation is not typically required.
// var plugin = new Plugin();
// plugin.PerformConfigurationRegistrations(autofacContainerBuilder, initialConfiguration);
```

**Notes**:
- The `IsConnectionConfigurationProviderSelected` extension method is used to conditionally register the module.
- This ensures that AWS Parameter Store specific services are only registered when the user has explicitly configured the application to use it.

<!-- END_METHOD: PerformConfigurationRegistrations -->

### `PerformFinalRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot finalConfigurationRoot)`
<!-- METHOD: PerformFinalRegistrations -->

**Purpose**: This method is intended for performing any final registrations after all configuration sources have been loaded and processed. In this implementation, it is a no-operation as no additional registrations are required after the initial configuration setup for the AWS Parameter Store plugin.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `containerBuilder` | `ContainerBuilder` | The Autofac container builder. |
| `finalConfigurationRoot` | `IConfigurationRoot` | The fully loaded configuration root object. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None

**Example**:
```csharp
// This method is called by the core application during startup.
// Manual invocation is not typically required.
// var plugin = new Plugin();
// plugin.PerformFinalRegistrations(autofacContainerBuilder, finalConfiguration);
```

**Notes**:
- The functionality for this method is not implemented in this plugin.

<!-- END_METHOD: PerformFinalRegistrations -->

## USAGE EXAMPLES

This `Plugin` class is designed to be discovered and utilized by the Ed-Fi API Publisher's plugin system. Its primary function is to enable the use of AWS Systems Manager Parameter Store as a source for API publisher configurations.

**Scenario**: Configuring the Ed-Fi API Publisher to load settings from AWS Systems Manager Parameter Store.

1.  **Plugin Discovery**: The Ed-Fi API Publisher will discover this `Plugin.cs` file (likely through assembly scanning or explicit configuration).
2.  **Configuration Registration**: During the application's startup, the `PerformConfigurationRegistrations` method will be called. If the application's configuration (e.g., from `appsettings.json` or environment variables) indicates that `awsParameterStore` is the selected configuration provider, the `PluginModule` will be registered with the Autofac container.
3.  **Service Provisioning**: The `PluginModule` will then be responsible for registering all the necessary services to read configuration values from AWS Systems Manager Parameter Store. This might include clients for interacting with AWS, configuration readers, etc.
4.  **Configuration Loading**: Subsequently, the application will load configuration values from AWS Parameter Store, making them available for use by the API Publisher.

Manual instantiation and direct calls to the methods of this `Plugin` class are not typical for end-users. The framework handles its lifecycle.

## RELATIONSHIPS

### Depends On
* `[PluginModule](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Aws\Modules\PluginModule.md)`: This module contains the Autofac registrations for AWS Parameter Store specific services.
* `[IPlugin](docs\src\EdFi.Tools.ApiPublisher.Core\Plugin\IPlugin.md)`: The interface that this class implements, defining the contract for plugins.
* `[IConfigurationBuilder](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationbuilder)`: Used to build the application's configuration.
* `[ContainerBuilder](https://autofac.readthedocs.io/en/latest/integration/aspnetcore.html#containerbuilder)`: Used for registering dependencies with Autofac.
* `[IConfigurationRoot](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationroot)`: Represents the root of a configuration.
* `[IConfigurationRootExtensions](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\IConfigurationRootExtensions.md)`: Provides helper methods for configuration root.

### Used By
* Ed-Fi API Publisher Core Framework (Implicitly through the plugin loading mechanism).

### See Also
* `[PluginModule](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Aws\Modules\PluginModule.md)`: For details on how AWS Parameter Store services are registered.
* `[IPlugin](docs\src\EdFi.Tools.ApiPublisher.Core\Plugin\IPlugin.md)`: For understanding the general plugin contract.