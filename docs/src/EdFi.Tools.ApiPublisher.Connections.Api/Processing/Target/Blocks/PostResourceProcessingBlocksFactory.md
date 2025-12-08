# PostResourceProcessingBlocksFactory

**Purpose**: A factory responsible for creating processing blocks for posting resource items to a target API.
**Architectural Role**: Factory Service
**Design Patterns**: Factory Method
**Key Responsibilities**:
*   Parses JSON payloads representing resource pages into individual items.
*   Creates `PostItemMessage` objects for each resource item to be processed.
*   Handles cancellation requests during the item processing block creation.

## TECHNICAL DETAILS

### Dependencies

This class relies on several external components to fulfill its responsibilities:

*   **`ILogger<PostResourceProcessingBlocksFactory>`**: Used for logging diagnostic information, including debug messages about item processing and cancellation requests.
*   **`JArray.Parse(json)`**: Leverages the Newtonsoft.Json library to parse the incoming JSON string into a `JArray`.

### Performance Considerations

The method iterates through each item in the provided JSON. For very large JSON payloads, the parsing and iteration could become a performance bottleneck. The `yield return` construct helps mitigate this by allowing processing to start before all items are fully processed, enabling lazy evaluation.

### Thread Safety

The `CreateProcessDataMessages` method is not inherently thread-safe if the `StreamResourcePageMessage` object it receives is modified concurrently by other threads. However, the method itself does not introduce shared mutable state that would cause thread safety issues if called with distinct `StreamResourcePageMessage` instances.

## API REFERENCE

### `CreateProcessDataMessages`

```csharp
public IEnumerable<PostItemMessage> CreateProcessDataMessages(StreamResourcePageMessage<PostItemMessage> message, string json)
```

**Purpose**: Creates a sequence of `PostItemMessage` objects from a JSON string representing a page of resource items.
**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| message | `StreamResourcePageMessage<PostItemMessage>` | The message containing metadata about the resource page, including the resource URL and cancellation source. |
| json | `string` | A JSON string representing an array of resource items. |
**Returns**: `IEnumerable<PostItemMessage>` - An enumerable collection of `PostItemMessage` objects, each representing an individual resource item ready for posting.
**Throws**:
- `Newtonsoft.Json.JsonReaderException`: If the provided `json` string is not valid JSON.

**Example**:
```csharp
// Assuming 'message' is a populated StreamResourcePageMessage and 'jsonPayload' is a valid JSON array string
var processingBlocks = postResourceProcessingBlocksFactory.CreateProcessDataMessages(message, jsonPayload);

foreach (var block in processingBlocks)
{
    // Process each block (e.g., send to target API)
}
```

**Notes**:
*   This method uses `yield return` to provide an iterator, allowing for lazy evaluation of the `PostItemMessage` objects. This means messages are created as they are requested, rather than all at once.
*   If cancellation is requested via `message.CancellationSource`, the iteration will stop, and no further `PostItemMessage` objects will be yielded.

### `CreateItemActionMessage`

```csharp
PostItemMessage CreateItemActionMessage(StreamResourcePageMessage<PostItemMessage> msg, JObject j)
```

**Purpose**: Internal helper method to construct a `PostItemMessage` from a `JObject` representing a single resource item.
**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| msg | `StreamResourcePageMessage<PostItemMessage>` | The parent message containing resource metadata. |
| j | `JObject` | The JSON object representing a single resource item. |
**Returns**: `PostItemMessage` - A newly created `PostItemMessage` object.

**Example**:
```csharp
// This method is typically called internally by CreateProcessDataMessages
// Example of its internal usage:
// var itemMessage = CreateItemActionMessage(message, item);
```

**Notes**:
*   This is a private helper method and is not intended for direct external use.
*   It populates the `PostItemMessage` with the item's JSON (`Item`), the `ResourceUrl`, and the `PostAuthorizationFailureRetry` setting from the parent message.

## USAGE EXAMPLES

### Creating Processing Blocks for a Resource Page

This example demonstrates how to use `PostResourceProcessingBlocksFactory` to generate messages for posting a page of resources.

```csharp
// Assume 'logger' is an ILogger instance and 'cancellation' is a CancellationTokenSource
// Assume 'apiConnectionDetails' and 'sourceCapabilities' are configured appropriately

// Mock dependencies for demonstration
var mockLogger = new Mock<ILogger<PostResourceProcessingBlocksFactory>>();
var mockTargetApiClientProvider = new Mock<ITargetEdFiApiClientProvider>();
var mockSourceResourceItemProvider = new Mock<ISourceResourceItemProvider>();
var mockRateLimiting = new Mock<IRateLimiting>();
var mockSourceCapabilities = new Mock<ISourceCapabilities>();
mockSourceCapabilities.Setup(s => s.SupportsStreaming).Returns(true);

var apiPublisherSettings = new ApiPublisherSettings
{
    Options = new Options
    {
        PostAuthorizationFailureRetry = 3
    }
};
var apiConnectionDetails = new ApiConnectionDetails { BaseUrl = "http://example.com/api" };
var sourceConnectionDetails = new SourceConnectionDetails { BaseUrl = "http://source.com/api" };

// Instantiate the factory
var factory = new PostResourceProcessingBlocksFactory(
    mockLogger.Object,
    mockTargetApiClientProvider.Object,
    mockSourceResourceItemProvider.Object,
    mockRateLimiting.Object,
    apiPublisherSettings,
    mockSourceCapabilities.Object
);

// Simulate a page of resource data
var resourceUrl = "http://example.com/api/ed-fi/students";
var jsonPayload = @"
[
    { ""id"": ""abc-123"", ""firstName"": ""John"", ""lastName"": ""Doe"" },
    { ""id"": ""def-456"", ""firstName"": ""Jane"", ""lastName"": ""Smith"" }
]";

var message = new StreamResourcePageMessage<PostItemMessage>(
    resourceUrl,
    cancellation.Token,
    new PostItemMessage { PostAuthorizationFailureRetry = apiPublisherSettings.Options.PostAuthorizationFailureRetry }
);

// Create the processing blocks
var processingBlocks = factory.CreateProcessDataMessages(message, jsonPayload);

// Iterate and process each block
int blockCount = 0;
foreach (var block in processingBlocks)
{
    Console.WriteLine($"Processing item: {block.Item["id"]}");
    // In a real scenario, these blocks would be enqueued for asynchronous processing
    blockCount++;
}

Console.WriteLine($"Generated {blockCount} processing blocks.");
```

## RELATIONSHIPS

### Depends On

*   `[ILogger<PostResourceProcessingBlocksFactory>](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Blocks\PostResourceProcessingBlocksFactory.cs)`: For logging diagnostic messages.
*   `[StreamResourcePageMessage<PostItemMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: The input message containing page metadata and cancellation token.
*   `[PostItemMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Messages\PostItemMessage.md)`: The type of message produced by this factory.
*   `[JObject](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_Linq_JObject.htm)`: Represents a JSON object, used to hold individual resource items.
*   `[JArray](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_Linq_JArray.htm)`: Represents a JSON array, used to hold the collection of resource items from the JSON payload.
*   `[CancellationTokenSource](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtokensource)`: Used to check if processing should be stopped.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this factory to create processing blocks for streaming resources.

### See Also

*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: The interface this class likely implements, defining the contract for creating processing blocks.
*   `[PostItemMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Messages\PostItemMessage.md)`: The message structure representing an item to be posted.