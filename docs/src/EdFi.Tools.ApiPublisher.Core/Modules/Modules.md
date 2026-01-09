## File: CoreModule.cs

### 1. OVERVIEW
- **Purpose**: Configures Autofac dependency injection for core components of the API publisher.
- **Architectural Role**: Dependency Injection Module
- **Key Responsibilities**: Registers core services, decorators for metadata collection, and block factories.
- **Design Patterns**: Decorator pattern for metadata collection.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: Relies on various interfaces and concrete implementations for processing, metadata, versioning, and error handling.
- **Error Handling**: Utilizes `SerilogErrorPublisher` for error reporting.
- **Performance**: Singletons are used for several registered types, indicating a focus on shared instances for performance.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| Load | Configures the Autofac container by registering types and their dependencies. |

### 4. MAIN METHODS
- **Signature**: `Load(ContainerBuilder builder)`
- **Purpose**: Configures the Autofac dependency injection container for core services.
- **Key Parameters**: `builder` - The `ContainerBuilder` instance to configure.
- **Returns**: `void`

### 5. RELATIONSHIPS
- **Depends On**: [`FallbackSourceEdFiApiVersionMetadataProvider`](../Versioning/FallbackSourceEdFiApiVersionMetadataProvider.md), [`FallbackTargetEdFiApiVersionMetadataProvider`](../Versioning/FallbackTargetEdFiApiVersionMetadataProvider.md), [`IErrorPublisher`](../Processing/IErrorPublisher.md), [`SerilogErrorPublisher`](../Processing/SerilogErrorPublisher.md), [`ChangeProcessor`](../Processing/ChangeProcessor.md), [`IEdFiVersionsChecker`](../Versioning/IEdFiVersionsChecker.md), [`CurrentChangeVersionCollector`](../Metadata/CurrentChangeVersionCollector.md), [`FallbackSourceIsolationApplicator`](../Isolation/FallbackSourceIsolationApplicator.md), [`ISourceTotalCountProvider`](../Counting/ISourceTotalCountProvider.md), [`EdFiVersionsChecker`](../Versioning/EdFiVersionsChecker.md), [`IPublishingOperationMetadataCollector`](../Metadata/IPublishingOperationMetadataCollector.md), [`ISourceEdFiApiVersionMetadataProvider`](../Versioning/ISourceEdFiApiVersionMetadataProvider.md), [`ResourceDependencyProvider`](../Dependencies/ResourceDependencyProvider.md), [`PublishingOperationMetadataCollector`](../Metadata/PublishingOperationMetadataCollector.md), [`IResourceDependencyProvider`](../Dependencies/IResourceDependencyProvider.md), [`ISourceIsolationApplicator`](../Isolation/ISourceIsolationApplicator.md), [`TargetEdFiVersionMetadataCollector`](../Metadata/TargetEdFiVersionMetadataCollector.md), [`ISourceCurrentChangeVersionProvider`](../Versioning/ISourceCurrentChangeVersionProvider.md), [`FallbackGraphMLDependencyMetadataProvider`](../Dependencies/FallbackGraphMLDependencyMetadataProvider.md), [`IGraphMLDependencyMetadataProvider`](../Dependencies/IGraphMLDependencyMetadataProvider.md), [`StreamResourcePagesBlockFactory`](../Processing/Blocks/StreamResourcePagesBlockFactory.md), [`ITargetEdFiApiVersionMetadataProvider`](../Versioning/ITargetEdFiApiVersionMetadataProvider.md), [`ResourceItemCountCollector`](../Metadata/ResourceItemCountCollector.md), [`SourceEdFiVersionMetadataCollector`](../Metadata/SourceEdFiVersionMetadataCollector.md), [`PublishErrorsBlocksFactory`](../Processing/Blocks/PublishErrorsBlocksFactory.md), [`StreamResourceBlockFactory`](../Processing/Blocks/StreamResourceBlockFactory.md)
- **Used By**: None

## File: NodeJsRemediationsModule.cs

### 1. OVERVIEW
- **Purpose**: Configures dependency injection for Node.js remediation services based on application configuration.
- **Architectural Role**: Module
- **Key Responsibilities**:
    - Conditionally registers Node.js services if a remediation script is configured.
    - Configures Node.js service concurrency.
    - Registers a null service if no remediation script is configured.
- **Design Patterns**: Dependency Injection

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Autofac`, `Autofac.Extensions.DependencyInjection`, `EdFi.Tools.ApiPublisher.Core.NodeJs`, `Jering.Javascript.NodeJS`, `Microsoft.Extensions.Configuration`, `Microsoft.Extensions.DependencyInjection`.
- **Error Handling**: If `Options:RemediationsScriptFile` is not configured, a `NullNodeJsService` is used, which will throw exceptions if its methods are called.
- **Performance**: Configures `Concurrency.MultiProcess` for Node.js services to support parallel processing.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `Load(ContainerBuilder builder)` | Loads the module's services into the Autofac container. |

### 4. MAIN METHODS
- **Signature**: `Load(ContainerBuilder builder)`
- **Purpose**: Configures and registers Node.js remediation services within the Autofac container.
- **Key Parameters**:
    - `builder`: The `ContainerBuilder` to populate with services.
- **Returns**: `void`

### 5. RELATIONSHIPS
- **Depends On**: [`NullNodeJsService`](../NodeJs/NullNodeJsService.md), [`Options`](../Configuration/ApiPublisherSettings.md), [`Version`](../Helpers/Version.md), [`using`](../Processing/StreamingResourceProcessor.md)
- **Used By**: None