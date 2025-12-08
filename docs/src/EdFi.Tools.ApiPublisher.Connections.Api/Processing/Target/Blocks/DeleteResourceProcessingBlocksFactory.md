# DeleteResourceProcessingBlocksFactory

**Purpose**: A factory responsible for creating processing blocks for deleting resources from a target API. It handles parsing JSON responses containing items to be deleted and generating `GetItemForDeletionMessage` objects for further processing.

**Architectural Role**: Service / Factory

**Design Patterns**: Factory Method (implicitly, as it creates `GetItemForDeletionMessage` objects)

**Key Responsibilities**:
*   Parses JSON payloads containing lists of items to be deleted.
*   Generates `GetItemForDeletionMessage` instances for each deletable item.
*   Handles cancellation requests during the creation of deletion messages.
*   Detects and reports when the source API does not provide necessary key values for delete operations.

## TECHNICAL DETAILS

### Dependencies

This class relies on several external components to perform its function:
*   `Newtonsoft.Json` for JSON parsing (`JArray`, `JObject`).
*   `Microsoft.Extensions.Logging.ILogger` for logging diagnostic information.
*   `EdFiApiConstants` for defining constants related to Ed-Fi API operations, specifically for key value property names and delete path suffixes.
*   `GetItemForDeletionMessage` and `StreamResourcePageMessage` for defining the messages used in the processing pipeline.
*   `CancellationTokenSource` for managing cancellation requests.

### Error Handling

The factory implements specific error handling for scenarios where the source API fails to provide the necessary key values for delete operations. In such cases, it logs a warning, cancels the processing, and returns `null` to signal the failure.

### Performance Considerations

The factory iterates through a potentially large `JArray` of items. For very large datasets, the performance of `JArray.Parse` and the subsequent iteration could become a bottleneck. The implementation includes a check for cancellation requests within the loop to allow for early termination, which is crucial for long-running operations.

## API REFERENCE

### `CreateProcessDataMessages`
<!-- METHOD: CreateProcessDataMessages -->

**Purpose**: Creates a sequence of `GetItemForDeletionMessage` objects from a JSON string representing a page of items to be deleted.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| message | `StreamResourcePageMessage<GetItemForDeletionMessage>` | The message containing the resource URL, cancellation token source, and other context for the streaming page. |
| json | `string` | The JSON string representing the page of items to be deleted. |

**Returns**: `IEnumerable<GetItemForDeletionMessage>` - An enumerable collection of messages, where each message represents an item to be deleted. Returns an empty enumerable if cancellation is requested or if no valid items can be processed.

**Example**:
```csharp
// Assuming 'message' and 'json' are populated
var deletionMessages = deleteResourceProcessingBlocksFactory.CreateProcessDataMessages(message, json);
foreach (var deletionMessage in deletionMessages)
{
    // Process each deletion message
}
```

**Notes**:
- This method parses the input `json` string into a `JArray`.
- It iterates through each `JObject` in the `JArray`.
- If `message.CancellationSource.IsCancellationRequested` is true at any point, the iteration stops, and an empty enumerable is returned.
- If an item in the JSON does not contain the expected key values (`EdFiApiConstants.KeyValuesPropertyName`), processing for that item and subsequent items is cancelled.
- The `ResourceUrl` for each `GetItemForDeletionMessage` is derived from the `message.ResourceUrl` by trimming the `EdFiApiConstants.DeletesPathSuffix`.

<!-- END_METHOD: CreateProcessDataMessages -->

## USAGE EXAMPLES

### Basic Creation of Deletion Messages

This example demonstrates how to use `DeleteResourceProcessingBlocksFactory` to generate messages for deleting resources.

