# StreamResourcePageMessage<TProcessDataMessage>

**Purpose**: Represents details needed for obtaining a page of JSON data from the source Ed-Fi ODS API.

**Architectural Role**: Model / Data Transfer Object (DTO)

**Design Patterns**: Not explicitly implementing a single pattern, but serves as a carrier for data related to a specific processing strategy (Strategy pattern implied in `CreateProcessDataMessages`).

**Key Responsibilities**:
*   Encapsulate resource-specific context for API streaming.
*   Define parameters for pagination strategies.
*   Hold global processing context and cancellation tokens.

## TECHNICAL DETAILS

### Dependencies

*   `System.Action<object>`: Used for defining a callback action to retry authorization failures.
*   `System.Collections.Generic.IEnumerable<TProcessDataMessage>`: Used in the `CreateProcessDataMessages` delegate to represent a collection of processed data messages.
*   `System.Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>>`: A delegate defining how to create individual data processing messages from the raw page content.
*   `System.Threading.CancellationTokenSource`: Provides a mechanism for cooperative cancellation of operations.
*   `EdFi.Tools.ApiPublisher.Core.Processing.ChangeWindow`: Represents a time window for change detection.

### Thread Safety

This class is a Plain Old CLR Object (POCO) intended to hold data. Its thread safety depends on how its properties are accessed and modified by the consuming code. If multiple threads are modifying the same instance concurrently without proper synchronization, it can lead to race conditions.

## API REFERENCE

### Property Summary

| Name | Type | Description |
|---|---|---|
| `ResourceUrl` | `string` | The URL of the resource to stream data from. |
| `PostAuthorizationFailureRetry` | `Action<object>` | A callback action to be invoked if an authorization failure occurs during data retrieval, allowing for a retry mechanism. |
| `Offset` | `long?` | The zero-based offset to use for pagination, indicating the starting point of the requested page. |
| `Limit` | `int?` | The maximum number of items to return in the current page. |
| `PartitionFrom` | `string` | A value indicating the start of a partition for data retrieval, often used for date-based partitioning. |
| `PartitionUntil` | `string` | A value indicating the end of a partition for data retrieval, often used for date-based partitioning. |
| `IsFinalPage` | `bool` | A flag indicating whether this is the last page of data available for the resource. |
| `ChangeWindow` | `ChangeWindow` | The change detection window to apply to the resource stream. |
| `CancellationSource` | `CancellationTokenSource` | The token source used to signal cancellation for the ongoing processing operation. |
| `CreateProcessDataMessages` | `Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>>` | A delegate function responsible for transforming the raw JSON string content of a page into a collection of `TProcessDataMessage` objects. |

## RELATIONSHIPS

### Depends On

*   [`ChangeWindow`](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeWindow.md): Represents the time window for change detection.
*   [`CancellationTokenSource`](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtokensource): Used for cooperative cancellation of operations.

### Used By

*   [`StreamResourceMessage`](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourceMessage.md): Likely used to initiate the streaming process, potentially creating `StreamResourcePageMessage` instances.
*   [`StreamingResourceProcessor`](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md): This class is central to the processing logic and would likely utilize `StreamResourcePageMessage` to manage the streaming of resource pages.

### See Also

*   [`StreamResourceMessage`](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourceMessage.md): The parent message that might initiate the page streaming process.
*   [`EdFiApiClient`](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiClient.md): Although commented out, this indicates a potential dependency on an API client for actual data retrieval.