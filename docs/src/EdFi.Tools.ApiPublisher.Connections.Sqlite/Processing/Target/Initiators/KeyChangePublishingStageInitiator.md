# KeyChangePublishingStageInitiator

**Purpose**: Initiates the key change publishing stage by orchestrating the processing of key changes using a streaming resource processor.
**Architectural Role**: Service/Initiator
**Design Patterns**: Dependency Injection, Factory (via `IProcessingBlocksFactory`)
**Key Responsibilities**:
*   Configures and starts the streaming resource processor for key change data.
*   Leverages a factory to create the necessary processing blocks and data messages.
*   Manages the initiation of a specific publishing stage within the overall processing pipeline.

## TECHNICAL DETAILS

### Dependencies

*   `IStreamingResourceProcessor`: Responsible for the core streaming and processing logic.
*   `IProcessingBlocksFactory<KeyChangesJsonMessage>`: A factory responsible for creating the processing blocks and messages specific to `KeyChangesJsonMessage`.

### Thread Safety

The class itself is thread-safe as it does not maintain any mutable state that is shared across method calls. The thread safety of the underlying `IStreamingResourceProcessor` and `IProcessingBlocksFactory` implementations is assumed.

## API REFERENCE

### `Start` Method Summary

| Method Name | Description |
|---|---|
| `Start` | Starts the key change publishing stage and returns a dictionary of streaming pages items. |

## METHOD DOCUMENTATION

### `Start`
<!-- METHOD: Start -->

**Purpose**: Initiates the streaming resource processor to begin processing key changes. This method is the entry point for the key change publishing stage.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `processingContext` | `ProcessingContext` | Provides context for the processing operation, including configuration and state. |
| `cancellationToken` | `CancellationToken` | A token to signal cancellation of the operation. |

**Returns**: `IDictionary<string, StreamingPagesItem>` - A dictionary where keys are resource names and values are `StreamingPagesItem` objects representing the streaming pages for each resource.

**Throws**:
- `OperationCanceledException`: If the `cancellationToken` is signaled before the operation completes.

**Example**:
```csharp
// Assuming you have an instance of KeyChangePublishingStageInitiator and necessary context
var initiator = new KeyChangePublishingStageInitiator(streamingResourceProcessor, processingBlocksFactory);
var cancellationTokenSource = new CancellationTokenSource();
var processingContext = new ProcessingContext(/* ... */);

try
{
    var streamingPages = initiator.Start(processingContext, cancellationTokenSource.Token);
    // Process streamingPages...
}
catch (OperationCanceledException)
{
    Console.WriteLine("Key change publishing was cancelled.");
}
```

**Notes**:
- This method delegates the core processing logic to the injected `IStreamingResourceProcessor`.
- It utilizes the `_processingBlocksFactory` to obtain the necessary components for processing `KeyChangesJsonMessage`.

<!-- END_METHOD: Start -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to instantiate `KeyChangePublishingStageInitiator` and call its `Start` method.

```csharp
// Assume these dependencies are resolved via a DI container or manually
var streamingResourceProcessor = new SomeStreamingResourceProcessor(); // Replace with actual implementation
var processingBlocksFactory = new SomeProcessingBlocksFactory<KeyChangesJsonMessage>(); // Replace with actual implementation

var keyChangeInitiator = new KeyChangePublishingStageInitiator(
    streamingResourceProcessor,
    processingBlocksFactory);

var cancellationTokenSource = new CancellationTokenSource();
var processingContext = new ProcessingContext(
    // Populate with necessary configuration and state
    new ConnectionConfiguration { /* ... */ },
    new ApiPublisherConfiguration { /* ... */ },
    new ResourceLoadConfiguration { /* ... */ },
    new EdFiApiConnection { /* ... */ },
    new SqliteConnectionConfiguration { /* ... */ }
);

try
{
    var streamingPages = keyChangeInitiator.Start(processingContext, cancellationTokenSource.Token);

    Console.WriteLine($"Started key change publishing for {streamingPages.Count} resources.");

    // In a real scenario, you would iterate through streamingPages and process them.
    // For example:
    // foreach (var kvp in streamingPages)
    // {
    //     Console.WriteLine($"Resource: {kvp.Key}, Pages: {kvp.Value.Pages.Count}");
    // }
}
catch (OperationCanceledException)
{
    Console.WriteLine("Key change publishing was cancelled.");
}
catch (Exception ex)
{
    Console.WriteLine($"An error occurred during key change publishing: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On

*   `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`: This class implements the interface, defining its role as a stage initiator.
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: Used to create processing blocks and messages specific to `KeyChangesJsonMessage`.
*   `[KeyChangesJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: The type of message processed by the factory and the streaming processor for this stage.
*   `[IStreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: The core component responsible for executing the streaming and processing logic.
*   `[ProcessingContext](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ProcessingContext.md)`: Provides essential context for the processing operation.
*   `[CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken)`: Used for cooperative cancellation of the publishing process.
*   `[StreamingPagesItem](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingPagesItem.md)`: The type of items returned by the `Start` method, representing streaming pages for resources.

### Used By

*   This class is typically instantiated and called by a higher-level orchestrator or pipeline manager within the Ed-Fi API Publisher's processing framework.

### See Also

*   `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`: Interface defining the contract for publishing stage initiators.
*   `[IStreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: The underlying processor that handles the streaming and processing of data.
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: Factory for creating processing components.