```csharp
// Assume necessary setup for logger, cancellation token source, and message
var logger = new Mock<ILogger<DeleteResourceProcessingBlocksFactory>>().Object; // Replace with actual logger
var cancellationTokenSource = new CancellationTokenSource();
var resourceUrl = "http://example.com/api/v1/ed-fi/students";
var jsonPayload = @"
[
    {
        ""id"": ""abc-123"",
        ""studentUniqueId"": ""123456"",
        ""schoolId"": ""00001"",
        ""identity"": { ""studentUniqueId"": ""123456"", ""schoolId"": ""00001"" }
    },
    {
        ""id"": ""def-456"",
        ""studentUniqueId"": ""654321"",
        ""schoolId"": ""00002"",
        ""identity"": { ""studentUniqueId"": ""654321"", ""schoolId"": ""00002"" }
    }
]";

var streamResourcePageMessage = new StreamResourcePageMessage<GetItemForDeletionMessage>(
    resourceUrl,
    cancellationTokenSource,
    new Mock<IEdFiApiClient>().Object, // Replace with actual IEdFiApiClient
    new Mock<IRateLimiting>().Object // Replace with actual IRateLimiting
);

var factory = new DeleteResourceProcessingBlocksFactory(logger); // Assuming constructor takes ILogger

var deletionMessages = factory.CreateProcessDataMessages(streamResourcePageMessage, jsonPayload);

foreach (var deletionMessage in deletionMessages)
{
    Console.WriteLine($"Created deletion message for ID: {deletionMessage.Id}");
    // Further processing of deletionMessage would occur here
}
```

### Handling Missing Key Values from Source API

This example illustrates the scenario where the source API does not provide the necessary key values, leading to cancellation.

```csharp
// Assume necessary setup for logger, cancellation token source, and message
var logger = new Mock<ILogger<DeleteResourceProcessingBlocksFactory>>().Object; // Replace with actual logger
var cancellationTokenSource = new CancellationTokenSource();
var resourceUrl = "http://example.com/api/v1/ed-fi/students";
var jsonPayloadMissingKeys = @"
[
    {
        ""id"": ""abc-123"",
        // Missing ""identity"" or equivalent key values
        ""studentUniqueId"": ""123456"",
        ""schoolId"": ""00001""
    }
]";

var streamResourcePageMessage = new StreamResourcePageMessage<GetItemForDeletionMessage>(
    resourceUrl,
    cancellationTokenSource,
    new Mock<IEdFiApiClient>().Object, // Replace with actual IEdFiApiClient
    new Mock<IRateLimiting>().Object // Replace with actual IRateLimiting
);

var factory = new DeleteResourceProcessingBlocksFactory(logger); // Assuming constructor takes ILogger

var deletionMessages = factory.CreateProcessDataMessages(streamResourcePageMessage, jsonPayloadMissingKeys);

// The deletionMessages enumerable will be empty because cancellation was triggered
if (!deletionMessages.Any())
{
    Console.WriteLine("Deletion message creation was cancelled due to missing key values.");
    Console.WriteLine($"Cancellation requested: {cancellationTokenSource.IsCancellationRequested}");
}
```

## RELATIONSHIPS

**Depends On**:
- `[EdFiApiConstants](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\EdFiApiConstants.md)`: Used for constants like `KeyValuesPropertyName` and `DeletesPathSuffix`.
- `[GetItemForDeletionMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Messages\GetItemForDeletionMessage.md)`: The type of message created by this factory.
- `[ILogger](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.logging.ilogger)`: For logging information and warnings.
- `[JArray](https://www.newtonsoft.com/json/help/html/t_newtonsoft_json_jarray.htm)`: Used to parse the input JSON string.
- `[JObject](https://www.newtonsoft.com/json/help/html/t_newtonsoft_json_jobject.htm)`: Represents individual items within the JSON array.
- `[StreamResourcePageMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: Provides context, including the resource URL and cancellation token source.

**Used By**:
- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this factory to generate messages for processing deleted resources.

**See Also**:
- `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: The interface this class likely implements.
- `[DeleteItemMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Messages\DeleteItemMessage.md)`: A related message type for delete operations.