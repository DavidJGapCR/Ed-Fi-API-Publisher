# PublishErrorsBlocksFactory

**Purpose**: A factory responsible for creating and linking dataflow blocks used for publishing errors.
**Architectural Role**: Factory / Service
**Design Patterns**: Factory, Dependency Injection
**Key Responsibilities**:
*   Instantiate and configure dataflow blocks for error publishing.
*   Link error ingestion blocks to error publishing blocks.
*   Manage the creation of the asynchronous error publishing action block.

## TECHNICAL DETAILS

### Dependencies

*   `IErrorPublisher`: An interface defining the contract for publishing errors. This is injected via the constructor.
*   `Options`: Configuration settings for the API publisher, specifically used for `ErrorPublishingBatchSize`.
*   `ErrorItemMessage`: Represents a single error item to be published.
*   `BatchBlock<T>`: A TPL Dataflow block that buffers items into batches.
*   `ActionBlock<T>`: A TPL Dataflow block that executes an action for each received item.

### Configuration

The factory utilizes `Options.ErrorPublishingBatchSize` to configure the batch size for the `BatchBlock` that ingests errors before they are published.

### Error Handling

The `CreatePublishErrorsBlock` method includes a `try-catch` block to log any unhandled exceptions that occur during the asynchronous publishing of errors. The exception is re-thrown to propagate the failure up the dataflow pipeline.

### Thread Safety

The `PublishErrorsBlocksFactory` class itself is designed to be thread-safe. The `_logger` is a static readonly field, and the `_errorPublisher` is initialized in the constructor and not modified thereafter. The dataflow blocks created by this factory are inherently designed for concurrent operations.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `CreateBlocks` | Creates and links the dataflow blocks for ingesting and publishing errors. |

## METHOD DOCUMENTATION

### `CreateBlocks`
<!-- METHOD: CreateBlocks -->

**Purpose**: Creates and links the dataflow blocks necessary for ingesting errors into a batch and then publishing those batches.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| options | `Options` | The configuration options for the API publisher, including the batch size for error publishing. |

**Returns**: `ValueTuple<ITargetBlock<ErrorItemMessage>, ActionBlock<ErrorItemMessage[]>>` - A tuple containing:
*   The target block for ingesting `ErrorItemMessage` instances.
*   The action block responsible for publishing batches of `ErrorItemMessage` instances.

**Example**:
```csharp
var options = new Options { ErrorPublishingBatchSize = 100 };
var (ingestionBlock, publishingBlock) = publishErrorsBlocksFactory.CreateBlocks(options);

// Link other blocks to ingestionBlock and start posting messages...
```

**Notes**:
*   The `publishErrorsIngestionBlock` is a `BatchBlock` configured with `options.ErrorPublishingBatchSize`.
*   The `publishErrorsCompletionBlock` is an `ActionBlock` that wraps the call to `_errorPublisher.PublishErrorsAsync`.
*   The `publishErrorsIngestionBlock` is linked to the `publishErrorsCompletionBlock` with `PropagateCompletion = true`, ensuring that the completion of the ingestion block signals the completion of the publishing block.

<!-- END_METHOD: CreateBlocks -->

## USAGE EXAMPLES

### Basic Error Publishing Pipeline Setup

This example demonstrates how to use `PublishErrorsBlocksFactory` to set up the error publishing part of a dataflow pipeline.

```csharp
// Assume IErrorPublisher is implemented and Options are configured
var mockErrorPublisher = new Mock<IErrorPublisher>();
var options = new Options { ErrorPublishingBatchSize = 50 };

var factory = new PublishErrorsBlocksFactory(mockErrorPublisher.Object);

// Create the error publishing blocks
var (errorIngestionBlock, errorPublishingBlock) = factory.CreateBlocks(options);

// In a larger pipeline, you would link other blocks to errorIngestionBlock
// For demonstration, we'll directly post to it.

// Post some error messages
var error1 = new ErrorItemMessage { /* ... */ };
var error2 = new ErrorItemMessage { /* ... */ };
await errorIngestionBlock.SendAsync(error1);
await errorIngestionBlock.SendAsync(error2);

// To ensure all messages are processed, you would typically call
// errorIngestionBlock.Complete() and await errorPublishingBlock.Completion
// in the main pipeline completion logic.
```

## RELATIONSHIPS

### Depends On

*   `IErrorPublisher`: The interface defining the contract for publishing errors. This factory uses an implementation of this interface to perform the actual error publication.
*   `Options`: Contains configuration settings, specifically `ErrorPublishingBatchSize`, which dictates how many errors are batched before publishing.
*   `ErrorItemMessage`: The type of message representing an individual error that will be processed and published.

### Used By

*   `StreamingResourceProcessor`: This class likely orchestrates the creation and linking of various dataflow blocks, including those created by `PublishErrorsBlocksFactory`, as part of the overall API publishing process.

### See Also

*   `[IErrorPublisher](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IErrorPublisher.md)`: Interface for error publishing operations.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Configuration settings for the API publisher.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Message structure for individual errors.
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: The processor that likely utilizes this factory.