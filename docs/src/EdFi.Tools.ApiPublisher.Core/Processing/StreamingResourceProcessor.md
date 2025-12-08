# StreamingResourceProcessor

**Purpose**: Orchestrates the streaming of resources from a source API, managing dependencies and processing pipelines.
**Architectural Role**: Service
**Design Patterns**: Factory (used via injected factories), Dependency Injection
**Key Responsibilities**:
- Initializes and configures the dataflow pipeline for streaming resources.
- Manages the linking of various TPL Dataflow blocks for resource processing.
- Handles resource dependencies and initiates streaming based on these dependencies.

## TECHNICAL DETAILS

### Dependencies

This class relies on several factories and interfaces to construct and manage its processing pipeline:
- `StreamResourceBlockFactory`: Used to create blocks responsible for fetching and paginating resource data.
- `StreamResourcePagesBlockFactory`: Used to create blocks that process individual pages of resource data.
- `ISourceConnectionDetails`: Provides details about the source API connection, including any resources to exclude.

### Configuration

The behavior of `StreamingResourceProcessor` is influenced by the `ProcessingContext` and `ApiPublisherSettings` passed into its methods. These include:
- `ApiPublisherSettings.StreamingPageSize`: Configures the page size for API requests.
- `ApiPublisherSettings.ChangeWindow`: Defines the time window for change detection.
- `ApiPublisherSettings.AuthorizationFailureHandling`: Specifies how authorization failures should be handled.
- `ApiPublisherSettings.JavaScriptModuleFactory`: Provides a factory for JavaScript modules used in processing.

### Error Handling

Error handling is integrated through the use of `ErrorItemMessage` and the `PublishErrorsIngestionBlock` within the `ProcessingContext`. The pipeline is designed to propagate errors to this central ingestion block. Authorization failures are specifically handled via the `PostAuthorizationFailureRetry` delegate.

### Thread Safety

The class utilizes TPL Dataflow blocks, which are designed for concurrent execution. However, the `StreamingResourceProcessor` itself does not expose methods that directly modify shared mutable state in a way that would require explicit locking, assuming the injected dependencies are thread-safe. The `CancellationTokenSource` is managed internally and passed down to the processing pipeline.

## API REFERENCE

### `Start<TProcessDataMessage>`
<!-- METHOD: Start -->

**Purpose**: Initiates the streaming of resources, setting up the dataflow pipeline and returning a dictionary of streaming page items.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| createProcessingBlocks | `Func<CreateBlocksRequest, (ITargetBlock<TProcessDataMessage>, ISourceBlock<ErrorItemMessage>)>` | A function that creates the core processing blocks for a given resource, returning an input target block and an output source block for errors. |
| createProcessDataMessages | `Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>>` | A function that transforms a `StreamResourcePageMessage` into an enumerable of `TProcessDataMessage` objects. |
| processingContext | `ProcessingContext` | Provides context for the processing, including options, error handling configurations, and dependency information. |
| cancellationToken | `CancellationToken` | A token to signal cancellation of the streaming operation. |

**Returns**: `IDictionary<string, StreamingPagesItem>` - A dictionary where keys are resource keys and values are `StreamingPagesItem` objects containing information about the streaming process for each resource, including its completion block.

**Throws**:
- `OperationCanceledException`: If the `cancellationToken` is signaled before or during the streaming initiation.

**Example**:
```csharp
// Assuming you have instances of the necessary factories and context
var processor = new StreamingResourceProcessor(streamResourceBlockFactory, streamResourcePagesBlockFactory, sourceConnectionDetails);

var streamingPages = processor.Start<MyDataMessage>(
    (request) => CreateMyProcessingBlocks(request), // Your custom block creation logic
    (pageMessage, resourceKey) => TransformPageToDataMessages(pageMessage, resourceKey), // Your custom message transformation logic
    processingContext,
    cancellationToken
);
```

**Notes**:
- This method sets up the entire TPL Dataflow pipeline for all resources defined in `processingContext.DependencyKeysByResourceKey`.
- It links together `StreamResourceBlock`, `StreamResourcePagesBlock`, and the user-provided processing blocks.
- Resources with authorization retry suffixes are identified and their retry actions are stored.
- The method initiates the posting of `StreamResourceMessage` to the respective `StreamResourceBlock`s to begin the streaming process.
- The `cancellationToken` is used to stop the initiation of streaming for any remaining resources if cancellation is requested.

