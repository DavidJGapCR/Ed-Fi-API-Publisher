## File: UpsertPublishingStageInitiator.cs

### 1. OVERVIEW
- **Purpose**: Initiates the upsert publishing stage by orchestrating the streaming and processing of data.
- **Architectural Role**: Controller/Service
- **Key Responsibilities**:
    - Delegates the initiation of streaming resource processing.
    - Utilizes a factory to create processing blocks and data messages.
- **Design Patterns**: Factory Method (implicitly via `_processingBlocksFactory`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IStreamingResourceProcessor`, `IProcessingBlocksFactory<PostItemMessage>`
- **Error Handling**: Not explicitly detailed in the provided code.
- **Performance**: Relies on `IStreamingResourceProcessor` for performance characteristics.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `Start` | Starts the publishing stage by processing streaming resources. |

### 4. MAIN METHODS
- **`Start(ProcessingContext processingContext, CancellationToken cancellationToken)`**
    - **Purpose**: Initiates the streaming and processing of resources for the upsert stage.
    - **Key Parameters**:
        - `processingContext`: Provides context for the processing operation.
        - `cancellationToken`: Signals cancellation of the operation.
    - **Returns**: A dictionary mapping resource names to their streaming page items.

### 5. RELATIONSHIPS
- **Depends On**:
    - [`PostItemMessage`](../Messages/PostItemMessage.md)
    - [`Connections`](../../../../EdFi.Tools.ApiPublisher.Core/Configuration/ConnectionConfiguration.md)
    - [`StreamingPagesItem`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingPagesItem.md)
    - [`IProcessingBlocksFactory`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/IProcessingBlocksFactory.md)
    - [`Version`](../../../../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md)
    - [`IPublishingStageInitiator`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/IPublishingStageInitiator.md)
    - [`IStreamingResourceProcessor`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md)
- **Used By**: Not explicitly detailed in the provided code.

## File: KeyChangePublishingStageInitiator.cs

### 1. OVERVIEW
- **Purpose**: Initiates the key change publishing stage by processing items for key changes.
- **Architectural Role**: Controller/Service
- **Key Responsibilities**:
    - Orchestrates the processing of items for key change detection.
    - Integrates with the streaming resource processor to manage the publishing flow.
- **Design Patterns**: Factory Pattern (via `IProcessingBlocksFactory`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IStreamingResourceProcessor`, `IProcessingBlocksFactory<GetItemForKeyChangeMessage>`
- **Error Handling**: Not explicitly detailed in the provided code.
- **Performance**: Relies on `IStreamingResourceProcessor` for efficient, streaming-based processing.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `Start` | Initiates the key change publishing stage. |

### 4. MAIN METHODS
- **`Start`**
    - **Signature**: `Start(ProcessingContext processingContext, CancellationToken cancellationToken)`
    - **Purpose**: Starts the streaming resource processing for key change detection.
    - **Key Parameters**:
        - `processingContext`: Provides context for the processing operation.
        - `cancellationToken`: Signals when to cancel the operation.
    - **Returns**: `IDictionary<string, StreamingPagesItem>` - A dictionary of streaming pages items.

### 5. RELATIONSHIPS
- **Depends On**:
    - `GetItemForKeyChangeMessage`
    - `StreamingPagesItem`
    - `IProcessingBlocksFactory`
    - `IPublishingStageInitiator`
    - `IStreamingResourceProcessor`
- **Used By**: Not explicitly detailed in the provided code.

## File: DeletePublishingStageInitiator.cs

### 1. OVERVIEW
- **Purpose**: Initiates the deletion stage of the publishing process by orchestrating resource processing for items marked for deletion.
- **Architectural Role**: Controller/Service
- **Key Responsibilities**:
    - Creates processing blocks for deletion messages.
    - Delegates the streaming resource processing to `IStreamingResourceProcessor`.
    - Manages the initiation of the deletion publishing stage.
- **Design Patterns**: Factory (for `IProcessingBlocksFactory`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IStreamingResourceProcessor`, `IProcessingBlocksFactory<GetItemForDeletionMessage>`
- **Error Handling**: Not explicitly detailed in the provided code.
- **Performance**: Relies on `IStreamingResourceProcessor` for efficient streaming and processing.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `Start` | Starts the deletion publishing stage, processing items for deletion. |

### 4. MAIN METHODS
- **`Start`**
    - **Signature**: `IDictionary<string, StreamingPagesItem> Start(ProcessingContext processingContext, CancellationToken cancellationToken)`
    - **Purpose**: Initiates the processing of resources intended for deletion.
    - **Key Parameters**:
        - `processingContext`: Contextual information for the processing operation.
        - `cancellationToken`: Token to signal cancellation.
    - **Returns**: A dictionary of `StreamingPagesItem` representing the processed resources.

### 5. RELATIONSHIPS
- **Depends On**: `IStreamingResourceProcessor`, `IProcessingBlocksFactory<GetItemForDeletionMessage>`, `GetItemForDeletionMessage`, `StreamingPagesItem`, `IPublishingStageInitiator`, `ProcessingContext`
- **Used By**: Not specified in the provided context.