# DeletePublishingStageInitiator

**Purpose**: Initiates the processing of delete operations for a publishing stage.
**Architectural Role**: Service/Initiator
**Design Patterns**: Dependency Injection, Factory (via `IProcessingBlocksFactory`)
**Key Responsibilities**:
*   Configures and starts the streaming resource processor for delete operations.
*   Leverages a factory to create the necessary processing blocks and data messages for delete operations.
*   Manages the initiation of the delete publishing stage based on provided context and cancellation token.

## TECHNICAL DETAILS

### Dependencies

*   `IStreamingResourceProcessor`: Responsible for orchestrating the streaming and processing of resources.
*   `IProcessingBlocksFactory<DeletesJsonMessage>`: A factory responsible for creating the specific processing blocks and data messages required for handling delete operations.

### Thread Safety

The class itself is thread-safe as it relies on the thread-safety of its injected dependencies (`IStreamingResourceProcessor` and `IProcessingBlocksFactory`). The `Start` method accepts a `CancellationToken`, which is crucial for managing concurrent operations and ensuring graceful cancellation.

## API REFERENCE

### `Start` Method Summary

| Method Signature | Description |
|---|---|
| `IDictionary<string, StreamingPagesItem> Start(ProcessingContext processingContext, CancellationToken cancellationToken)` | Starts the delete publishing stage processing. |

## METHOD DOCUMENTATION

### `Start`
<!-- METHOD: Start -->

**Purpose**: Initiates the streaming and processing of delete operations for the publishing stage. This method delegates the core processing logic to the `IStreamingResourceProcessor`, providing it with the necessary factory methods for creating processing blocks and data messages specific to delete operations.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `processingContext` | `ProcessingContext` | Provides context for the processing operation, including details about the source and target connections, and the resources to be processed. |
| `cancellationToken` | `CancellationToken` | A token that can be used to signal cancellation of the operation. |

**Returns**: `IDictionary<string, StreamingPagesItem>` - A dictionary where keys are resource names and values are `StreamingPagesItem` objects, representing the status and pagination information for each resource's delete processing.

**Throws**:
- `OperationCanceledException`: If the `cancellationToken` is signaled before the operation completes.

**Example**:

```csharp
// Assuming 'processor' is an instance of DeletePublishingStageInitiator
// and 'context' and 'cancellationToken' are properly initialized.
IDictionary<string, StreamingPagesItem> results = processor.Start(context, cancellationToken);
```

**Notes**:
- This method is the entry point for initiating the delete publishing stage.
- It relies heavily on the injected `IStreamingResourceProcessor` to perform the actual work.
- The `_processingBlocksFactory` is used to provide the `IStreamingResourceProcessor` with the correct delegates for creating delete-specific processing components.

<!-- END_METHOD: Start -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to instantiate `DeletePublishingStageInitiator` and call its `Start` method.

```csharp
// Assume necessary dependencies are resolved via a DI container
var streamingResourceProcessor = serviceProvider.GetService<IStreamingResourceProcessor>();
var processingBlocksFactory = serviceProvider.GetService<IProcessingBlocksFactory<DeletesJsonMessage>>();

var deleteInitiator = new DeletePublishingStageInitiator(streamingResourceProcessor, processingBlocksFactory);

// Assume 'processingContext' and 'cancellationToken' are initialized
var results = deleteInitiator.Start(processingContext, cancellationToken);

// Process the results dictionary as needed
foreach (var kvp in results)
{
    Console.WriteLine($"Resource: {kvp.Key}, Status: {kvp.Value.Status}");
}
```

## RELATIONSHIPS

### Depends On

*   `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`: Interface implemented by this class, defining the contract for initiating publishing stages.
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: Used to create the specific processing blocks and messages for delete operations.
*   `[DeletesJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: The message type that the `IProcessingBlocksFactory` is configured to produce for delete operations.
*   `[IStreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: The core component responsible for orchestrating the streaming and processing of resources.
*   `[StreamingPagesItem](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingPagesItem.md)`: Represents the pagination and status information for a resource during processing.

### Used By

*   (This information is not directly available from the provided code snippet but would typically be found by analyzing call sites or dependency graphs.)

### See Also

*   `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`
*   `[IStreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`