<!-- END_METHOD: Start -->

## USAGE EXAMPLES

### Basic Resource Streaming Initiation

This example demonstrates how to instantiate `StreamingResourceProcessor` and call its `Start` method to begin processing resources. It assumes you have the necessary dependencies (factories, context, cancellation token) already set up.

```csharp
// Assume these are already instantiated and configured
var streamResourceBlockFactory = new StreamResourceBlockFactory();
var streamResourcePagesBlockFactory = new StreamResourcePagesBlockFactory();
var sourceConnectionDetails = new MockSourceConnectionDetails(); // Replace with actual implementation
var processingContext = new ProcessingContext(/* ... configuration ... */);
var cancellationToken = new CancellationTokenSource().Token;

var processor = new StreamingResourceProcessor(
    streamResourceBlockFactory,
    streamResourcePagesBlockFactory,
    sourceConnectionDetails);

// Define your custom logic for creating processing blocks and transforming messages
Func<CreateBlocksRequest, (ITargetBlock<MyCustomDataMessage>, ISourceBlock<ErrorItemMessage>)> createBlocks =
    (request) =>
    {
        // ... logic to create and link your processing blocks ...
        var (inputBlock, outputBlock) = (new TransformBlock<MyCustomDataMessage, MyCustomDataMessage>(m => m), new BufferBlock<ErrorItemMessage>());
        return (inputBlock, outputBlock);
    };

Func<StreamResourcePageMessage<MyCustomDataMessage>, string, IEnumerable<MyCustomDataMessage>> createMessages =
    (pageMessage, resourceKey) =>
    {
        // ... logic to extract MyCustomDataMessage from the page message ...
        return pageMessage.Items.Cast<MyCustomDataMessage>();
    };

// Start the streaming process
var streamingResults = processor.Start(createBlocks, createMessages, processingContext, cancellationToken);

// You can now monitor streamingResults for completion or errors
foreach (var kvp in streamingResults)
{
    Console.WriteLine($"Streaming initiated for resource: {kvp.Key}");
    // You might want to await kvp.Value.CompletionBlock.Completion here to know when a specific resource is done.
}
```

## RELATIONSHIPS

### Depends On
- `[StreamResourceBlockFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\StreamResourceBlockFactory.md)`: Used to create blocks that fetch and paginate resource data.
- `[StreamResourcePagesBlockFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\StreamResourcePagesBlockFactory.md)`: Used to create blocks that process individual pages of resource data.
- `[ISourceConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ISourceConnectionDetails.md)`: Provides connection details for the source API, including resources to exclude.
- `[CreateBlocksRequest](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\CreateBlocksRequest.md)`: A data structure passed to the `createProcessingBlocks` function, containing configuration for the processing pipeline.
- `[ProcessingContext](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ProcessingContext.md)`: Encapsulates all contextual information needed for processing, including API options, error handling, and dependency mappings.
- `[StreamResourceMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourceMessage.md)`: The message type posted to initiate streaming for a specific resource.
- `[StreamResourcePageMessage<TProcessDataMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: The message type passed between streaming and page processing blocks.
- `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Represents an error encountered during processing.
- `[ResourcePathHelper](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\ResourcePathHelper.md)`: Utility for manipulating resource paths.
- `[Conventions](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Conventions.md)`: Defines constants and conventions used within the processing logic.
- `[StreamingPagesItem](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingPagesItem.md)`: Represents the state and completion block for a streamed resource.
- `[ApiPublisherSettings](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Contains the overall configuration for the API publisher.
- `[ChangeWindow](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeWindow.md)`: Represents the time window for change detection.
- `[EdFiApiClient](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiClient.md)`: Represents a client for interacting with the Ed-Fi API (though commented out in the provided code, it's a conceptual dependency).

### Used By
- (No direct dependents identified in the provided code snippet, but likely used by higher-level orchestration classes that initiate the overall publishing process.)

### See Also
- `[StreamResourceBlockFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\StreamResourceBlockFactory.md)`
- `[StreamResourcePagesBlockFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\StreamResourcePagesBlockFactory.md)`
- `[ProcessingContext](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ProcessingContext.md)`