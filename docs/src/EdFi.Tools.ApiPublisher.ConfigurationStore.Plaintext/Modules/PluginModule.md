# PluginModule

**Purpose**: Configures Autofac's dependency injection container for plaintext-based configuration store components.
**Architectural Role**: Dependency Injection Module / Configuration
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
* Registers implementations for `IChangeVersionProcessedWriter` and `INamedApiConnectionDetailsReader`.
* Configures these registrations to be singletons within the container.

## TECHNICAL DETAILS

### Dependencies

This module relies on Autofac for its dependency injection capabilities and specific interfaces and classes from the `EdFi.Tools.ApiPublisher.Core` and `EdFi.Tools.ApiPublisher.Connections.Api` projects.

### Configuration

This module does not have direct configuration parameters. Its behavior is determined by the types it registers and their default configurations.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `Load(ContainerBuilder builder)` | Loads the module's registrations into the Autofac container. |

## METHOD DOCUMENTATION

### `Load(ContainerBuilder builder)`
<!-- METHOD: Load -->

**Purpose**: Configures the Autofac dependency injection container by registering specific types for plaintext-based operations.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | `ContainerBuilder` | The Autofac container builder to which registrations will be added. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- No specific exceptions are documented for this method, but underlying Autofac operations could potentially throw exceptions.

**Example**:
```csharp
// In an Autofac setup process:
var containerBuilder = new ContainerBuilder();
containerBuilder.RegisterModule<PluginModule>();
// ... other registrations
var container = containerBuilder.Build();
```

**Notes**:
- This method is automatically called by Autofac when the module is loaded.
- It registers `PlaintextChangeVersionProcessedWriter` as an `IChangeVersionProcessedWriter` and `PlainTextJsonFileNamedApiConnectionDetailsReader` as an `INamedApiConnectionDetailsReader`.
- Both registrations are configured as single instances, meaning only one instance of each will be created and reused throughout the application's lifetime.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

This module is typically used within the Autofac container setup of the `EdFi.Tools.ApiPublisher` application. It's responsible for providing the concrete implementations for reading API connection details from plaintext JSON files and for writing processed change versions.

```csharp
// Example of integrating this module into an Autofac container setup
using Autofac;
using EdFi.Tools.ApiPublisher.ConfigurationStore.Plaintext.Modules;

public class ApiPublisherSetup
{
    public IContainer ConfigureContainer()
    {
        var builder = new ContainerBuilder();

        // Register core services and components
        // ...

        // Register the PluginModule to enable plaintext configuration
        builder.RegisterModule<PluginModule>();

        // ... other modules and registrations

        return builder.Build();
    }
}
```

## RELATIONSHIPS

### Depends On
- `[Module](https://autofac.org/api/Autofac.Module.html)`: Base class for Autofac modules.
- `[ContainerBuilder](https://autofac.org/api/Autofac.ContainerBuilder.html)`: Used to register types within the Autofac container.
- `[IChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IChangeVersionProcessedWriter.md)`: Interface for writing processed change versions.
- `[PlaintextChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Plaintext\PlaintextChangeVersionProcessedWriter.md)`: Concrete implementation for writing change versions to plaintext.
- `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`: Interface for reading named API connection details.
- `[PlainTextJsonFileNamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Plaintext\PlainTextJsonFileNamedApiConnectionDetailsReader.md)`: Concrete implementation for reading API connection details from plaintext JSON files.

### Used By
- Autofac container setup processes within the `EdFi.Tools.ApiPublisher` application.

### See Also
- `[PlainTextJsonFileNamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Plaintext\PlainTextJsonFileNamedApiConnectionDetailsReader.md)`
- `[PlaintextChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Plaintext\PlaintextChangeVersionProcessedWriter.md)`