# UpsertPublishingStageInitiator

**Purpose**: Initiates the publishing stage for upsert operations, orchestrating the processing of data through defined blocks.
**Architectural Role**: Service/Initiator
**Design Patterns**: Dependency Injection, Factory (via `IProcessingBlocksFactory`)
**Key Responsibilities**:
*   Configures and starts the streaming resource processing pipeline for upsert operations.
*   Leverages a factory to create the necessary processing blocks and data messages.
*   Delegates the core processing logic to an `IStreamingResourceProcessor`.

## TECHNICAL DETAILS

### Dependencies

This class relies on the following external components to perform its function:

*   `IStreamingResourceProcessor`: Responsible for the actual execution of the streaming resource processing pipeline.
*   `IProcessingBlocksFactory<UpsertsJsonMessage>`: A factory responsible for creating the processing blocks and generating data messages specific to the `UpsertsJsonMessage` type.

### Thread Safety

The `UpsertPublishingStageInitiator` itself is thread-safe as it does not maintain any mutable state that is shared across method calls. Its thread safety is dependent on the thread safety of its injected dependencies, `IStreamingResourceProcessor` and `IProcessingBlocksFactory<UpsertsJsonMessage>`.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `Start` | Starts the publishing stage for upsert operations. |

## METHOD DOCUMENTATION

### `Start`
<!-- METHOD: Start -->

**Purpose**: Initiates the streaming resource processing pipeline for upsert operations, returning a dictionary of `StreamingPagesItem` representing the initial state of the processing.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `processingContext` | `ProcessingContext` | Provides context for the processing operation, including configuration and state. |
| `cancellationToken` | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `IDictionary<string, StreamingPagesItem>` - A dictionary where keys are resource names and values are `StreamingPagesItem` objects representing the initial state of each resource's processing.

**Throws**:
- `OperationCanceledException`: If the `cancellationToken` is signaled before the operation completes.

**Example**:
```csharp
// Assuming 'processor' is an instance of UpsertPublishingStageInitiator
// and 'context' and 'cancellationToken' are properly initialized.
var streamingPages = processor.Start(context, cancellationToken);
```

**Notes**:
- This method delegates the core processing initiation to the injected `_streamingResourceProcessor`.
- It uses the `_processingBlocksFactory` to obtain the necessary delegates for creating processing blocks and data messages.

<!-- END_METHOD: Start -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to instantiate and use the `UpsertPublishingStageInitiator`. It assumes that the dependencies (`IStreamingResourceProcessor` and `IProcessingBlocksFactory<UpsertsJsonMessage>`) are provided via a dependency injection container.

```csharp
// Assume these are resolved from a DI container
var streamingResourceProcessor = serviceProvider.GetService<IStreamingResourceProcessor>();
var upsertProcessingBlocksFactory = serviceProvider.GetService<IProcessingBlocksFactory<UpsertsJsonMessage>>();

// Instantiate the initiator
var upsertInitiator = new UpsertPublishingStageInitiator(streamingResourceProcessor, upsertProcessingBlocksFactory);

// Prepare context and cancellation token
var processingContext = new ProcessingContext(/* ... */);
var cancellationToken = new CancellationTokenSource().Token;

// Start the publishing stage
var streamingPages = upsertInitiator.Start(processingContext, cancellationToken);

// streamingPages now contains the initial state for each resource to be processed.
```

## RELATIONSHIPS

### Depends On

*   `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`: This class implements the interface, defining its role in the publishing stage orchestration.
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: Used to create the processing blocks and data messages required for the upsert stage.
*   `[IStreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: The core component responsible for executing the streaming resource processing.
*   `[UpsertsJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: The specific message type handled by this stage's processing blocks.
*   `[StreamingPagesItem](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingPagesItem.md)`: The type of items returned by the `Start` method, representing the state of streaming pages.
*   `[ProcessingContext](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ProcessingContext.md)`: Provides essential context for the processing operation.

### Used By

*   (No direct dependents identified in the provided context. This class is likely used by a higher-level orchestrator or pipeline manager.)

### See Also

*   `[IStreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: For details on the streaming processing execution.
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: For understanding how processing blocks are created.