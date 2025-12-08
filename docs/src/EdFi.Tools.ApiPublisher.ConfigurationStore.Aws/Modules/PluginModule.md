# PluginModule

**Purpose**: Registers AWS-specific implementations of interfaces for managing API connection details and tracking processed change versions within the Autofac dependency injection container.
**Architectural Role**: Dependency Injection Module / Configuration
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
* Configures Autofac to resolve AWS-specific implementations for `INamedApiConnectionDetailsReader` and `IChangeVersionProcessedWriter`.
* Ensures single-instance registration for these services, promoting efficient resource utilization.

## TECHNICAL DETAILS

### Dependencies

This module depends on the following types to register them with the dependency injection container:

*   `Autofac.Module`: The base class for Autofac modules.
*   `EdFi.Tools.ApiPublisher.Connections.Api.Configuration.INamedApiConnectionDetailsReader`: Interface for reading named API connection details.
*   `EdFi.Tools.ApiPublisher.Core.Processing.IChangeVersionProcessedWriter`: Interface for writing processed change versions.
*   `EdFi.Tools.ApiPublisher.ConfigurationStore.Aws.AwsSystemManagerNamedApiConnectionDetailsReader`: Concrete implementation for reading connection details from AWS Systems Manager.
*   `EdFi.Tools.ApiPublisher.ConfigurationStore.Aws.AwsSystemManagerChangeVersionProcessedWriter`: Concrete implementation for writing processed change versions to AWS Systems Manager.

## API REFERENCE

### `Load`
<!-- METHOD: Load -->

**Purpose**: Overrides the base `Module.Load` method to register types with the `ContainerBuilder`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | `ContainerBuilder` | The Autofac container builder to register types with. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- None explicitly documented.

**Example**:
```csharp
// This method is called by Autofac during container building.
// Direct usage is not typical.
```

**Notes**:
- This method is the core of the module's functionality, defining how dependencies are wired up.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

The `PluginModule` is designed to be automatically discovered and used by Autofac during the application's bootstrapping phase. It is typically registered as part of a larger Autofac module composition.

```csharp
// Example of how this module might be included in an Autofac container builder
var builder = new ContainerBuilder();

// ... other registrations ...

builder.RegisterModule<PluginModule>(); // Registers the AWS-specific implementations

// ... build the container ...
var container = builder.Build();
```

## RELATIONSHIPS

### Depends On
* `Autofac.Module`: Base class for Autofac modules.
* `EdFi.Tools.ApiPublisher.Connections.Api.Configuration.INamedApiConnectionDetailsReader`: Interface for reading API connection details.
* `EdFi.Tools.ApiPublisher.Core.Processing.IChangeVersionProcessedWriter`: Interface for writing processed change versions.
* `EdFi.Tools.ApiPublisher.ConfigurationStore.Aws.AwsSystemManagerChangeVersionProcessedWriter`: AWS-specific implementation for `IChangeVersionProcessedWriter`.
* `EdFi.Tools.ApiPublisher.ConfigurationStore.Aws.AwsSystemManagerNamedApiConnectionDetailsReader`: AWS-specific implementation for `INamedApiConnectionDetailsReader`.

### Used By
* `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`
* `[IChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IChangeVersionProcessedWriter.md)`
* `[INamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\INamedApiConnectionDetailsReader.md)`
* `[AwsSystemManagerChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Aws\AwsSystemManagerChangeVersionProcessedWriter.md)`
* `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`
* `[AwsSystemManagerNamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Aws\AwsSystemManagerNamedApiConnectionDetailsReader.md)`
* `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`

### See Also
* `[AwsSystemManagerChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Aws\AwsSystemManagerChangeVersionProcessedWriter.md)`
* `[AwsSystemManagerNamedApiConnectionDetailsReader](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Aws\AwsSystemManagerNamedApiConnectionDetailsReader.md)`