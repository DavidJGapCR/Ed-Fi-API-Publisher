# EdFiApiChangeVersionReversePagingStreamResourcePageMessageProducer

**Purpose**: Produces messages for streaming resource pages by iterating through change versions in reverse, using a fixed-size window for each API call.

**Architectural Role**: Service / Message Producer

**Design Patterns**: Strategy (implements `IStreamResourcePageMessageProducer`), Dependency Injection

**Key Responsibilities**:
*   Calculates and generates `StreamResourcePageMessage` objects for a given resource based on change versioning.
*   Leverages `ISourceTotalCountProvider` to determine the number of items within specific change version windows.
*   Implements reverse paging logic to efficiently retrieve data within change version boundaries.

## TECHNICAL DETAILS

### Dependencies

*   `EdFi.Tools.ApiPublisher.Core.Configuration.Options`: Provides configuration settings for the API publisher, including `ChangeVersionPagingWindowSize`.
*   `EdFi.Tools.ApiPublisher.Core.Counting.ISourceTotalCountProvider`: An interface responsible for retrieving the total count of items for a given resource and change window.
*   `EdFi.Tools.ApiPublisher.Core.Processing.Messages.StreamResourceMessage`: Represents the initial message containing information about the resource to be streamed.
*   `EdFi.Tools.ApiPublisher.Core.Processing.Messages.StreamResourcePageMessage<TProcessDataMessage>`: Represents a single page of resource data to be processed.
*   `EdFi.Tools.ApiPublisher.Core.Processing.Messages.ErrorItemMessage`: Represents an error encountered during processing.
*   `EdFi.Tools.ApiPublisher.Core.Processing.ChangeWindow`: Defines the minimum and maximum change versions for a data retrieval operation.
*   `System.Threading.Tasks.Dataflow.ITargetBlock<ErrorItemMessage>`: A dataflow block used for handling error messages.
*   `Serilog.ILogger`: Used for logging information and errors.

### Error Handling

This producer relies on `ISourceTotalCountProvider` to handle errors during the retrieval of total counts. If `TryGetTotalCountAsync` returns `false`, the producer will return an empty collection of messages, effectively stopping further processing for that resource. Errors encountered during the creation of `TProcessDataMessage` instances are expected to be handled by the `createProcessDataMessages` delegate provided by the caller.

### Performance Considerations

The class implements reverse paging with a configurable `ChangeVersionPagingWindowSize` to manage the size of change version ranges processed in each iteration. This helps to break down large change version ranges into manageable chunks, preventing excessively large API requests for total counts. The `IsFinalPage` flag on the last generated `StreamResourcePageMessage` is a performance optimization to signal the end of the streaming process for a resource.

### Thread Safety

The `EdFiApiChangeVersionReversePagingStreamResourcePageMessageProducer` is designed to be thread-safe. It uses a static `Log.ForContext` for logging, which is thread-safe. The state within the class is minimal and primarily managed within the `ProduceMessagesAsync` method's scope, ensuring that concurrent calls do not interfere with each other.

## API REFERENCE

### `ProduceMessagesAsync<TProcessDataMessage>`
<!-- METHOD: ProduceMessagesAsync -->

**Purpose**: Produces a collection of `StreamResourcePageMessage` objects for a given resource, utilizing reverse paging based on change versions.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `message` | `StreamResourceMessage` | The initial message containing resource details, including the change window and page size. |
| `options` | `Options` | The API publisher options, used for configuring the change version paging window size. |
| `errorHandlingBlock` | `ITargetBlock<ErrorItemMessage>` | A dataflow block to which any encountered error messages will be sent. |
| `createProcessDataMessages` | `Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>>` | A delegate function used to create the actual data messages (`TProcessDataMessage`) from a page message. |
| `cancellationToken` | `CancellationToken` | A token to signal cancellation of the asynchronous operation. |

**Returns**: `Task<IEnumerable<StreamResourcePageMessage<TProcessDataMessage>>>` - An enumerable collection of `StreamResourcePageMessage` objects, each representing a page of data to be processed. Returns an empty enumerable if an error occurs during total count retrieval.

