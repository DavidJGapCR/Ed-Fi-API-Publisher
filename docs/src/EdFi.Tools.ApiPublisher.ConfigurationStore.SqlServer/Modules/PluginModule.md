# PluginModule

**Purpose**: Registers SQL Server-based implementations of configuration readers and writers with the dependency injection container.
**Architectural Role**: Dependency Injection Module / Configuration
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
*   Configures Autofac to use SQL Server specific implementations for `IChangeVersionProcessedWriter` and `INamedApiConnectionDetailsReader`.
*   Ensures these implementations are registered as singletons.

## TECHNICAL DETAILS

### Dependencies

This module depends on Autofac for its dependency injection capabilities. It also depends on specific implementations from the `EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer` and `EdFi.Tools.ApiPublisher.Connections.Api` projects.

## API REFERENCE

### `Load`
<!-- METHOD: Load -->

**Purpose**: Loads the module into the Autofac container, registering the necessary SQL Server-based services.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | `ContainerBuilder` | The Autofac container builder to register services with. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- No specific exceptions are documented for this method.

**Example**:
```csharp
// This method is called internally by Autofac during container building.
// Direct usage is not typical.
var builder = new ContainerBuilder();
var module = new PluginModule();
module.Load(builder);
```

**Notes**:
- This method is part of the Autofac `Module` base class and is automatically invoked when the module is registered with a `ContainerBuilder`.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

The `PluginModule` is typically used during the bootstrapping phase of the application when the Autofac container is being configured.

```csharp
using Autofac;
using EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer.Modules;

// ... other using statements

var builder = new ContainerBuilder();

// Register other modules and services...

// Register the PluginModule to enable SQL Server configuration store
builder.RegisterModule<PluginModule>();

// Build the container
var container = builder.Build();

// Resolve services from the container
var changeVersionWriter = container.Resolve<IChangeVersionProcessedWriter>();
var connectionReader = container.Resolve<INamedApiConnectionDetailsReader>();

// changeVersionWriter and connectionReader will be instances of
// SqlServerConfigurationChangeVersionProcessedWriter and
// SqlServerConfigurationNamedApiConnectionDetailsReader respectively.
```

## RELATIONSHIPS

### Depends On
- `[ContainerBuilder](https://autofac.org/api/Autofac.ContainerBuilder.html)`: Used to register types within the dependency injection container.
- `[Module](https://autofac.org/api/Autofac.Module.html)`: Base class for Autofac modules.
- `[SqlServerConfigurationChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfigurationChangeVersionProcessedWriter.md)`: The SQL Server implementation for writing processed change versions.
- `[IChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IChangeVersionProcessedWriter.md)`: The interface for writing processed change versions.
- `[SqlServerConfigurationNamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfigurationNamedApiConnectionDetailsReader.md)`: The SQL Server implementation for reading named API connection details.
- `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`: The interface for reading named API connection details.

### Used By
- This module is typically used by the application's main bootstrapping or composition root.

### See Also
- `[SqlServerConfigurationChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfigurationChangeVersionProcessedWriter.md)`
- `[SqlServerConfigurationNamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer\SqlServerConfigurationNamedApiConnectionDetailsReader.md)`
- `[EdFi.Tools.ApiPublisher.Core.Processing.IChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IChangeVersionProcessedWriter.md)`
- `[EdFi.Tools.ApiPublisher.Connections.Api.Configuration.INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`