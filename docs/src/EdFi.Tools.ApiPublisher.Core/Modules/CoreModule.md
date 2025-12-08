# CoreModule

**Purpose**: Configures the Autofac dependency injection container for core components of the API Publisher.
**Architectural Role**: Dependency Injection Module / Configuration
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
*   Registers core services and their implementations.
*   Configures decorators for enhanced functionality (e.g., metadata collection).
*   Sets up fallback implementations for optional or missing dependencies.

## TECHNICAL DETAILS

### Dependencies

This module relies on various interfaces and concrete types from the `EdFi.Tools.ApiPublisher.Core` namespace to define its dependency injection mappings. These include components for processing, versioning, error handling, metadata collection, and resource management.

## API REFERENCE

### `Load`
<!-- METHOD: Load -->

**Purpose**: Overrides the base `Module.Load` method to register components with the `ContainerBuilder`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | ContainerBuilder | The Autofac container builder to register types with. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- `Exception`: Potentially any exception thrown by Autofac during registration.

**Example**:
```csharp
// This method is called internally by Autofac during container building.
// Example of how it might be invoked in a larger application context:
// var containerBuilder = new ContainerBuilder();
// containerBuilder.RegisterModule<CoreModule>();
// var container = containerBuilder.Build();
```

**Notes**:
- This method is the primary entry point for configuring the dependency injection container for this module.
- It registers both concrete types and interfaces, often using single-instance lifetimes.
- Decorator registrations are used to wrap existing services with additional behavior.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

The `CoreModule` is typically registered with an Autofac `ContainerBuilder` as part of the application's startup process.

```csharp
using Autofac;
using EdFi.Tools.ApiPublisher.Core.Modules;

// ...

var containerBuilder = new ContainerBuilder();

// Register other modules and components...

// Register the CoreModule to configure core services
containerBuilder.RegisterModule<CoreModule>();

// Build the container
var container = containerBuilder.Build();

// Resolve services from the container
var changeProcessor = container.Resolve<ChangeProcessor>();
// ...
```

## RELATIONSHIPS

