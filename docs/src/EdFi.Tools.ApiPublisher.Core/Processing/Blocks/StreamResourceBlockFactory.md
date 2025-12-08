# StreamResourceBlockFactory

**Purpose**: A factory responsible for creating `TransformManyBlock` instances that stream resources from an API, handling dependencies and rate limiting.
**Architectural Role**: Factory / Service
**Design Patterns**: Factory, Strategy (implicitly through `IStreamResourcePageMessageProducer`), Dependency Injection
**Key Responsibilities**:
*   Creates dataflow blocks for streaming API resources.
*   Manages resource dependencies before streaming.
*   Integrates with rate limiting mechanisms and error handling pipelines.

## TECHNICAL DETAILS

### Dependencies

*   `ILogger`: Used for logging diagnostic information and errors.
*   `IStreamResourcePageMessageProducer`: An interface responsible for the actual production of page messages for a given resource. This is injected via the constructor.
*   `Polly.RateLimit.RateLimitRejectedException`: Handled to log fatal errors when rate limits are exceeded.
*   `System.Threading.Tasks.Dataflow`: The core library for building the dataflow pipeline blocks.

### Error Handling

The factory integrates with an `ITargetBlock<ErrorItemMessage>` for reporting errors that occur during the streaming process. Specific exceptions like `RateLimitRejectedException` are caught and logged at a fatal level, while other general exceptions are logged at an error level.

### Performance Considerations

The factory utilizes `SemaphoreSlim` (`ProcessingSemaphore`) to control the concurrency of resource streaming, preventing overwhelming the target API. The `ConfigureAwait(false)` calls are used to avoid capturing the current synchronization context, which is a common performance optimization in asynchronous operations.

### Thread Safety

The `StreamResourceBlockFactory` itself is designed to be thread-safe as it does not maintain mutable instance state that is accessed concurrently without synchronization. The blocks it creates are designed to be used within a dataflow pipeline, which handles its own concurrency management.

## API REFERENCE

### `CreateBlock<TProcessDataMessage>`
<!-- METHOD: CreateBlock -->

**Purpose**: Creates a `TransformManyBlock` that processes a `StreamResourceMessage` and produces multiple `StreamResourcePageMessage<TProcessDataMessage>` instances.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `createProcessDataMessages` | `Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>>` | A function that takes a `StreamResourcePageMessage` and the resource URL, and returns an enumerable of processed data messages for that page. |
| `errorHandlingBlock` | `ITargetBlock<ErrorItemMessage>` | The dataflow block responsible for handling any errors encountered during processing. |
| `options` | `Options` | Configuration options for the API publisher. |
| `cancellationToken` | `CancellationToken` | A token to signal cancellation of the operation. |

**Returns**: `TransformManyBlock<StreamResourceMessage, StreamResourcePageMessage<TProcessDataMessage>>` - A dataflow block that transforms incoming `StreamResourceMessage` into a stream of `StreamResourcePageMessage<TProcessDataMessage>`.

**Throws**:
- `RateLimitRejectedException`: If the underlying producer encounters a rate limit rejection.
- `Exception`: For any other unhandled exceptions during message production.

**Example**:
```csharp
// Assuming 'producer' is an instance of IStreamResourcePageMessageProducer
var factory = new StreamResourceBlockFactory(producer);
var errorBlock = new ActionBlock<ErrorItemMessage>(err => Console.WriteLine($"Error: {err.Message}"));
var options = new Options { /* ... */ };
var cancellationToken = CancellationToken.None;

var streamBlock = factory.CreateBlock<MyDataMessage>(
    (pageMessage, url) => { /* logic to create MyDataMessage instances */ return Enumerable.Empty<MyDataMessage>(); },
    errorBlock,
    options,
    cancellationToken);
```

**Notes**:
- This block first checks for cancellation.
- It then waits for any declared dependencies of the incoming `StreamResourceMessage` to complete.
- It acquires a processing slot from the message's `ProcessingSemaphore`.
- Finally, it delegates the actual message production to `_streamResourcePageMessageProducer.ProduceMessagesAsync`.

<!-- END_METHOD: CreateBlock -->

## USAGE EXAMPLES

### Creating a Streaming Block for a Resource

This example demonstrates how to instantiate the `StreamResourceBlockFactory` and use its `CreateBlock` method to set up a dataflow block for streaming a specific resource type.

```csharp
// Assume these are defined elsewhere:
// - IStreamResourcePageMessageProducer producer;
// - ITargetBlock<ErrorItemMessage> errorHandlingBlock;
// - Options apiPublisherOptions;
// - CancellationTokenSource cts = new CancellationTokenSource();

var streamResourceBlockFactory = new StreamResourceBlockFactory(producer);

// Define how to convert raw page data into processable messages
Func<StreamResourcePageMessage<EdFiStudent>, string, IEnumerable<EdFiStudent>> studentDataConverter =
    (pageMessage, resourceUrl) =>
    {
        // Logic to parse pageMessage.Content and create IEnumerable<EdFiStudent>
        // For example, deserializing JSON content
        var students = System.Text.Json.JsonSerializer.Deserialize<List<EdFiStudent>>(pageMessage.Content);
        return students ?? Enumerable.Empty<EdFiStudent>();
    };

// Create the dataflow block for streaming student resources
var studentStreamBlock = streamResourceBlockFactory.CreateBlock<EdFiStudent>(
    studentDataConverter,
    errorHandlingBlock,
    apiPublisherOptions,
    cts.Token);

// Now 'studentStreamBlock' can be linked into a larger dataflow pipeline.
// For example, to send StreamResourceMessages to it:
// var streamResourceMessage = new StreamResourceMessage { ResourceUrl = "...", Dependencies = ..., ProcessingSemaphore = ... };
// await studentStreamBlock.SendAsync(streamResourceMessage);
```

## RELATIONSHIPS

### Depends On
*   `[ILogger](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\StreamResourceBlockFactory.cs)`: For logging activities and errors.
*   `[IStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageProducer.md)`: The core dependency for producing the actual page messages.
*   `[StreamResourceMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourceMessage.md)`: The input message type for the created block.
*   `[StreamResourcePageMessage<TProcessDataMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: The output message type of the created block.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Used for reporting errors to a dedicated handling block.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Configuration settings passed to the producer.
*   `[Polly.RateLimit.RateLimitRejectedException]`: Handled exception type.
*   `[System.Threading.Tasks.Dataflow.TransformManyBlock<TInput, TOutput>]`: The type of dataflow block created by this factory.

### Used By
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this factory to create blocks for various resources.

### See Also
*   `[IStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageProducer.md)`: Interface for the actual message production logic.
*   `[StreamResourceMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourceMessage.md)`: Represents a request to stream a specific resource.
*   `[StreamResourcePageMessage<TProcessDataMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: Represents a page of data received from the API.