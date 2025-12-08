# Plugin Class

## Overview

**Purpose**: This class acts as a plugin for the Ed-Fi API Publisher, enabling the integration of SQL Server as a configuration store.
**Architectural Role**: Configuration Plugin
**Design Patterns**: Dependency Injection (via Autofac)
**Key Responsibilities**:
*   Registers SQL Server-specific configuration modules with the dependency injection container.
*   Determines whether the SQL Server configuration provider should be activated based on initial configuration.
*   Provides extension points for applying and finalizing configuration.

## Technical Details

### Dependencies

*   **Autofac**: Used for managing dependency injection and registering modules.
*   **EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer.Modules.PluginModule**: Contains the specific registrations for the SQL Server configuration store.
*   **EdFi.Tools.ApiPublisher.Core.Configuration.IConfigurationRootExtensions**: Provides extension methods for checking configuration provider selection.
*   **EdFi.Tools.ApiPublisher.Core.Plugin.IPlugin**: The interface implemented by this class, defining the plugin contract.
*   **Microsoft.Extensions.Configuration**: Core .NET configuration interfaces.

### Configuration

This plugin is activated and configured based on the presence of a "sqlServer" provider in the application's configuration. The `IsConnectionConfigurationProviderSelected` extension method on `IConfigurationRoot` is used to detect this.

## API Reference

### Method Summary

| Method Signature                                                              | Description                                                                                                                               |
| :---------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| `void ApplyConfiguration(string[] args, IConfigurationBuilder configBuilder)` | Applies any necessary command-line arguments or initial configuration to the configuration builder.                                         |
| `void PerformConfigurationRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot initialConfigurationRoot)` | Performs dependency injection registrations for the SQL Server configuration store if it's selected in the initial configuration. |
| `void PerformFinalRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot finalConfigurationRoot)` | Performs any final dependency injection registrations after all configuration has been loaded.                                            |

## Method Documentation

### `void ApplyConfiguration(string[] args, IConfigurationBuilder configBuilder)`
<!-- METHOD: ApplyConfiguration -->

**Purpose**: This method is intended to apply command-line arguments or initial configuration settings to the `IConfigurationBuilder`. In this specific implementation, it is a no-operation method as the SQL Server configuration does not require direct manipulation via this entry point.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| args | `string[]` | An array of command-line arguments passed to the application. |
| configBuilder | `IConfigurationBuilder` | The configuration builder to which settings can be applied. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None.

**Example**:
```csharp
// This method is typically called by the framework and requires no direct user invocation.
// If it were to be called, it would look like this:
// pluginInstance.ApplyConfiguration(new[] { "--some-setting", "value" }, configurationBuilder);
```

**Notes**:
- This method is part of the `IPlugin` interface contract.
- The current implementation is a placeholder.

<!-- END_METHOD: ApplyConfiguration -->

### `void PerformConfigurationRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot initialConfigurationRoot)`
<!-- METHOD: PerformConfigurationRegistrations -->

**Purpose**: This method is responsible for registering the necessary components for the SQL Server configuration store with the Autofac `ContainerBuilder` if the "sqlServer" configuration provider is selected.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| containerBuilder | `ContainerBuilder` | The Autofac container builder used for registering services. |
| initialConfigurationRoot | `IConfigurationRoot` | The configuration object containing the initial settings, used to determine if the SQL Server provider is active. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None.

**Example**:
```csharp
// This method is called by the API Publisher's plugin loading mechanism.
// It checks if the configuration root indicates that the 'sqlServer' provider is active.
// If so, it registers the PluginModule.
var containerBuilder = new ContainerBuilder();
// ... assume initialConfigurationRoot is populated and checked ...
if (initialConfigurationRoot.IsConnectionConfigurationProviderSelected("sqlServer"))
{
    containerBuilder.RegisterModule(new PluginModule());
}
```

**Notes**:
- The `IsConnectionConfigurationProviderSelected` extension method (from `EdFi.Tools.ApiPublisher.Core.Configuration`) is crucial here for conditionally registering the SQL Server specific dependencies.
- If the "sqlServer" provider is not selected, no registrations are made by this plugin.

<!-- END_METHOD: PerformConfigurationRegistrations -->

### `void PerformFinalRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot finalConfigurationRoot)`
<!-- METHOD: PerformFinalRegistrations -->

**Purpose**: This method allows for performing any final dependency injection registrations after all configuration has been loaded and processed. In this specific implementation, it is a no-operation method as no further registrations are required after the initial configuration setup for the SQL Server provider.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| containerBuilder | `ContainerBuilder` | The Autofac container builder used for registering services. |
| finalConfigurationRoot | `IConfigurationRoot` | The configuration object containing all loaded settings. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None.

**Example**:
```csharp
// This method is typically called by the framework after all other configuration and registrations.
// If it were to be called, it would look like this:
// pluginInstance.PerformFinalRegistrations(containerBuilder, finalConfigurationRoot);
```

**Notes**:
- This method is part of the `IPlugin` interface contract.
- The current implementation is a placeholder.

<!-- END_METHOD: PerformFinalRegistrations -->

## Usage Examples

### Basic Integration

The `Plugin` class is designed to be discovered and utilized by the Ed-Fi API Publisher's plugin system. It doesn't require direct instantiation or explicit calls in typical application code. Its primary role is to enable the SQL Server configuration store by registering its dependencies when the application is configured.

When the Ed-Fi API Publisher starts, it scans for plugins. If this `Plugin` class is found and the application's configuration specifies "sqlServer" as a connection provider, the `PerformConfigurationRegistrations` method will be invoked, automatically setting up the necessary services for SQL Server configuration.

## Relationships

### Depends On

*   `[PluginModule](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Aws\Modules\PluginModule.md)`: This module contains the concrete registrations for the SQL Server configuration store's services.
*   `[IPlugin](docs\src\EdFi.Tools.ApiPublisher.Core\Plugin\IPlugin.md)`: The interface that this class implements, defining the contract for all plugins.
*   `[IConfigurationRootExtensions](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\IConfigurationRootExtensions.md)`: Provides the `IsConnectionConfigurationProviderSelected` extension method used to conditionally register the plugin's components.

### Used By

*   The Ed-Fi API Publisher's plugin loading mechanism.

### See Also

*   `[PluginModule](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Aws\Modules\PluginModule.md)`: For details on the specific services registered for SQL Server configuration.
*   `[IPlugin](docs\src\EdFi.Tools.ApiPublisher.Core\Plugin\IPlugin.md)`: For understanding the general plugin interface and contract.