**Throws**:
- `OperationCanceledException`: If the `cancellationToken` is signaled.

**Example**:
```csharp
// Assuming 'producer' is an instance of EdFiApiChangeVersionReversePagingStreamResourcePageMessageProducer
// and other necessary objects are initialized.
var messages = await producer.ProduceMessagesAsync<MyProcessData>(
    streamMessage,
    apiPublisherOptions,
    errorBlock,
    (pageMsg, resourceUrl) => CreateMyProcessDataMessages(pageMsg, resourceUrl),
    cancellationToken
);
```

**Notes**:
- This method iterates through change version windows in reverse.
- It calculates the number of partitions based on the total change version range and `options.ChangeVersionPagingWindowSize`.
- For each change version window, it retrieves the total count of items using `_sourceTotalCountProvider`.
- It then calculates the `Offset` and `Limit` for each page within that window, starting from the end of the window.
- The last generated page message for the entire resource stream will have its `IsFinalPage` property set to `true`.

<!-- END_METHOD: ProduceMessagesAsync -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to instantiate the producer and use it to generate page messages.

```csharp
// Assume necessary using statements and dependencies are available
var sourceTotalCountProvider = new SomeSourceTotalCountProvider(); // Replace with actual implementation
var producer = new EdFiApiChangeVersionReversePagingStreamResourcePageMessageProducer(sourceTotalCountProvider);

var streamMessage = new StreamResourceMessage
{
    ResourceUrl = "https://api.example.com/v1/students",
    PageSize = 100,
    ChangeWindow = new ChangeWindow { MinChangeVersion = 1000, MaxChangeVersion = 2000 },
    CancellationSource = new CancellationTokenSource()
};

var apiPublisherOptions = new Options
{
    ChangeVersionPagingWindowSize = 50 // Process change versions in chunks of 50
};

// A placeholder for the error handling block
var errorBlock = new ActionBlock<ErrorItemMessage>(err => { /* Handle error */ });

// A delegate to create process data messages from a page message
Func<StreamResourcePageMessage<StudentData>, string, IEnumerable<StudentData>> createDataMessages =
    (pageMessage, resourceUrl) =>
    {
        // In a real scenario, this would involve making an API call to fetch data
        // based on pageMessage.Offset, pageMessage.Limit, and pageMessage.ChangeWindow
        // and then deserializing it into StudentData objects.
        Console.WriteLine($"Creating data messages for {resourceUrl} with Offset: {pageMessage.Offset}, Limit: {pageMessage.Limit}");
        return new List<StudentData>(); // Placeholder
    };

var pageMessages = await producer.ProduceMessagesAsync<StudentData>(
    streamMessage,
    apiPublisherOptions,
    errorBlock,
    createDataMessages,
    streamMessage.CancellationSource.Token
);

foreach (var page in pageMessages)
{
    Console.WriteLine($"Generated page message for {page.ResourceUrl} with Limit: {page.Limit}, Offset: {page.Offset}");
    // Further processing of the page message would happen here
}
```

## RELATIONSHIPS

### Depends On
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Used to configure the `ChangeVersionPagingWindowSize`.
*   `[ISourceTotalCountProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Counting\ISourceTotalCountProvider.md)`: Injected dependency to retrieve the total count of items within a change version window.
*   `[StreamResourceMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourceMessage.md)`: Represents the input message containing details about the resource to be streamed.
*   `[StreamResourcePageMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: The type of messages produced by this producer, representing a page of data.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: The type of messages sent to the error handling block.
*   `[ChangeWindow](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeWindow.md)`: Used to define and pass change version ranges.
*   `[ITargetBlock](System.Threading.Tasks.Dataflow)`: Used for asynchronous error handling.
*   `[ILogger](Serilog)`: Used for logging.

### Used By
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this producer as part of its strategy for streaming resources.

### See Also
*   `[IStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageProducer.md)`: The interface implemented by this class.
*   `[EdFiApiChangeVersionForwardPagingStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Source\MessageProducers\EdFiApiChangeVersionForwardPagingStreamResourcePageMessageProducer.md)`: A related producer that uses forward paging for change versions.