## File: DeletePublishingStageInitiator.cs

### 1. OVERVIEW
- **Purpose**: Initiates the processing of delete operations for a publishing stage.
- **Architectural Role**: Initiator/Orchestrator
- **Key Responsibilities**:
    - Creates processing blocks for delete messages.
    - Creates data messages for processing.
    - Delegates the streaming resource processing.
- **Design Patterns**: Factory (for `IProcessingBlocksFactory`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IStreamingResourceProcessor`, `IProcessingBlocksFactory<DeletesJsonMessage>`
- **Error Handling**: Relies on the underlying `IStreamingResourceProcessor` for error handling.
- **Performance**: Performance is dependent on the efficiency of the `IStreamingResourceProcessor` and the processing blocks.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `Start` | Starts the delete publishing stage processing. |

### 4. MAIN METHODS
- **`Start`**
    - **Signature**: `IDictionary<string, StreamingPagesItem> Start(ProcessingContext processingContext, CancellationToken cancellationToken)`
    - **Purpose**: Initiates the streaming resource processing for delete operations.
    - **Key Parameters**:
        - `processingContext`: Contextual information for the processing.
        - `cancellationToken`: Token to signal cancellation.
    - **Returns**: A dictionary of streaming pages items.

### 5. RELATIONSHIPS
- **Depends On**: [`IStreamingResourceProcessor`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md), [`IProcessingBlocksFactory`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/IProcessingBlocksFactory.md), [`DeletesJsonMessage`](../Messages/ResourceJsonMessage.md), [`IPublishingStageInitiator`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/IPublishingStageInitiator.md), [`ProcessingContext`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/ProcessingContext.md), [`StreamingPagesItem`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingPagesItem.md)
- **Used By**: (Not specified in provided context)

## File: KeyChangePublishingStageInitiator.cs

### 1. OVERVIEW
- **Purpose**: Initiates the key change publishing stage by orchestrating the processing of key change data.
- **Architectural Role**: Controller/Service
- **Key Responsibilities**:
    - Creates processing blocks for key change messages.
    - Delegates the streaming and processing of data to `IStreamingResourceProcessor`.
- **Design Patterns**: Factory (for `IProcessingBlocksFactory`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IStreamingResourceProcessor`, `IProcessingBlocksFactory<KeyChangesJsonMessage>`
- **Error Handling**: Relies on the underlying `IStreamingResourceProcessor` for error handling during processing.
- **Performance**: Performance is dependent on the efficiency of `IStreamingResourceProcessor` and the processing blocks.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| Start | Starts the key change publishing stage and returns a dictionary of streaming pages. |

### 4. MAIN METHODS
- **Signature**: `Start(ProcessingContext processingContext, CancellationToken cancellationToken)`
- **Purpose**: Initiates the streaming and processing of key change data.
- **Key Parameters**:
    - `processingContext`: Provides context for the processing operation.
    - `cancellationToken`: Used to signal cancellation of the operation.
- **Returns**: `IDictionary<string, StreamingPagesItem>` - A dictionary mapping resource names to their streaming page information.

### 5. RELATIONSHIPS
- **Depends On**: [`IProcessingBlocksFactory`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/IProcessingBlocksFactory.md), [`IStreamingResourceProcessor`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/IStreamingResourceProcessor.md), [`KeyChangesJsonMessage`](../Messages/ResourceJsonMessage.md), [`IPublishingStageInitiator`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/IPublishingStageInitiator.md), [`StreamingPagesItem`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingPagesItem.md)
- **Used By**: None explicitly defined in the provided code.

## File: UpsertPublishingStageInitiator.cs

### 1. OVERVIEW
- **Purpose**: Initiates the upsert publishing stage by orchestrating the processing of upsert messages.
- **Architectural Role**: Controller/Service
- **Key Responsibilities**:
    - Creates processing blocks for upsert messages.
    - Delegates the streaming and processing of resources to `IStreamingResourceProcessor`.
- **Design Patterns**: Factory Method (implicitly via `IProcessingBlocksFactory`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IStreamingResourceProcessor`, `IProcessingBlocksFactory<UpsertsJsonMessage>`
- **Error Handling**: Not explicitly detailed in the provided code.
- **Performance**: Relies on `IStreamingResourceProcessor` for efficient streaming and processing.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| Start | Starts the upsert publishing stage. |

### 4. MAIN METHODS
- **Signature**: `Start(ProcessingContext processingContext, CancellationToken cancellationToken)`
- **Purpose**: Initiates the streaming and processing of upsert messages for the publishing stage.
- **Key Parameters**:
    - `processingContext`: Contextual information for the processing operation.
    - `cancellationToken`: Token to signal cancellation of the operation.
- **Returns**: A dictionary mapping streaming page items to their processing details.

### 5. RELATIONSHIPS
- **Depends On**: [`IProcessingBlocksFactory`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/IProcessingBlocksFactory.md), [`IStreamingResourceProcessor`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md), [`UpsertsJsonMessage`](../Messages/ResourceJsonMessage.md), [`ProcessingContext`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/ProcessingContext.md), [`CancellationToken`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/CancellationToken.md), [`IDictionary`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/IDictionary.md), [`StreamingPagesItem`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingPagesItem.md)
- **Used By**: Not explicitly detailed in the provided code.