# ResourceItemCountCollector

**Purpose**: Collects resource item counts and associated metadata during the publishing operation.
**Architectural Role**: Service/Decorator
**Design Patterns**: Decorator Pattern
**Key Responsibilities**:
*   Wraps an existing `ISourceTotalCountProvider` to intercept and augment count retrieval.
*   Records the total item count for each resource.
*   Records the change window used for the count retrieval.

## TECHNICAL DETAILS

### Dependencies

*   `EdFi.Tools.ApiPublisher.Core.Configuration.Options`: Provides configuration settings for the API publishing operation.
*   `EdFi.Tools.ApiPublisher.Core.Processing.ChangeWindow`: Represents the time window for change tracking.
*   `EdFi.Tools.ApiPublisher.Core.Counting.ISourceTotalCountProvider`: The underlying provider responsible for actually fetching the total count.
*   `EdFi.Tools.ApiPublisher.Core.Metadata.IPublishingOperationMetadataCollector`: An interface for collecting metadata about the publishing operation.
*   `EdFi.Tools.ApiPublisher.Core.Processing.Messages.ErrorItemMessage`: Represents an error encountered during processing.

### Thread Safety

This class is designed to be used in a multi-threaded environment. The `_metadataCollector` is expected to be thread-safe, and the operations within `TryGetTotalCountAsync` are atomic with respect to the metadata collection.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `TryGetTotalCountAsync` | Attempts to retrieve the total item count for a given resource URL, while also collecting metadata. |

## METHOD DOCUMENTATION

### `TryGetTotalCountAsync`
<!-- METHOD: TryGetTotalCountAsync -->

**Purpose**: Attempts to retrieve the total item count for a given resource URL, while also collecting metadata about the count retrieval and the change window.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `resourceUrl` | `string` | The URL of the resource for which to retrieve the item count. |
| `options` | `Options` | The publishing operation options. |
| `changeWindow` | `ChangeWindow` | The change window used for determining the scope of the count. |
| `errorHandlingBlock` | `ITargetBlock<ErrorItemMessage>` | A dataflow block for handling any errors encountered during the count retrieval. |
| `cancellationToken` | `CancellationToken` | A token to monitor for cancellation requests. |

**Returns**: `(bool success, long count)` - A tuple where `success` indicates if the count was retrieved successfully, and `count` is the total item count (or -1 if not successful).

**Throws**:
- No specific exceptions are explicitly thrown by this method, but underlying calls to `_totalCountProvider` might throw exceptions.

**Example**:
```csharp
// Assuming 'countProvider' is an ISourceTotalCountProvider and 'metadataCollector' is an IPublishingOperationMetadataCollector
var resourceCountCollector = new ResourceItemCountCollector(countProvider, metadataCollector);

var options = new Options { /* ... */ };
var changeWindow = new ChangeWindow(DateTime.UtcNow.AddDays(-1), DateTime.UtcNow);
var errorBlock = new ActionBlock<ErrorItemMessage>(msg => Console.WriteLine($"Error: {msg.Message}"));
var cancellationToken = CancellationToken.None;

var (success, count) = await resourceCountCollector.TryGetTotalCountAsync(
    "/api/v1/students",
    options,
    changeWindow,
    errorBlock,
    cancellationToken);

if (success)
{
    Console.WriteLine($"Successfully retrieved count for students: {count}");
}
else
{
    Console.WriteLine("Failed to retrieve count for students.");
}
```

**Notes**:
- This method delegates the actual count retrieval to the injected `_totalCountProvider`.
- It then uses the `_metadataCollector` to record the retrieved count (or -1 if unsuccessful) and the `changeWindow` that was used.
- The `success` boolean indicates whether the count was obtained without errors.

<!-- END_METHOD: TryGetTotalCountAsync -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to instantiate `ResourceItemCountCollector` and use it to get a resource count, assuming you have implementations for `ISourceTotalCountProvider` and `IPublishingOperationMetadataCollector`.

```csharp
// Assume these are concrete implementations
var mockCountProvider = new Mock<ISourceTotalCountProvider>();
var mockMetadataCollector = new Mock<IPublishingOperationMetadataCollector>();

// Configure mock behavior if needed
mockCountProvider.Setup(p => p.TryGetTotalCountAsync(It.IsAny<string>(), It.IsAny<Options>(), It.IsAny<ChangeWindow>(), It.IsAny<ITargetBlock<ErrorItemMessage>>(), It.IsAny<CancellationToken>()))
    .ReturnsAsync((true, 100L)); // Simulate success with 100 items

var resourceItemCountCollector = new ResourceItemCountCollector(mockCountProvider.Object, mockMetadataCollector.Object);

var options = new Options(); // Populate with necessary configuration
var changeWindow = new ChangeWindow(DateTime.UtcNow.AddDays(-7), DateTime.UtcNow);
var errorBlock = new ActionBlock<ErrorItemMessage>(e => { /* Handle error */ });
var cancellationToken = CancellationToken.None;

var (success, count) = await resourceItemCountCollector.TryGetTotalCountAsync(
    "/api/v1/educationcontents",
    options,
    changeWindow,
    errorBlock,
    cancellationToken);

// Verify metadata collection
mockMetadataCollector.Verify(m => m.SetResourceItemCount("/api/v1/educationcontents", 100L), Times.Once);
mockMetadataCollector.Verify(m => m.SetChangeWindow(changeWindow), Times.Once);

if (success)
{
    Console.WriteLine($"Count: {count}"); // Output: Count: 100
}
```

## RELATIONSHIPS

### Depends On

*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Used to pass configuration settings to the underlying count provider.
*   `[ChangeWindow](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeWindow.md)`: Represents the time window for which the count is relevant and is also recorded as metadata.
*   `[ISourceTotalCountProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Counting\ISourceTotalCountProvider.md)`: The core dependency responsible for fetching the actual resource item count. This class decorates its behavior.
*   `[IPublishingOperationMetadataCollector](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\IPublishingOperationMetadataCollector.md)`: Used to store the collected resource item count and change window information.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Used for error reporting via the provided `errorHandlingBlock`.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This class is likely used within the `StreamingResourceProcessor` to obtain resource counts before processing streams of data.

### See Also

*   `[ISourceTotalCountProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Counting\ISourceTotalCountProvider.md)`: For understanding the fundamental count retrieval mechanism.
*   `[IPublishingOperationMetadataCollector](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\IPublishingOperationMetadataCollector.md)`: For understanding how operation metadata is managed.