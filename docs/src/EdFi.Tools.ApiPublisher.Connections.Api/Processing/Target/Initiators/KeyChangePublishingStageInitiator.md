# KeyChangePublishingStageInitiator

**Purpose**: Initiates the publishing stage for key change data by leveraging a streaming resource processor and a factory for creating processing blocks.
**Architectural Role**: Service / Initiator
**Design Patterns**: Factory (via `IProcessingBlocksFactory`), Dependency Injection
**Key Responsibilities**:
*   Configures and starts the streaming resource processor for key change publishing.
*   Utilizes a factory to create the necessary processing blocks and data messages for the publishing pipeline.
*   Manages the initiation of the data processing flow for key changes.

## TECHNICAL DETAILS

### Dependencies

*   `EdFi.Tools.ApiPublisher.Core.Processing.IPublishingStageInitiator`: This class implements this interface, indicating its role in defining a stage within the overall publishing process.
*   `EdFi.Tools.ApiPublisher.Core.Processing.IProcessingBlocksFactory<GetItemForKeyChangeMessage>`: This factory is responsible for creating the specific processing blocks and messages required for handling key change data.
*   `EdFi.Tools.ApiPublisher.Core.Processing.IStreamingResourceProcessor`: This component orchestrates the streaming and processing of resources, and this class uses it to execute the publishing stage.
*   `EdFi.Tools.ApiPublisher.Connections.Api.Processing.Target.Messages.GetItemForKeyChangeMessage`: This message type is specific to the key change publishing process and is used by the `IProcessingBlocksFactory`.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `Start` | Initiates the key change publishing stage. |

## METHOD DOCUMENTATION

### `Start`
<!-- METHOD: Start -->

**Purpose**: Initiates the key change publishing stage, orchestrating the processing of resources for key changes.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `processingContext` | `ProcessingContext` | Provides context for the processing operation, including configuration and state. |
| `cancellationToken` | `CancellationToken` | A token that can be used to cancel the operation. |

**Returns**: `IDictionary<string, StreamingPagesItem>` - A dictionary where keys are resource names and values are `StreamingPagesItem` objects representing the state of streaming pages for each resource.

**Throws**:
- `OperationCanceledException`: If the operation is canceled via the `cancellationToken`.

**Example**:
```csharp
// Assuming you have instances of IStreamingResourceProcessor, IProcessingBlocksFactory, and ProcessingContext
var initiator = new KeyChangePublishingStageInitiator(streamingResourceProcessor, processingBlocksFactory);
var cancellationToken = new CancellationTokenSource().Token;
var processingContext = new ProcessingContext(/* ... */);

var streamingPages = initiator.Start(processingContext, cancellationToken);
```

**Notes**:
- This method delegates the core processing logic to the `_streamingResourceProcessor`.
- It configures the processor by providing the factory methods for creating processing blocks and data messages relevant to key changes.

<!-- END_METHOD: Start -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to create an instance of `KeyChangePublishingStageInitiator` and call its `Start` method.

```csharp
// Assume these dependencies are resolved via your dependency injection container
var streamingResourceProcessor = serviceProvider.GetService<IStreamingResourceProcessor>();
var processingBlocksFactory = serviceProvider.GetService<IProcessingBlocksFactory<GetItemForKeyChangeMessage>>();

var keyChangeInitiator = new KeyChangePublishingStageInitiator(streamingResourceProcessor, processingBlocksFactory);

var processingContext = new ProcessingContext(/* ... */); // Populate with necessary context
var cancellationToken = CancellationToken.None; // Or use a CancellationTokenSource

var streamingPages = keyChangeInitiator.Start(processingContext, cancellationToken);

// Process the returned streamingPages dictionary as needed
```

## RELATIONSHIPS

### Depends On
*   `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`: Implemented by this class.
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: Used to create processing blocks and messages.
*   `[IStreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: The core component used to execute the publishing stage.
*   `[GetItemForKeyChangeMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Messages\GetItemForKeyChangeMessage.md)`: The message type handled by the factory for this stage.
*   `[StreamingPagesItem](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingPagesItem.md)`: The type of items returned by the `Start` method, representing streaming page states.

### Used By
*   This class is likely used by a higher-level orchestrator or pipeline manager that manages the sequence of publishing stages.

### See Also
*   `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`: Interface defining the contract for publishing stage initiators.
*   `[IStreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: The component responsible for the actual streaming and processing.
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: The factory pattern used for creating processing components.