### Depends On
- `[Autofac.Module](https://autofac.org/api/Autofac.Module)`: Base class for Autofac modules.
- `[Autofac.ContainerBuilder](https://autofac.org/api/Autofac.ContainerBuilder)`: Used for registering types and configurations.
- `[EdFi.Tools.ApiPublisher.Core.Counting.ISourceTotalCountProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Counting\ISourceTotalCountProvider.md)`: Interface for providing total resource counts.
- `[EdFi.Tools.ApiPublisher.Core.Dependencies.FallbackGraphMLDependencyMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Dependencies\FallbackGraphMLDependencyMetadataProvider.md)`: Fallback provider for GraphML dependency metadata.
- `[EdFi.Tools.ApiPublisher.Core.Dependencies.IResourceDependencyProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Dependencies\IResourceDependencyProvider.md)`: Interface for providing resource dependency information.
- `[EdFi.Tools.ApiPublisher.Core.Dependencies.ResourceDependencyProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Dependencies\ResourceDependencyProvider.md)`: Concrete implementation for providing resource dependencies.
- `[EdFi.Tools.ApiPublisher.Core.Isolation.FallbackSourceIsolationApplicator](docs\src\EdFi.Tools.ApiPublisher.Core\Isolation\FallbackSourceIsolationApplicator.md)`: Fallback applicator for source isolation.
- `[EdFi.Tools.ApiPublisher.Core.Isolation.ISourceIsolationApplicator](docs\src\EdFi.Tools.ApiPublisher.Core\Isolation\ISourceIsolationApplicator.md)`: Interface for applying source isolation.
- `[EdFi.Tools.ApiPublisher.Core.Metadata.CurrentChangeVersionCollector](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\CurrentChangeVersionCollector.md)`: Decorator for collecting current change versions.
- `[EdFi.Tools.ApiPublisher.Core.Metadata.IPublishingOperationMetadataCollector](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\IPublishingOperationMetadataCollector.md)`: Interface for collecting publishing operation metadata.
- `[EdFi.Tools.ApiPublisher.Core.Metadata.PublishingOperationMetadataCollector](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\PublishingOperationMetadataCollector.md)`: Concrete implementation for collecting publishing operation metadata.
- `[EdFi.Tools.ApiPublisher.Core.Metadata.ResourceItemCountCollector](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\ResourceItemCountCollector.md)`: Decorator for collecting resource item counts.
- `[EdFi.Tools.ApiPublisher.Core.Processing.ChangeProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeProcessor.md)`: The main processor for handling changes.
- `[EdFi.Tools.ApiPublisher.Core.Processing.Blocks.PublishErrorsBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\PublishErrorsBlocksFactory.md)`: Factory for creating blocks to publish errors.
- `[EdFi.Tools.ApiPublisher.Core.Processing.Blocks.StreamResourceBlockFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\StreamResourceBlockFactory.md)`: Factory for creating blocks to stream resources.
- `[EdFi.Tools.ApiPublisher.Core.Processing.Blocks.StreamResourcePagesBlockFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\StreamResourcePagesBlockFactory.md)`: Factory for creating blocks to stream resource pages.
- `[EdFi.Tools.ApiPublisher.Core.Processing.IErrorPublisher](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IErrorPublisher.md)`: Interface for publishing errors.
- `[EdFi.Tools.ApiPublisher.Core.Processing.SerilogErrorPublisher](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\SerilogErrorPublisher.md)`: Concrete implementation for publishing errors using Serilog.
- `[EdFi.Tools.ApiPublisher.Core.Versioning.EdFiVersionsChecker](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\EdFiVersionsChecker.md)`: Concrete implementation for checking Ed-Fi API versions.
- `[EdFi.Tools.ApiPublisher.Core.Versioning.EdFiVersionsChecker](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\EdFiVersionsChecker.md)`: Concrete implementation for checking Ed-Fi API versions.
- `[EdFi.Tools.ApiPublisher.Core.Versioning.FallbackSourceEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\FallbackSourceEdFiApiVersionMetadataProvider.md)`: Fallback provider for source Ed-Fi API version metadata.
- `[EdFi.Tools.ApiPublisher.Core.Versioning.FallbackTargetEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\FallbackTargetEdFiApiVersionMetadataProvider.md)`: Fallback provider for target Ed-Fi API version metadata.
- `[EdFi.Tools.ApiPublisher.Core.Versioning.ISourceCurrentChangeVersionProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceCurrentChangeVersionProvider.md)`: Interface for providing the current change version from the source.
- `[EdFi.Tools.ApiPublisher.Core.Versioning.ISourceEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceEdFiApiVersionMetadataProvider.md)`: Interface for providing Ed-Fi API version metadata from the source.
- `[EdFi.Tools.ApiPublisher.Core.Versioning.ITargetEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ITargetEdFiApiVersionMetadataProvider.md)`: Interface for providing Ed-Fi API version metadata from the target.
- `[EdFi.Tools.ApiPublisher.Core.Versioning.SourceEdFiVersionMetadataCollector](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\SourceEdFiVersionMetadataCollector.md)`: Decorator for collecting source Ed-Fi API version metadata.
- `[EdFi.Tools.ApiPublisher.Core.Versioning.TargetEdFiVersionMetadataCollector](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\TargetEdFiVersionMetadataCollector.md)`: Decorator for collecting target Ed-Fi API version metadata.

### Used By
- `[EdFi.Tools.ApiPublisher.Core.ApiPublisherCoreAssemblyModule](docs\src\EdFi.Tools.ApiPublisher.Core\ApiPublisherCoreAssemblyModule.md)`: This class registers `CoreModule` as part of the overall assembly configuration.

### See Also
- `[Autofac.Module](https://autofac.org/api/Autofac.Module)`: For understanding the base class and module registration patterns.
- Other modules within the `EdFi.Tools.ApiPublisher.Core.Modules` namespace for a complete picture of the application's DI configuration.