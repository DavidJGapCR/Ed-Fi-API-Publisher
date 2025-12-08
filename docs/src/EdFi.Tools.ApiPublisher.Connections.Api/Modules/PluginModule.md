# PluginModule

**Purpose**: Configures Autofac dependency injection for API connection related components within the plugin system.
**Architectural Role**: Dependency Injection Module / Configuration
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
* Registers types for API connection details.
* Registers configuration builder enhancers.
* Registers a fallback provider for source resource items.

## TECHNICAL DETAILS

### Dependencies

This module relies on Autofac for its dependency injection capabilities. It registers several types that are essential for configuring API connections and processing resources.

### Configuration

This module does not have direct configuration parameters. Its configuration is driven by the types it registers and how those types are subsequently used by the application's dependency injection container.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `Load(ContainerBuilder builder)` | Overrides the base `Module.Load` method to register types with the Autofac container. |

## METHOD DOCUMENTATION

### `Load(ContainerBuilder builder)`
<!-- METHOD: Load -->

**Purpose**: Configures the Autofac dependency injection container by registering types related to API connections and configuration enhancements.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | `ContainerBuilder` | The Autofac container builder to which types will be registered. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- No specific exceptions are documented for this method.

**Example**:
```csharp
// In a typical Autofac setup, this module would be registered like so:
var builder = new ContainerBuilder();
builder.RegisterModule<PluginModule>();
// ... further container configuration
var container = builder.Build();
```

**Notes**:
- This method is the core of the module's functionality, defining how the application's dependency injection container will resolve types related to API connections.
- The registrations are designed to be singleton instances where appropriate (`SingleInstance()`) to ensure efficient resource utilization.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

The `PluginModule` is typically registered with an Autofac `ContainerBuilder` as part of the application's startup process. This allows the application to automatically resolve dependencies for API connection details and configuration enhancements.

```csharp
// Example of registering the PluginModule in an Autofac container
using Autofac;
using EdFi.Tools.ApiPublisher.Connections.Api.Modules;

public class ApplicationStartup
{
    public static IContainer ConfigureContainer()
    {
        var builder = new ContainerBuilder();

        // Register the PluginModule to handle API connection related dependencies
        builder.RegisterModule<PluginModule>();

        // ... other module registrations ...

        return builder.Build();
    }
}
```

## RELATIONSHIPS

### Depends On
- `[Module](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Modules\PluginModule.md)`: Base class for Autofac modules.
- `[ContainerBuilder](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Modules\PluginModule.md)`: Autofac class used for building the dependency injection container.
- `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: Represents the details of an API connection.
- `[INamedConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\INamedConnectionDetails.md)`: Interface for named connection details.
- `[Plugin.ApiConnectionType](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Modules\PluginModule.md)`: A constant defining the name for API connection types.
- `[EdFiApiConnectionsConfigurationBuilderEnhancer](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\Enhancers\EdFiApiConnectionsConfigurationBuilderEnhancer.md)`: Enhances the API connections configuration.
- `[IConfigurationBuilderEnhancer](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\Enhancers\IConfigurationBuilderEnhancer.md)`: Interface for configuration builder enhancers.
- `[FallbackSourceResourceItemProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\DependencyResolution\FallbackSourceResourceItemProvider.md)`: Provides a fallback mechanism for source resource items.
- `[ISourceResourceItemProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\DependencyResolution\ISourceResourceItemProvider.md)`: Interface for providing source resource items.

### Used By
- (No direct dependents identified in the provided context. This module is typically used during application bootstrapping.)

### See Also
- `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`
- `[EdFiApiConnectionsConfigurationBuilderEnhancer](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\Enhancers\EdFiApiConnectionsConfigurationBuilderEnhancer.md)`
- `[FallbackSourceResourceItemProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\DependencyResolution\FallbackSourceResourceItemProvider.md)`