# PluginModule

**Purpose**: Registers PostgreSQL-specific implementations of configuration-related interfaces within the Autofac dependency injection container.
**Architectural Role**: Dependency Injection Module / Configuration
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
*   Configures Autofac to resolve `IChangeVersionProcessedWriter` using a PostgreSQL-backed implementation.
*   Configures Autofac to resolve `INamedApiConnectionDetailsReader` using a PostgreSQL-backed implementation.

## TECHNICAL DETAILS

### Dependencies

This module relies on Autofac for its dependency injection capabilities. It registers concrete implementations of interfaces defined in the `EdFi.Tools.ApiPublisher.Core` and `EdFi.Tools.ApiPublisher.Connections.Api` projects.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `Load(ContainerBuilder builder)` | Overrides the base `Module.Load` method to register types with the `ContainerBuilder`. |

## METHOD DOCUMENTATION

### `Load(ContainerBuilder builder)`
<!-- METHOD: Load -->

**Purpose**: Overrides the base `Module.Load` method to register types with the `ContainerBuilder`. This method is called by Autofac during container building to define the object graph.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | `ContainerBuilder` | The Autofac container builder used to register components. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None explicitly documented. Autofac may throw exceptions during container building if registrations are invalid.

**Example**:
```csharp
// This method is called internally by Autofac.
// Developers typically do not call it directly.
var builder = new ContainerBuilder();
var module = new PluginModule();
module.Load(builder);
// The builder now contains the registrations defined in PluginModule.
```

**Notes**:
- This method is the core of the module's functionality, defining how specific interfaces are resolved to their concrete implementations.
- `SingleInstance()` is used for both registrations, ensuring that only one instance of `PostgreSqlConfigurationChangeVersionProcessedWriter` and `PostgreSqlConfigurationNamedApiConnectionDetailsReader` is created and shared throughout the application's lifetime.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

The `PluginModule` is designed to be automatically discovered and loaded by Autofac when building the application's dependency injection container. Developers typically do not instantiate or call methods on this module directly. Instead, it's included in the Autofac configuration setup.

```csharp
// Example of how PluginModule would be integrated into Autofac setup:

// Assume 'containerBuilder' is an initialized Autofac ContainerBuilder
var containerBuilder = new ContainerBuilder();

// Register core components (not shown)
// ...

// Register the PostgreSQL-specific module
containerBuilder.RegisterModule<PluginModule>();

// Build the container
var container = containerBuilder.Build();

// Now, when resolving IChangeVersionProcessedWriter or INamedApiConnectionDetailsReader,
// Autofac will provide the PostgreSQL implementations registered by PluginModule.
var changeVersionWriter = container.Resolve<IChangeVersionProcessedWriter>();
var connectionReader = container.Resolve<INamedApiConnectionDetailsReader>();
```

## RELATIONSHIPS

**Depends On**:
- `Autofac.Module`: Base class for Autofac modules.
- `EdFi.Tools.ApiPublisher.Connections.Api.Configuration.INamedApiConnectionDetailsReader`: Interface for reading API connection details.
- `EdFi.Tools.ApiPublisher.Core.Processing.IChangeVersionProcessedWriter`: Interface for writing processed change versions.
- `EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql.PostgreSqlConfigurationChangeVersionProcessedWriter`: PostgreSQL implementation for `IChangeVersionProcessedWriter`.
- `EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql.PostgreSqlConfigurationNamedApiConnectionDetailsReader`: PostgreSQL implementation for `INamedApiConnectionDetailsReader`.

**Used By**:
- Autofac Container Builder (implicitly during container composition).

**See Also**:
- `[PostgreSqlConfigurationChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\PostgreSqlConfigurationChangeVersionProcessedWriter.md)`
- `[PostgreSqlConfigurationNamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql\PostgreSqlConfigurationNamedApiConnectionDetailsReader.md)`
- `[IChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IChangeVersionProcessedWriter.md)`
- `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`