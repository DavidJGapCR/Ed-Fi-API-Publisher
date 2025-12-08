# EdFiApiLimitOffsetPagingStreamResourcePageMessageProducer

**Purpose**: Produces `StreamResourcePageMessage` instances for a given resource URL, utilizing a limit/offset paging strategy to retrieve data in chunks.
**Architectural Role**: Service / Message Producer
**Design Patterns**: Strategy (for paging), Dependency Injection
**Key Responsibilities**:
*   Calculates the total number of items in a resource, potentially within a specified change window.
*   Generates a sequence of `StreamResourcePageMessage` objects, each representing a page of data to be fetched using limit and offset parameters.
*   Handles the creation of `TProcessDataMessage` objects from fetched pages via a provided factory function.

## TECHNICAL DETAILS

### Dependencies

*   **`ISourceTotalCountProvider`**: Injected dependency responsible for querying the total count of items for a given resource. This is crucial for determining the number of pages required.
*   **`ILogger`**: Used for logging information about the process, such as retrieving total counts and the calculated total count.

### Error Handling

*   If `ISourceTotalCountProvider.TryGetTotalCountAsync` fails, the producer returns an empty collection of messages, effectively skipping processing for that resource without halting the overall operation. This allows the system to continue processing other resources.

### Performance Considerations

*   The efficiency of this producer is heavily reliant on the performance of the `ISourceTotalCountProvider`. A slow total count retrieval will directly impact the time it takes to generate the page messages.
*   The number of pages generated is directly proportional to the `TotalCount` and the `PageSize` defined in the `StreamResourceMessage`. A large `TotalCount` with a small `PageSize` will result in a large number of `StreamResourcePageMessage` objects, which could have memory implications if not processed efficiently downstream.

## API REFERENCE

### `ProduceMessagesAsync<TProcessDataMessage>(StreamResourceMessage message, Options options, ITargetBlock<ErrorItemMessage> errorHandlingBlock, Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>> createProcessDataMessages, CancellationToken cancellationToken)`

**Purpose**: Asynchronously produces a collection of `StreamResourcePageMessage` objects for a given resource, based on a limit/offset paging strategy.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| message | `StreamResourceMessage` | Contains information about the resource to be streamed, including the URL, page size, and optional change window. |
| options | `Options` | Global configuration options for the API publisher. |
| errorHandlingBlock | `ITargetBlock<ErrorItemMessage>` | A dataflow block to which any encountered errors during total count retrieval will be sent. |
| createProcessDataMessages | `Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>>` | A delegate function used to transform a fetched page of data into a collection of `TProcessDataMessage` objects. The first parameter is the page message, and the second is the raw response body. |
| cancellationToken | `CancellationToken` | A token to signal cancellation of the asynchronous operation. |

**Returns**: `IEnumerable<StreamResourcePageMessage<TProcessDataMessage>>` - An enumerable collection of `StreamResourcePageMessage` objects, each representing a page to be fetched. Returns an empty enumerable if total count retrieval fails.

**Throws**:
- `OperationCanceledException`: If the `cancellationToken` is signaled.

**Example**:
```csharp
// Assuming 'message', 'options', 'errorHandlingBlock', 'createProcessDataMessages', and 'cancellationToken' are properly initialized.
var pageMessages = await producer.ProduceMessagesAsync<MyProcessData>(
    message,
    options,
    errorHandlingBlock,
    (pageMsg, responseBody) => { /* logic to create MyProcessData from responseBody */ return new List<MyProcessData>(); },
    cancellationToken);
```

**Notes**:
- This method first retrieves the total count of items for the specified resource using `_sourceTotalCountProvider`.
- It then iteratively creates `StreamResourcePageMessage` objects, incrementing the `Offset` by the `PageSize` until the entire resource is covered.
- The last generated page message is marked with `IsFinalPage = true` to signal downstream processing that it's the last page.

## USAGE EXAMPLES

### Basic Instantiation and Usage

```csharp
// Assume ISourceTotalCountProvider is implemented and injected
var mockSourceTotalCountProvider = new Mock<ISourceTotalCountProvider>();
var producer = new EdFiApiLimitOffsetPagingStreamResourcePageMessageProducer(mockSourceTotalCountProvider.Object);

// Assume other necessary objects are initialized
var streamResourceMessage = new StreamResourceMessage
{
    ResourceUrl = "https://api.example.com/v3/ed-fi/students",
    PageSize = 100,
    ChangeWindow = null // Or a specific change window
};
var options = new Options { /* ... */ };
var errorHandlingBlock = new ActionBlock<ErrorItemMessage>(msg => Console.WriteLine($"Error: {msg.Message}"));
Func<StreamResourcePageMessage<string>, string, IEnumerable<string>> createDataMessages =
    (pageMsg, responseBody) => { /* simple passthrough for example */ return new List<string> { responseBody }; };
var cancellationToken = CancellationToken.None;

// Mock the total count provider to return a value
mockSourceTotalCountProvider.Setup(p => p.TryGetTotalCountAsync(It.IsAny<string>(), It.IsAny<Options>(), It.IsAny<ChangeWindow?>(), It.IsAny<ITargetBlock<ErrorItemMessage>>(), It.IsAny<CancellationToken>()))
    .ReturnsAsync((true, 250L)); // Simulate 250 total items

var pageMessages = await producer.ProduceMessagesAsync<string>(
    streamResourceMessage,
    options,
    errorHandlingBlock,
    createDataMessages,
    cancellationToken);

// pageMessages will contain 3 StreamResourcePageMessage objects (0-99, 100-199, 200-249)
Console.WriteLine($"Generated {pageMessages.Count()} page messages.");
```

## RELATIONSHIPS

### Depends On
*   `[ISourceTotalCountProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Counting\ISourceTotalCountProvider.md)`: Provides the total count of items in the source resource, which is essential for determining the number of pages.
*   `[StreamResourceMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourceMessage.md)`: Input message containing details about the resource to be processed.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Global configuration settings passed down to the total count provider.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Used for sending error information to a designated error handling block.
*   `[StreamResourcePageMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: The type of message produced, representing a single page of data to be fetched.
*   `[ITargetBlock<ErrorItemMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageProducer.md)`: A dataflow block for handling errors.
*   `[CancellationToken](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageProducer.md)`: For cooperative cancellation of the asynchronous operation.

### Used By
*   This class is likely used by a higher-level orchestrator or processor that iterates through the produced `StreamResourcePageMessage` objects and fetches the actual data for each page.

### See Also
*   `[EdFiApiBatchResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Source\MessageProducers\EdFiApiBatchResourcePageMessageProducer.md)`: Another producer that might use a different paging strategy.
*   `[IStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageProducer.md)`: The interface implemented by this class.