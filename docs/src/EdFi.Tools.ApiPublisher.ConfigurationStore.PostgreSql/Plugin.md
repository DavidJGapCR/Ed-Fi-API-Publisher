# Plugin Class

## Overview

**Purpose**: This class acts as a plugin for the Ed-Fi API Publisher, specifically enabling configuration for a PostgreSQL-based configuration store.
**Architectural Role**: Plugin Configuration
**Design Patterns**: Dependency Injection (via Autofac)
**Key Responsibilities**:
*   Registers necessary modules for PostgreSQL configuration when it's selected.
*   Provides an extension point for applying command-line arguments to configuration.
*   Facilitates the integration of PostgreSQL as a configuration backend for the API Publisher.

## Technical Details

### Dependencies

This plugin relies on Autofac for dependency injection and Microsoft.Extensions.Configuration for configuration management. It also depends on custom modules and interfaces defined within the Ed-Fi API Publisher core libraries.

### Configuration

The plugin's behavior is conditional based on the application's configuration. It checks if the "postgreSql" provider is selected in the `initialConfigurationRoot` to determine whether to register its associated modules.

## API Reference

### Method Summary

| Method Signature                                                              | Description                                                                                                                             |
|-------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| `void ApplyConfiguration(string[] args, IConfigurationBuilder configBuilder)` | Applies any necessary command-line arguments or configurations to the configuration builder.                                              |
| `void PerformConfigurationRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot initialConfigurationRoot)` | Performs initial dependency injection registrations based on the selected configuration provider.                                         |
| `void PerformFinalRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot finalConfigurationRoot)` | Performs final dependency injection registrations after all configuration has been loaded.                                                |

## Method Documentation

### `void ApplyConfiguration(string[] args, IConfigurationBuilder configBuilder)`
<!-- METHOD: ApplyConfiguration -->

**Purpose**: This method is intended to apply command-line arguments or other configuration settings to the `IConfigurationBuilder`. In this specific implementation, it has no operational logic.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| args | `string[]` | An array of command-line arguments passed to the application. |
| configBuilder | `IConfigurationBuilder` | The builder used to construct the application's configuration. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None explicitly documented.

**Example**:
```csharp
// In a scenario where this plugin might be extended to use args:
// pluginInstance.ApplyConfiguration(new[] { "--config-path", "appsettings.json" }, configurationBuilder);
```

**Notes**:
- This method serves as an extension point for plugins to influence the configuration loading process.
- The current implementation is a no-op, indicating that command-line arguments are not directly processed by this plugin for PostgreSQL configuration.

<!-- END_METHOD: ApplyConfiguration -->

### `void PerformConfigurationRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot initialConfigurationRoot)`
<!-- METHOD: PerformConfigurationRegistrations -->

**Purpose**: This method is responsible for registering dependencies with the Autofac container, specifically when the PostgreSQL configuration provider is selected.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| containerBuilder | `ContainerBuilder` | The Autofac container builder used to register services. |
| initialConfigurationRoot | `IConfigurationRoot` | The configuration object loaded before finalization, used to determine which configuration providers are active. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None explicitly documented.

**Example**:
```csharp
// Assuming 'containerBuilder' and 'initialConfigurationRoot' are properly initialized:
// pluginInstance.PerformConfigurationRegistrations(containerBuilder, initialConfigurationRoot);
```

**Notes**:
- The method checks if `initialConfigurationRoot.IsConnectionConfigurationProviderSelected("postgreSql")` returns true.
- If true, it registers the `PluginModule` with the `containerBuilder`, which is expected to contain the specific registrations for PostgreSQL configuration services.

<!-- END_METHOD: PerformConfigurationRegistrations -->

### `void PerformFinalRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot finalConfigurationRoot)`
<!-- METHOD: PerformFinalRegistrations -->

**Purpose**: This method is intended for performing dependency injection registrations after all configuration has been loaded and resolved. In this specific implementation, it has no operational logic.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| containerBuilder | `ContainerBuilder` | The Autofac container builder used to register services. |
| finalConfigurationRoot | `IConfigurationRoot` | The complete configuration object after all sources have been loaded. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None explicitly documented.

**Example**:
```csharp
// In a scenario where this plugin might need to register services based on final configuration:
// pluginInstance.PerformFinalRegistrations(containerBuilder, finalConfigurationRoot);
```

**Notes**:
- This method provides a hook for plugins to register services that might depend on the fully resolved configuration.
- The current implementation is a no-op, indicating no final registrations are required by this PostgreSQL configuration plugin.

<!-- END_METHOD: PerformFinalRegistrations -->

## Usage Examples

### Basic Plugin Integration

This example demonstrates how the `Plugin` class would typically be discovered and utilized by the Ed-Fi API Publisher's plugin system.

```csharp
// Assume 'pluginLoader' is an instance responsible for discovering and loading plugins.
// Assume 'containerBuilder' and 'configurationBuilder' are already set up.

// Discover and load plugins
var plugins = pluginLoader.LoadPlugins();

// Iterate through loaded plugins and call their registration methods
foreach (var plugin in plugins)
{
    // Apply initial configuration if needed (e.g., from command line)
    plugin.ApplyConfiguration(args, configurationBuilder);

    // Perform initial registrations based on configuration
    plugin.PerformConfigurationRegistrations(containerBuilder, initialConfigurationRoot);
}

// Build the configuration
var finalConfigurationRoot = configurationBuilder.Build();

// Perform final registrations after configuration is built
foreach (var plugin in plugins)
{
    plugin.PerformFinalRegistrations(containerBuilder, finalConfigurationRoot);
}

// Build the container
var container = containerBuilder.Build();
```

## Relationships

### Depends On

- `[Autofac.ContainerBuilder](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\Plugin.cs)`: Used for registering dependencies within the application's dependency injection container.
- `[Microsoft.Extensions.Configuration.IConfigurationBuilder](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\Plugin.cs)`: Used to build the application's configuration.
- `[Microsoft.Extensions.Configuration.IConfigurationRoot](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\Plugin.cs)`: Represents the application's configuration, used to determine if PostgreSQL is the selected provider.
- `[EdFi.Tools.ApiPublisher.Core.Plugin.IPlugin](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\Plugin.cs)`: The interface that this class implements, defining the contract for API Publisher plugins.
- `[EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql.Modules.PluginModule](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\Plugin.cs)`: A module containing specific dependency registrations for the PostgreSQL configuration store.
- `[EdFi.Tools.ApiPublisher.Core.Configuration.IsConnectionConfigurationProviderSelected](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\Plugin.cs)`: An extension method used to check if a specific configuration provider is selected.

### Used By

- No classes are explicitly documented as using this `Plugin` class directly in the provided context. It is intended to be discovered and invoked by the Ed-Fi API Publisher's plugin loading mechanism.

### See Also

- `[PluginModule](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Aws\Modules\PluginModule.md)`: The module that this plugin registers, containing the core PostgreSQL configuration logic.
- `[IPlugin](docs\src\EdFi.Tools.ApiPublisher.Core\Plugin\IPlugin.md)`: The interface defining the contract for all plugins within the Ed-Fi API Publisher.