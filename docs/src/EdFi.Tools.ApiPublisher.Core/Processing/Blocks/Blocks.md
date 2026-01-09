## File: StreamResourcePagesBlockFactory.cs

### 1. OVERVIEW
- **Purpose**: Factory for creating dataflow blocks that process streamed resource pages.
- **Architectural Role**: Factory
- **Key Responsibilities**:
    - Instantiates `TransformManyBlock` for processing `StreamResourcePageMessage`.
    - Delegates message handling to `IStreamResourcePageMessageHandler`.
    - Configures block parallelism based on `Options`.
- **Design Patterns**: Factory Pattern

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IStreamResourcePageMessageHandler`, `Options`, `ErrorItemMessage`, `StreamResourcePageMessage`, `Serilog`, `Polly.RateLimit.RateLimitRejectedException`.
- **Error Handling**: Catches `RateLimitRejectedException` for logging and re-throws; catches generic `Exception` for logging and re-throws.
- **Performance**: Configurable `MaxDegreeOfParallelism` for `StreamResourcePagesBlock`.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `CreateBlock<TProcessDataMessage>(Options options, ITargetBlock<ErrorItemMessage> errorHandlingBlock)` | Creates and returns a `TransformManyBlock` for processing resource pages. |

### 4. MAIN METHODS
- **Signature**: `TransformManyBlock<StreamResourcePageMessage<TProcessDataMessage>, TProcessDataMessage> CreateBlock<TProcessDataMessage>(Options options, ITargetBlock<ErrorItemMessage> errorHandlingBlock)`
- **Purpose**: Creates a dataflow block to process and potentially split `StreamResourcePageMessage` into individual `TProcessDataMessage` items.
- **Key Parameters**:
    - `options`: Configuration settings for the API publisher.
    - `errorHandlingBlock`: A target block for routing error messages.
- **Returns**: A `TransformManyBlock` configured to handle resource page streaming.

### 5. RELATIONSHIPS
- **Depends On**: [`Options`](../../Configuration/ApiPublisherSettings.md), [`ErrorItemMessage`](../Messages/ErrorItemMessage.md), [`IStreamResourcePageMessageHandler`](../Handlers/IStreamResourcePageMessageHandler.md), [`StreamResourcePageMessage`](../Messages/StreamResourcePageMessage.md)
- **Used By**: [`StreamingResourceProcessor`](../StreamingResourceProcessor.md)

## File: CreateBlocksRequest.cs

### 1. OVERVIEW
- **Purpose**: Encapsulates configuration and dependencies required to create processing blocks for API publishing.
- **Architectural Role**: Configuration/Data Transfer Object
- **Key Responsibilities**:
    - Holds API publishing options.
    - Manages authorization failure handling strategies.
    - Provides access to error handling and JavaScript module factory components.
- **Design Patterns**: None explicitly.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Options`, `AuthorizationFailureHandling`, `ITargetBlock<ErrorItemMessage>`, `Func<string>` (for JavaScript module factory).
- **Error Handling**: Relies on the provided `ErrorHandlingBlock` for error management.
- **Performance**: No specific performance considerations are evident from the class structure.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `CreateBlocksRequest` | Constructor for `CreateBlocksRequest`. |

### 4. MAIN METHODS
- **Signature**: `CreateBlocksRequest(Options options, AuthorizationFailureHandling[] authorizationFailureHandling, ITargetBlock<ErrorItemMessage> errorHandlingBlock, Func<string> javaScriptModuleFactory)`
- **Purpose**: Initializes a new instance of the `CreateBlocksRequest` class with specified configuration.
- **Key Parameters**:
    - `options`: Configuration settings for API publishing.
    - `authorizationFailureHandling`: Array defining how to handle authorization failures.
    - `errorHandlingBlock`: A dataflow block for processing error items.
    - `javaScriptModuleFactory`: A function to create JavaScript modules.
- **Returns**: N/A (Constructor)

### 5. RELATIONSHIPS
- **Depends On**: [`Options`](../../Configuration/ApiPublisherSettings.md), [`AuthorizationFailureHandling`](../../Configuration/ApiPublisherSettings.md), [`ErrorItemMessage`](../Messages/ErrorItemMessage.md)
- **Used By**: Unknown

