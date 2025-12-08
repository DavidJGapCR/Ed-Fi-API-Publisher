# EdFiApiAsSourceModule

**Purpose**: This class is an Autofac module responsible for registering components related to using an Ed-Fi API as a data source within the API Publisher.
**Architectural Role**: Dependency Injection Module / Configuration
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
*   Configures Autofac container to resolve types for interacting with a source Ed-Fi API.
*   Registers various providers for capabilities, versioning, isolation, and resource item retrieval from the source API.
*   Selects and registers the appropriate `IStreamResourcePageMessageProducer` based on configured paging strategies.

## TECHNICAL DETAILS

### Dependencies

This module relies on several external configurations and services to set up the source API interaction.

*   **`ApiPublisherSettings`**: The primary configuration object for the API Publisher, containing settings for connections and options.
*   **`Connections` Section**: A section within the `IConfigurationRoot` that holds connection details for source and target APIs.
*   **`Source` Section**: A sub-section within `Connections` that specifically defines the source API connection parameters.
*   **`ApiConnectionDetails`**: A model representing the connection parameters for an Ed-Fi API.
*   **`PollyRateLimiter<HttpResponseMessage>`**: A rate limiter implementation using Polly for managing API request throttling.

### Configuration

The behavior of this module is influenced by the `ApiPublisherSettings` and its nested `Options`. Specifically:

*   **`options.UseChangeVersionPaging`**: Determines whether to use change version paging or limit/offset paging.
*   **`options.UseReversePaging`**: If `UseChangeVersionPaging` is true, this flag dictates whether to use reverse paging.
*   **`options.BearerTokenRefreshMinutes`**: Configures the bearer token refresh interval for the `EdFiApiClient`.
*   **`options.IgnoreSSLErrors`**: Configures whether to ignore SSL certificate errors for the `EdFiApiClient`.
*   **`options.UseSourceDependencyMetadata`**: Controls whether to register the `EdFiApiGraphMLDependencyMetadataProvider` for source API dependency metadata.

## API REFERENCE

### `Load(ContainerBuilder builder)`
<!-- METHOD: Load -->

**Purpose**: Registers components with the Autofac container for the source Ed-Fi API.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | `ContainerBuilder` | The Autofac container builder to register components with. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- `AutoFac.Core.DependencyResolutionException`: If configuration is missing or invalid, leading to resolution failures.

**Example**:
```csharp
// This method is called by Autofac during container building.
// Direct usage is not typical.
```

**Notes**:
- This method is the core of the Autofac module, defining the dependency graph for source API interactions.
- It dynamically selects message producers based on paging strategy options.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

This module is typically registered with an Autofac `ContainerBuilder` as part of the overall API Publisher application setup.

```csharp
// Assuming 'configuration' is an IConfigurationRoot instance
var builder = new ContainerBuilder();

// Register other modules and services...

// Register the EdFiApiAsSourceModule
builder.RegisterModule(new EdFiApiAsSourceModule(configuration));

// Build the container
var container = builder.Build();

// Resolve services that depend on source API components
var sourceApiClientProvider = container.Resolve<ISourceEdFiApiClientProvider>();
var sourceCapabilities = container.Resolve<ISourceCapabilities>();
```

## RELATIONSHIPS

**Depends On**:
- `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`
- `[ApiPublisherSettings](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`
- `[ApiSourceResourceItemProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\DependencyResolution\ApiSourceResourceItemProvider.md)`
- `[EdFiApiChangeVersionPagingStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Source\MessageProducers\EdFiApiChangeVersionPagingStreamResourcePageMessageProducer.md)`
- `[EdFiApiChangeVersionReversePagingStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Source\MessageProducers\EdFiApiChangeVersionReversePagingStreamResourcePageMessageProducer.md)`
- `[EdFiApiClient](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiClient.md)`
- `[EdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiClientProvider.md)`
- `[EdFiApiGraphMLDependencyMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Dependencies\EdFiApiGraphMLDependencyMetadataProvider.md)`
- `[EdFiApiLimitOffsetPagingStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Source\MessageProducers\EdFiApiLimitOffsetPagingStreamResourcePageMessageProducer.md)`
- `[EdFiApiSourceCapabilities](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Source\Capabilities\EdFiApiSourceCapabilities.md)`
- `[EdFiApiSourceCurrentChangeVersionProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Source\Versioning\EdFiApiSourceCurrentChangeVersionProvider.md)`
- `[EdFiApiSourceIsolationApplicator](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Source\Isolation\EdFiApiSourceIsolationApplicator.md)`
- `[EdFiApiSourceTotalCountProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Source\Counting\EdFiApiSourceTotalCountProvider.md)`
- `[EdFiApiStreamResourcePageMessageHandler](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Source\MessageHandlers\EdFiApiStreamResourcePageMessageHandler.md)`
- `[IGraphMLDependencyMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Dependencies\IGraphMLDependencyMetadataProvider.md)`
- `[IEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\IEdFiApiClientProvider.md)`
- `[IStreamResourcePageMessageHandler](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageHandler.md)`
- `[IStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageProducer.md)`
- `[ISourceCapabilities](docs\src\EdFi.Tools.ApiPublisher.Core\Capabilities\ISourceCapabilities.md)`
- `[ISourceConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ISourceConnectionDetails.md)`
- `[ISourceCurrentChangeVersionProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceCurrentChangeVersionProvider.md)`
- `[ISourceEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ISourceEdFiApiClientProvider.md)`
- `[ISourceIsolationApplicator](docs\src\EdFi.Tools.ApiPublisher.Core\Isolation\ISourceIsolationApplicator.md)`
- `[ISourceResourceItemProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\DependencyResolution\ISourceResourceItemProvider.md)`
- `[ISourceTotalCountProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Counting\ISourceTotalCountProvider.md)`
- `[ISourceEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceEdFiApiVersionMetadataProvider.md)`
- `[PollyRateLimiter](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\PollyRateLimiter.md)`
- `[SourceEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Versioning\SourceEdFiApiVersionMetadataProvider.md)`

**Used By**:
- Autofac container during application startup.

**See Also**:
- `[EdFiApiAsTargetModule](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Modules\EdFiApiAsTargetModule.md)`: For configuring the target API.
- `[ApiPublisherSettings](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: For understanding the overall application configuration.