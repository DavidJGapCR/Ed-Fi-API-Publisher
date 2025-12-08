# Plugin Class

## Overview

**Purpose**: This class acts as a plugin for the Ed-Fi API Publisher, enabling support for SQLite as a data source or target.
**Architectural Role**: Plugin Configuration and Registration
**Design Patterns**: Dependency Injection (via Autofac modules)
**Key Responsibilities**:
*   Applies command-line arguments to the configuration builder.
*   Registers Autofac modules for SQLite-specific functionality.
*   Conditionally registers source or target modules based on the configured connection types.

## Technical Details

### Dependencies

*   **Autofac**: Used for dependency injection container management.
*   **Microsoft.Extensions.Configuration**: Used for configuration building and management.
*   **EdFi.Tools.ApiPublisher.Core**: Provides core interfaces and helper classes for the API Publisher.

### Configuration

This plugin contributes to the application's configuration by allowing command-line arguments to specify SQLite connection file paths.

*   `--sourceFile`: Maps to `Connections:Source:File` in the configuration.
*   `--targetFile`: Maps to `Connections:Target:File` in the configuration.

## API Reference

### Method Summary

| Method Signature                                                                  | Description                                                                                                                               |
| :-------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| `ApplyConfiguration(string[] args, IConfigurationBuilder configBuilder)`          | Applies command-line arguments to the configuration builder, mapping specific arguments to configuration keys.                            |
| `PerformConfigurationRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot initialConfigurationRoot)` | Performs initial Autofac registrations, typically registering common modules required by the plugin.                                      |
| `PerformFinalRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot finalConfigurationRoot)` | Performs final Autofac registrations, conditionally registering SQLite-specific modules based on the resolved connection types. |

## Method Documentation

### `ApplyConfiguration`
<!-- METHOD: ApplyConfiguration -->

**Purpose**: This method allows the plugin to intercept and process command-line arguments, mapping them to specific configuration settings within the application. This is crucial for enabling dynamic configuration of connection details, such as file paths for SQLite databases.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| args | `string[]` | An array of command-line arguments passed to the application. |
| configBuilder | `IConfigurationBuilder` | The configuration builder instance to which new configuration sources can be added. |

**Returns**: `void` - This method does not return a value.

**Example**:
```csharp
// Assuming 'args' contains ["--sourceFile", "mySource.db", "--targetFile", "myTarget.db"]
var configBuilder = new ConfigurationBuilder();
pluginInstance.ApplyConfiguration(args, configBuilder);
// The configBuilder will now be configured to load these values from the command line.
```

**Notes**:
- The mapping `["--sourceFile"] = "Connections:Source:File"` means that if `--sourceFile` is provided on the command line, its value will be stored in the configuration under the key `Connections:Source:File`.
- Similarly, `--targetFile` maps to `Connections:Target:File`.

<!-- END_METHOD: ApplyConfiguration -->

### `PerformConfigurationRegistrations`
<!-- METHOD: PerformConfigurationRegistrations -->

**Purpose**: This method is responsible for performing initial dependency injection registrations using Autofac. It registers modules that are common or required for the plugin's basic functionality, regardless of the specific connection types being used.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| containerBuilder | `ContainerBuilder` | The Autofac container builder used to register services and modules. |
| initialConfigurationRoot | `IConfigurationRoot` | The configuration root object populated with initial configuration values. |

**Returns**: `void` - This method does not return a value.

**Example**:
```csharp
var containerBuilder = new ContainerBuilder();
var configurationRoot = new ConfigurationBuilder().Build(); // Simplified for example
pluginInstance.PerformConfigurationRegistrations(containerBuilder, configurationRoot);
// The containerBuilder now has modules registered by the plugin.
```

**Notes**:
- This method is called early in the application's startup process.
- It ensures that any fundamental components provided by the plugin are available in the dependency injection container.

<!-- END_METHOD: PerformConfigurationRegistrations -->

### `PerformFinalRegistrations`
<!-- METHOD: PerformFinalRegistrations -->

**Purpose**: This method performs the final dependency injection registrations, conditionally adding modules based on the resolved source and target connection types from the configuration. This allows the plugin to provide specific implementations for SQLite when it's designated as either a source or a target.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| containerBuilder | `ContainerBuilder` | The Autofac container builder used to register services and modules. |
| finalConfigurationRoot | `IConfigurationRoot` | The configuration root object populated with all configuration values, including those from command-line arguments. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- `ArgumentNullException`: If `containerBuilder` or `finalConfigurationRoot` is null.

