# EdFiApiAsTargetModule

**Purpose**: Configures Autofac for the Ed-Fi API as a target connection, registering components necessary for publishing data to an Ed-Fi API endpoint.
**Architectural Role**: Dependency Injection Module
**Design Patterns**: Dependency Injection, Factory (implicitly through registration of factories)
**Key Responsibilities**:
*   Registers components for interacting with the Ed-Fi API as a target.
*   Configures API client providers, version metadata providers, and dependency metadata providers.
*   Sets up processing blocks and stage initiators for data publishing operations.

## TECHNICAL DETAILS

### Dependencies

This module relies on several external components for its functionality, primarily managed through Autofac's dependency injection container.

### Configuration

The module reads configuration from `IConfigurationRoot`, specifically looking for:
*   `ApiPublisherSettings`: The root settings object.
*   `ApiPublisherSettings.Options`: General publishing options.
*   `Connections`: Section containing connection details.
*   `Connections.Target`: Specific configuration for the target API connection.

## API REFERENCE

### `Load`
<!-- METHOD: Load -->

**Purpose**: Loads the module's registrations into the provided `ContainerBuilder`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | ContainerBuilder | The Autofac container builder to register components with. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- `Autofac.Core.DependencyResolutionException`: If required dependencies cannot be resolved during container build.

**Example**:
```csharp
// This method is called internally by Autofac during container setup.
// Example of how it might be invoked in a larger application:
// var containerBuilder = new ContainerBuilder();
// containerBuilder.RegisterModule(new EdFiApiAsTargetModule(configurationRoot));
// var container = containerBuilder.Build();
```

**Notes**:
- This method is the core of the Autofac module, defining all registrations.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

This module is typically registered with an Autofac `ContainerBuilder` as part of the application's startup process.

```csharp
// Assuming 'configuration' is an IConfigurationRoot instance
var builder = new ContainerBuilder();
builder.RegisterModule(new EdFiApiAsTargetModule(configuration));

// Further registrations and building the container...
var container = builder.Build();
```

## RELATIONSHIPS

### Depends On
*   `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`: Interface for initiating publishing stages.
*   `[PostResourceProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Blocks\PostResourceProcessingBlocksFactory.md)`: Factory for creating processing blocks for POST operations.
*   `[IEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\IEdFiApiClientProvider.md)`: Interface for providing Ed-Fi API clients.
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Represents API version information.
*   `[ChangeResourceKeyProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Blocks\ChangeResourceKeyProcessingBlocksFactory.md)`: Factory for creating processing blocks for key changes.
*   `[DeletePublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Initiators\DeletePublishingStageInitiator.md)`: Initiator for the delete publishing stage.
*   `[ITargetEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ITargetEdFiApiVersionMetadataProvider.md)`: Interface for providing version metadata for the target API.
*   `[UpsertPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Initiators\UpsertPublishingStageInitiator.md)`: Initiator for the upsert publishing stage.
*   `[KeyChangePublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Initiators\KeyChangePublishingStageInitiator.md)`: Initiator for the key change publishing stage.
*   `[ITargetEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ITargetEdFiApiClientProvider.md)`: Interface for providing the target Ed-Fi API client.
*   `[ApiPublisherSettings](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Settings for the API publisher.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: General options within API publisher settings.
*   `[PollyRateLimiter](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\PollyRateLimiter.md)`: Rate limiter implementation using Polly.
*   `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: Details for an API connection.
*   `[DeleteResourceProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Blocks\DeleteResourceProcessingBlocksFactory.md)`: Factory for creating processing blocks for delete operations.
*   `[EdFiApiClient](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiClient.md)`: Client for interacting with the Ed-Fi API.
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: Interface for factories that create processing blocks.
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Namespace or type related to streaming resource processing.
*   `[GetItemForKeyChangeMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Messages\GetItemForKeyChangeMessage.md)`: Message representing a request to get an item for a key change.
*   `[ITargetConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ITargetConnectionDetails.md)`: Interface for target API connection details.
*   `[PostItemMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Messages\PostItemMessage.md)`: Message representing a request to post an item.
*   `[IGraphMLDependencyMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Dependencies\IGraphMLDependencyMetadataProvider.md)`: Interface for providing dependency metadata from GraphML.
*   `[EdFiApiGraphMLDependencyMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Dependencies\EdFiApiGraphMLDependencyMetadataProvider.md)`: Provider for Ed-Fi API dependency metadata from GraphML.
*   `[EdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiClientProvider.md)`: Provider for Ed-Fi API clients.
*   `[GetItemForDeletionMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Messages\GetItemForDeletionMessage.md)`: Message representing a request to get an item for deletion.
*   `[TargetEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Metadata\Versioning\TargetEdFiApiVersionMetadataProvider.md)`: Provider for Ed-Fi API version metadata for the target.
*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Configuration section for API connections.

### Used By
*   `EdFi.Tools.ApiPublisher.Connections.Api.ApiPublisherConnectionApiExtensions`: Likely used to extend `ApiPublisherConnection` with API target capabilities.
*   `EdFi.Tools.ApiPublisher.Core.DependencyResolution.ApiPublisherContainerBuilderExtensions`: Likely used to register this module within the core container builder.

### See Also
*   `EdFiApiAsSourceModule`: For documentation on configuring the Ed-Fi API as a source.
*   `EdFiApiClient`: For details on the Ed-Fi API client implementation.
*   `PollyRateLimiter`: For information on the rate limiting strategy.