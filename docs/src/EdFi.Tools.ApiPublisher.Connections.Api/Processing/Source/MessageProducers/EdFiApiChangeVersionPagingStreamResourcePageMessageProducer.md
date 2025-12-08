# `EdFiApiChangeVersionPagingStreamResourcePageMessageProducer`

**Purpose**: Produces `StreamResourcePageMessage` instances for a given resource, paginating based on change version windows.
**Architectural Role**: Service / Message Producer
**Design Patterns**: Strategy (implements `IStreamResourcePageMessageProducer`)
**Key Responsibilities**:
*   Divides a change version range into smaller, manageable windows.
*   Determines the total count of items within each change version window using `ISourceTotalCountProvider`.
*   Generates `StreamResourcePageMessage` objects to represent pages of data within each change version window.

## TECHNICAL DETAILS

### Dependencies

*   `ISourceTotalCountProvider`: Injected dependency responsible for querying the total count of items for a given resource and change window. This is crucial for determining how many pages are needed within each change version window.

### Error Handling

*   The producer accepts an `ITargetBlock<ErrorItemMessage>` to which errors encountered during the total count retrieval process will be sent. If `TryGetTotalCountAsync` returns `false` (indicating an error), the producer will return an empty collection, effectively stopping further processing for that resource.

### Performance Considerations

*   The `ChangeVersionPagingWindowSize` option from `Options` dictates the granularity of change version windows. A smaller window size will result in more calls to `ISourceTotalCountProvider` but potentially smaller page sizes for subsequent processing. A larger window size will reduce calls to the provider but might lead to larger initial page requests.
*   The `PageSize` option from `StreamResourceMessage` determines the `Limit` for each generated page message.

## API REFERENCE

### `ProduceMessagesAsync`
<!-- METHOD: ProduceMessagesAsync -->

**Purpose**: Asynchronously produces a collection of `StreamResourcePageMessage` instances for a given resource, based on change version paging.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `message` | `StreamResourceMessage` | The initial message containing resource details, change window, and page size. |
| `options` | `Options` | Global configuration options for the API publisher, including `ChangeVersionPagingWindowSize`. |
| `errorHandlingBlock` | `ITargetBlock<ErrorItemMessage>` | A dataflow block to which any encountered errors during total count retrieval will be sent. |
| `createProcessDataMessages` | `Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>>` | A delegate used to create the actual data messages for each page. It receives the `StreamResourcePageMessage` and the resource URL. |
| `cancellationToken` | `CancellationToken` | A token to signal cancellation of the asynchronous operation. |

**Returns**: `Task<IEnumerable<StreamResourcePageMessage<TProcessDataMessage>>>` - An enumerable collection of `StreamResourcePageMessage` instances, each representing a page of data to be processed. Returns an empty enumerable if an error occurs during total count retrieval.

**Throws**:
- `OperationCanceledException`: If the `cancellationToken` is signaled.

**Example**:
```csharp
// Assuming 'producer' is an instance of EdFiApiChangeVersionPagingStreamResourcePageMessageProducer
// and other necessary objects are initialized.
var messages = await producer.ProduceMessagesAsync<MyProcessData>(
    streamMessage,
    apiPublisherOptions,
    errorBlock,
    (pageMsg, url) => CreateMyProcessDataMessages(pageMsg, url),
    cancellationTokenSource.Token);
```

**Notes**:
- The method first determines the number of change version partitions based on the `ChangeWindow` and `options.ChangeVersionPagingWindowSize`.
- For each partition, it retrieves the total count of items using `_sourceTotalCountProvider.TryGetTotalCountAsync`.
- If total count retrieval fails for any partition, processing for that resource stops, and an empty list is returned.
- It then calculates the number of pages required within that partition based on the `Limit` (from `message.PageSize`) and the total count for the partition.
- The last generated page message is marked with `IsFinalPage = true`.

<!-- END_METHOD: ProduceMessagesAsync -->

## USAGE EXAMPLES

### Basic Production of Page Messages

This example demonstrates how to instantiate and use `EdFiApiChangeVersionPagingStreamResourcePageMessageProducer` to generate page messages for a specific resource.

```csharp
// Assume necessary using statements and dependencies are available.
// For example:
// var sourceTotalCountProvider = new MockSourceTotalCountProvider(); // Replace with actual implementation
// var producer = new EdFiApiChangeVersionPagingStreamResourcePageMessageProducer(sourceTotalCountProvider);
// var streamMessage = new StreamResourceMessage
// {
//     ResourceUrl = "some/resource",
//     PageSize = 100,
//     ChangeWindow = new ChangeWindow { MinChangeVersion = 1, MaxChangeVersion = 1000 }
// };
// var apiPublisherOptions = new Options { ChangeVersionPagingWindowSize = 500 };
// var errorBlock = new ActionBlock<ErrorItemMessage>(error => Console.WriteLine($"Error: {error.Message}"));
// var cancellationTokenSource = new CancellationTokenSource();

// Func to create process data messages for each page
// Func<StreamResourcePageMessage<MyProcessData>, string, IEnumerable<MyProcessData>> createProcessDataMessages =
//     (pageMessage, resourceUrl) =>
//     {
//         // Logic to create MyProcessData messages based on pageMessage and resourceUrl
//         // This would typically involve making an API call to fetch data for the page
//         Console.WriteLine($"Creating process data for page: Offset={pageMessage.Offset}, Limit={pageMessage.Limit}, ChangeWindow={pageMessage.ChangeWindow}");
//         return new List<MyProcessData>(); // Placeholder
//     };

// var pageMessages = await producer.ProduceMessagesAsync<MyProcessData>(
//     streamMessage,
//     apiPublisherOptions,
//     errorBlock,
//     createProcessDataMessages,
//     cancellationTokenSource.Token);

// foreach (var page in pageMessages)
// {
//     Console.WriteLine($"Generated Page: ResourceUrl={page.ResourceUrl}, Offset={page.Offset}, Limit={page.Limit}, IsFinalPage={page.IsFinalPage}");
// }
```

## RELATIONSHIPS

### Depends On
*   `[ISourceTotalCountProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Counting\ISourceTotalCountProvider.md)`: Used to retrieve the total count of items within a specific change version window for a resource.
*   `[StreamResourceMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourceMessage.md)`: The input message containing details about the resource to be processed, including its URL, page size, and change window.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Provides global configuration settings, specifically `ChangeVersionPagingWindowSize`, which determines how the overall change version range is divided.
*   `[ITargetBlock<ErrorItemMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: A dataflow block used for reporting errors that occur during the total count retrieval phase.
*   `[StreamResourcePageMessage<TProcessDataMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: The output message type produced by this producer, representing a single page of data to be processed.
*   `[ChangeWindow](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeWindow.md)`: Represents a range of change versions used for partitioning the data retrieval.
*   `[CancellationToken](docs\src\System.Threading.CancellationToken.md)`: Used to signal cancellation of the asynchronous operation.

### Used By
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this producer as part of its strategy for streaming resources based on change versions.

### See Also
*   `[IStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageProducer.md)`: The interface implemented by this class, defining the contract for producing page messages.