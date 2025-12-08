# SerilogErrorPublisher

**Purpose**: Publishes errors by logging their JSON serialized representations using Serilog, omitting sensitive request content.
**Architectural Role**: Service
**Design Patterns**: None explicitly recognized.
**Key Responsibilities**:
*   Serializing error messages to JSON.
*   Logging serialized errors using Serilog.
*   Maintaining a count of published errors.

## TECHNICAL DETAILS

### Dependencies

*   **Newtonsoft.Json**: Used for serializing `ErrorItemMessage` arrays into JSON strings.
*   **Serilog**: The logging framework used to output the serialized error messages.

### Thread Safety

The class uses `Interlocked` operations (`Interlocked.Add` and `Interlocked.Read`) to ensure thread-safe updates and reads of the `_publishedErrorCount` field. This is important if multiple threads might be publishing errors concurrently.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `PublishErrorsAsync` | Publishes an array of error messages by logging their JSON representation. |
| `GetPublishedErrorCount` | Retrieves the total count of errors that have been published. |

## METHOD DOCUMENTATION

### `Task PublishErrorsAsync(ErrorItemMessage[] messages)`
<!-- METHOD: PublishErrorsAsync -->

**Purpose**: Publishes an array of error messages by serializing them to JSON and logging them with Serilog. This method is designed to avoid logging sensitive request content.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| messages | `ErrorItemMessage[]` | An array of error messages to be published. |

**Returns**: `Task` - A Task representing the asynchronous operation.

**Notes**:
*   The serialization is performed with `Formatting.Indented` for better readability of the logged JSON.
*   The operation is wrapped in `Task.Run` to execute the logging and counter increment on a background thread, preventing potential blocking of the calling thread.
*   The `_publishedErrorCount` is incremented atomically using `Interlocked.Add`.

<!-- END_METHOD: PublishErrorsAsync -->

### `long GetPublishedErrorCount()`
<!-- METHOD: GetPublishedErrorCount -->

**Purpose**: Retrieves the total number of errors that have been published by this instance.

**Parameters**:
None

**Returns**: `long` - The current count of published errors.

**Notes**:
*   The count is read atomically using `Interlocked.Read` to ensure thread safety.

<!-- END_METHOD: GetPublishedErrorCount -->

## USAGE EXAMPLES

### Basic Error Publishing

```csharp
// Assuming you have an array of ErrorItemMessage objects
var errorsToPublish = new ErrorItemMessage[]
{
    new ErrorItemMessage { /* ... populate properties ... */ },
    new ErrorItemMessage { /* ... populate properties ... */ }
};

var errorPublisher = new SerilogErrorPublisher();
await errorPublisher.PublishErrorsAsync(errorsToPublish);

// Later, you can check the count
long count = errorPublisher.GetPublishedErrorCount();
Console.WriteLine($"Total errors published: {count}");
```

## RELATIONSHIPS

### Depends On
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: The type of messages being processed and published.
*   `[IErrorPublisher](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IErrorPublisher.md)`: The interface implemented by this class, defining the contract for error publishing.
*   `[JsonConvert](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_JsonConvert.htm)`: Used for JSON serialization.
*   `[Log](https://github.com/serilog/serilog/wiki/API-Reference#log-class)`: The Serilog static class used for logging.
*   `[Interlocked](https://learn.microsoft.com/en-us/dotnet/api/system.threading.interlocked)`: Used for atomic operations on the error count.

### Used By
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This class is likely used by `StreamingResourceProcessor` to handle and log errors encountered during resource processing.

### See Also
*   `[IErrorPublisher](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IErrorPublisher.md)`: The interface that defines the error publishing contract.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: The structure of the error data being handled.