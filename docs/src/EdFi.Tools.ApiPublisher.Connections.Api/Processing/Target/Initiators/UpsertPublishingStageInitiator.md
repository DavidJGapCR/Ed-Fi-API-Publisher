# UpsertPublishingStageInitiator

**Purpose**: Initiates the upsert publishing stage by orchestrating the streaming resource processor.
**Architectural Role**: Service/Initiator
**Design Patterns**: Dependency Injection, Factory (via `_processingBlocksFactory`)
**Key Responsibilities**:
*   Constructs and starts the streaming process for upserting resources.
*   Leverages a factory to create necessary processing blocks and data messages.
*   Delegates the core streaming and processing logic to `IStreamingResourceProcessor`.

## TECHNICAL DETAILS

### Dependencies

*   `IStreamingResourceProcessor`: Responsible for managing the streaming and processing of resources.
*   `IProcessingBlocksFactory<PostItemMessage>`: A factory responsible for creating the processing blocks and data messages required for the upsert operation.

### Thread Safety

The class itself is thread-safe as it relies on the thread-safety of its dependencies (`IStreamingResourceProcessor` and `IProcessingBlocksFactory`). The `Start` method accepts a `CancellationToken` which should be used by the underlying processing logic to ensure graceful cancellation across threads.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `Start` | Starts the upsert publishing stage, returning a dictionary of streaming pages. |

## METHOD DOCUMENTATION

### `Start`
<!-- METHOD: Start -->

**Purpose**: Starts the upsert publishing stage, orchestrating the streaming of resources and their processing.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `processingContext` | `ProcessingContext` | Provides context for the processing operation, including configuration and state. |
| `cancellationToken` | `CancellationToken` | A token to signal cancellation of the operation. |

**Returns**: `IDictionary<string, StreamingPagesItem>` - A dictionary where keys are resource names and values are `StreamingPagesItem` objects representing the streaming pages for each resource.

**Throws**:
- `OperationCanceledException`: If the operation is cancelled via the `cancellationToken`.

**Example**:
```csharp
// Assuming 'upsertInitiator' is an instance of UpsertPublishingStageInitiator
// and 'context' and 'cancellationToken' are properly initialized.
var streamingPages = upsertInitiator.Start(context, cancellationToken);
```

**Notes**:
- This method delegates the core streaming and processing logic to the injected `_streamingResourceProcessor`.
- It utilizes the `_processingBlocksFactory` to obtain the necessary components for processing `PostItemMessage` types.

<!-- END_METHOD: Start -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to instantiate `UpsertPublishingStageInitiator` and call its `Start` method.

```csharp
// Assume necessary dependencies are resolved via dependency injection
var streamingResourceProcessor = serviceProvider.GetService<IStreamingResourceProcessor>();
var processingBlocksFactory = serviceProvider.GetService<IProcessingBlocksFactory<PostItemMessage>>();

var upsertInitiator = new UpsertPublishingStageInitiator(streamingResourceProcessor, processingBlocksFactory);

// Assume 'processingContext' and 'cancellationToken' are initialized
var streamingPages = upsertInitiator.Start(processingContext, cancellationToken);

// Further processing of streamingPages...
```

## RELATIONSHIPS

### Depends On

*   `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`: Interface implemented by this class.
*   `[IStreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Used to perform the actual streaming and processing.
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: Used to create processing components for `PostItemMessage`.
*   `[PostItemMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Messages\PostItemMessage.md)`: The type of message processed by the factory.
*   `[ProcessingContext](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ProcessingContext.md)`: Contextual information passed to the `Start` method.
*   `[StreamingPagesItem](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingPagesItem.md)`: The type of items returned in the dictionary by the `Start` method.

### Used By

*   (This information is not directly available from the provided code snippet but would typically be found by analyzing other parts of the system that instantiate `UpsertPublishingStageInitiator`.)

### See Also

*   `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`
*   `[IStreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`