**Example**:
```csharp
var containerBuilder = new ContainerBuilder();
var configurationRoot = new ConfigurationBuilder()
    .AddCommandLine(new[] { "--sourceConnectionType", "sqlite" })
    .Build();

pluginInstance.PerformFinalRegistrations(containerBuilder, configurationRoot);
// If sourceConnectionType is 'sqlite', SqliteAsSourceModule will be registered.
```

**Notes**:
- The `SqliteConnectionType` constant is used to identify SQLite connections.
- If the source connection type is determined to be "sqlite", an instance of `SqliteAsSourceModule` is registered with the container.
- If the target connection type is determined to be "sqlite", an instance of `SqliteAsTargetModule` is registered with the container.
- The `ConfigurationHelper.GetSourceConnectionType` and `ConfigurationHelper.GetTargetConnectionType` methods are used to abstract the logic of retrieving these types from the configuration.
- A `TODO` comment indicates that support for SQLite as a source is not yet fully implemented.

<!-- END_METHOD: PerformFinalRegistrations -->

## Usage Examples

### Basic Plugin Integration

This example demonstrates how the `Plugin` class would be instantiated and its methods called during the application's startup process.

```csharp
using Autofac;
using EdFi.Tools.ApiPublisher.Connections.Sqlite;
using EdFi.Tools.ApiPublisher.Core.Configuration;
using Microsoft.Extensions.Configuration;

// Simulate application startup
var args = new string[] { "--sourceFile", "source.db", "--targetFile", "target.db", "--sourceConnectionType", "sqlite", "--targetConnectionType", "api" };
var configBuilder = new ConfigurationBuilder();

var plugin = new Plugin();

// 1. Apply command-line arguments to configuration
plugin.ApplyConfiguration(args, configBuilder);

// 2. Build the initial configuration
var initialConfiguration = configBuilder.Build();

// 3. Perform initial registrations
var containerBuilder = new ContainerBuilder();
plugin.PerformConfigurationRegistrations(containerBuilder, initialConfiguration);

// 4. Perform final registrations (which might depend on resolved connection types)
plugin.PerformFinalRegistrations(containerBuilder, initialConfiguration);

// Build the container
var container = containerBuilder.Build();

// Now the container is ready with SQLite-specific registrations if configured.
Console.WriteLine("Plugin integrated and container built.");
```

## Relationships

### Depends On

*   `[Autofac.ContainerBuilder](https://autofac.org/api/Autofac.ContainerBuilder)`: Used for registering dependency injection modules and services.
*   `[EdFi.Tools.ApiPublisher.Connections.Sqlite.Modules.PluginModule](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Modules\PluginModule.md)`: A module registered in `PerformConfigurationRegistrations`.
*   `[EdFi.Tools.ApiPublisher.Connections.Sqlite.Modules.SqliteAsSourceModule](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Modules\SqliteAsSourceModule.md)`: Conditionally registered in `PerformFinalRegistrations` when SQLite is the source.
*   `[EdFi.Tools.ApiPublisher.Connections.Sqlite.Modules.SqliteAsTargetModule](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Modules\SqliteAsTargetModule.md)`: Conditionally registered in `PerformFinalRegistrations` when SQLite is the target.
*   `[EdFi.Tools.ApiPublisher.Core.Configuration.ConfigurationHelper](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConfigurationHelper.md)`: Used to retrieve connection types from the configuration.
*   `[EdFi.Tools.ApiPublisher.Core.Plugin.IPlugin](docs\src\EdFi.Tools.ApiPublisher.Core\Plugin\IPlugin.md)`: The interface implemented by this class.
*   `[Microsoft.Extensions.Configuration.IConfigurationBuilder](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationbuilder)`: Used to add configuration sources, such as command-line arguments.
*   `[Microsoft.Extensions.Configuration.IConfigurationRoot](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationroot)`: Represents the final configuration object.

### Used By

*   The Ed-Fi API Publisher's core plugin loading mechanism.

### See Also

*   `[SqliteAsSourceModule](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Modules\SqliteAsSourceModule.md)`
*   `[SqliteAsTargetModule](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Modules\SqliteAsTargetModule.md)`
*   `[IPlugin](docs\src\EdFi.Tools.ApiPublisher.Core\Plugin\IPlugin.md)`