## File: PublishErrorsBlocksFactory.cs

### 1. OVERVIEW
- **Purpose**: Factory for creating dataflow blocks responsible for publishing API errors.
- **Architectural Role**: Factory/Helper
- **Key Responsibilities**:
    - Instantiates and links dataflow blocks for error publishing.
    - Configures batching and completion propagation for error processing.
- **Design Patterns**: Factory Pattern

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IErrorPublisher`, `Options`, `ErrorItemMessage`, `Serilog`
- **Error Handling**: Catches and logs exceptions during error publishing, re-throwing them to propagate.
- **Performance**: Utilizes batching for efficient error publishing.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `CreateBlocks` | Creates and links the dataflow blocks for ingesting and publishing errors. |

### 4. MAIN METHODS
- **Signature**: `ValueTuple<ITargetBlock<ErrorItemMessage>, ActionBlock<ErrorItemMessage[]>> CreateBlocks(Options options)`
- **Purpose**: Creates and returns a pair of dataflow blocks for error ingestion and publishing.
- **Key Parameters**:
    - `options`: Configuration options including batch size for error publishing.
- **Returns**: A tuple containing the ingestion target block and the completion action block.

- **Signature**: `ActionBlock<ErrorItemMessage[]> CreatePublishErrorsBlock(IErrorPublisher errorPublisher)`
- **Purpose**: Creates an `ActionBlock` that publishes batches of errors using the provided `IErrorPublisher`.
- **Key Parameters**:
    - `errorPublisher`: The service responsible for the actual error publishing.
- **Returns**: An `ActionBlock` configured to process and publish error messages.

### 5. RELATIONSHIPS
- **Depends On**: [`IErrorPublisher`](../IErrorPublisher.md), [`Options`](../../Configuration/ApiPublisherSettings.md), [`ErrorItemMessage`](../Messages/ErrorItemMessage.md)
- **Used By**: `StreamingResourceProcessor`

## File: StreamResourceBlockFactory.cs

### 1. OVERVIEW
- **Purpose**: Factory for creating `TransformManyBlock` instances that stream resource pages.
- **Architectural Role**: Factory
- **Key Responsibilities**:
    - Creates dataflow blocks for processing resource streams.
    - Manages dependency resolution for resource streaming.
    - Handles rate limiting and general exceptions during message production.
- **Design Patterns**: Factory Method

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ILogger`, `IStreamResourcePageMessageProducer`, `Options`, `StreamResourceMessage`, `StreamResourcePageMessage<TProcessDataMessage>`, `ErrorItemMessage`.
- **Error Handling**: Catches `RateLimitRejectedException` and general `Exception` types, logging them and re-throwing.
- **Performance**: Utilizes `Task.WhenAll` for dependency management and `SemaphoreSlim.WaitAsync` for slot acquisition, indicating asynchronous and potentially concurrent processing.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `CreateBlock<TProcessDataMessage>` | Creates a `TransformManyBlock` to process and produce `StreamResourcePageMessage` instances. |

### 4. MAIN METHODS
- **Signature**: `TransformManyBlock<StreamResourceMessage, StreamResourcePageMessage<TProcessDataMessage>> CreateBlock<TProcessDataMessage>(Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>> createProcessDataMessages, ITargetBlock<ErrorItemMessage> errorHandlingBlock, Options options, CancellationToken cancellationToken)`
- **Purpose**: Creates a dataflow block that transforms a `StreamResourceMessage` into multiple `StreamResourcePageMessage` instances.
- **Key Parameters**:
    - `createProcessDataMessages`: A function to convert raw page data into processable messages.
    - `errorHandlingBlock`: A target block for handling errors.
    - `options`: Configuration options for the API publisher.
    - `cancellationToken`: Token for cancellation.
- **Returns**: A `TransformManyBlock` for processing stream resource messages.

### 5. RELATIONSHIPS
- **Depends On**: `ILogger`, `IStreamResourcePageMessageProducer`, `StreamResourceMessage`, `StreamResourcePageMessage<TProcessDataMessage>`, `ErrorItemMessage`, `Options`, `CancellationToken`, `RateLimitRejectedException`, `Task`, `Enumerable`, `LogEventLevel`.
- **Used By**: `StreamingResourceProcessor`