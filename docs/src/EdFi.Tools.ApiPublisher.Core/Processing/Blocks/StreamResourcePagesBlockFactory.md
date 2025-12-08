# StreamResourcePagesBlockFactory

**Purpose**: A factory class responsible for creating `TransformManyBlock` instances that process `StreamResourcePageMessage` objects, delegating the actual handling to an `IStreamResourcePageMessageHandler`.

**Architectural Role**: Factory

**Design Patterns**: Factory, Dependency Injection

**Key Responsibilities**:
*   Instantiate and configure `TransformManyBlock` for streaming resource pages.
*   Integrate with an error handling block for processing failures.
*   Manage parallel execution of resource streaming based on configuration.

## TECHNICAL DETAILS

### Dependencies

*   `IStreamResourcePageMessageHandler`: The core dependency responsible for the actual logic of handling a streamed resource page.
*   `Options`: Used to configure the `MaxDegreeOfParallelism` for the dataflow block.
*   `ITargetBlock<ErrorItemMessage>`: An input target block used for routing error messages.
*   `StreamResourcePageMessage<TProcessDataMessage>`: The input message type for the dataflow block.
*   `TProcessDataMessage`: The output message type from the dataflow block, representing processed data items.
*   `Polly.RateLimit.RateLimitRejectedException`: Handled specifically for rate limiting errors.
*   `Serilog.ILogger`: Used for logging events and errors.

### Error Handling

The factory configures the `TransformManyBlock` to catch `RateLimitRejectedException` and general `Exception` types.
*   `RateLimitRejectedException` is logged as a fatal error, indicating a critical issue with the API rate limits.
*   Other exceptions are logged as errors, providing context about the resource URL and the unhandled exception.
In both cases, the exception is re-thrown to propagate up the dataflow pipeline, allowing for higher-level error handling.

### Performance Considerations

The `MaxDegreeOfParallelism` for the created `TransformManyBlock` is configurable via the `Options` object, allowing tuning of concurrent processing for streaming resource pages.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `CreateBlock<TProcessDataMessage>` | Creates and returns a `TransformManyBlock` configured to process `StreamResourcePageMessage` objects. |

## METHOD DOCUMENTATION

### `CreateBlock<TProcessDataMessage>`
<!-- METHOD: CreateBlock -->

**Purpose**: Creates and returns a `TransformManyBlock` configured to process `StreamResourcePageMessage` objects, delegating the handling to an injected `IStreamResourcePageMessageHandler`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `options` | `Options` | The configuration options for the API publisher, including parallelism settings. |
| `errorHandlingBlock` | `ITargetBlock<ErrorItemMessage>` | The target block to which any `ErrorItemMessage` should be sent. |

**Returns**: `TransformManyBlock<StreamResourcePageMessage<TProcessDataMessage>, TProcessDataMessage>` - A dataflow block that transforms incoming `StreamResourcePageMessage` into zero or more `TProcessDataMessage` objects.

**Throws**:
- `RateLimitRejectedException`: If the underlying message handler encounters a rate limit issue.
- `Exception`: For any other unhandled exceptions during message processing.

**Example**:
```csharp
// Assuming 'options' and 'errorBlock' are already initialized
var streamResourcePagesBlockFactory = new StreamResourcePagesBlockFactory(streamResourcePageMessageHandler);
var resourcePageBlock = streamResourcePagesBlockFactory.CreateBlock<MyProcessDataMessage>(options, errorBlock);

// Later, link this block to other blocks in the dataflow pipeline
// resourcePageBlock.LinkTo(nextBlock);
```

**Notes**:
- The `MaxDegreeOfParallelism` for the created block is set based on `options.MaxDegreeOfParallelismForStreamResourcePages`.
- The block uses `ConfigureAwait(false)` for asynchronous operations to avoid potential deadlocks.
- Specific exception handling for `RateLimitRejectedException` is implemented for targeted logging.

<!-- END_METHOD: CreateBlock -->

## USAGE EXAMPLES

### Basic Instantiation and Block Creation

This example demonstrates how to create an instance of `StreamResourcePagesBlockFactory` and then use it to create a dataflow block for processing resource pages.

```csharp
// Assume necessary dependencies are resolved (e.g., via DI)
var streamResourcePageMessageHandler = new MyStreamResourcePageMessageHandler(); // Replace with actual implementation
var options = new Options { MaxDegreeOfParallelismForStreamResourcePages = 4 }; // Example options
var errorHandlingBlock = new ActionBlock<ErrorItemMessage>(msg => { /* Handle error */ }); // Example error block

// Create the factory
var factory = new StreamResourcePagesBlockFactory(streamResourcePageMessageHandler);

// Create the dataflow block for a specific message type
var resourcePageProcessingBlock = factory.CreateBlock<SomeDataMessageType>(options, errorHandlingBlock);

// Now 'resourcePageProcessingBlock' can be linked into a dataflow pipeline
// For example, to receive messages from a source block:
// sourceBlock.LinkTo(resourcePageProcessingBlock);
```

## RELATIONSHIPS

### Depends On

*   `[IStreamResourcePageMessageHandler](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageHandler.md)`: The interface implemented by the handler that performs the actual work of processing a streamed resource page.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Used to configure the parallelism settings for the created dataflow block.
*   `[StreamResourcePageMessage<TProcessDataMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: The input message type for the `TransformManyBlock` created by this factory.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: The type of error messages that can be routed to the provided `errorHandlingBlock`.
*   `[Polly.RateLimit.RateLimitRejectedException]`: A specific exception type handled for rate limiting scenarios.
*   `[Serilog.ILogger]`: Used for logging within the factory.
*   `[System.Threading.Tasks.Dataflow.TransformManyBlock<TInput, TOutput>]`: The core dataflow block type being created.
*   `[System.Threading.Tasks.Dataflow.ITargetBlock<T>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\ITargetBlock.md)`: The interface for the error handling block.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this factory to create the necessary dataflow blocks for its streaming operations.

### See Also

*   `[StreamResourcePageMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: For details on the message structure.
*   `[IStreamResourcePageMessageHandler](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageHandler.md)`: For details on the message handling logic.
*   `[System.Threading.Tasks.Dataflow.TransformManyBlock<TInput, TOutput>]`: For general information on dataflow blocks.