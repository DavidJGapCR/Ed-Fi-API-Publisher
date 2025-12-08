# ChangeResourceKeyProcessingBlocksFactory

- **Purpose**: Factory for creating processing blocks that handle the transformation of resource key change messages.
- **Architectural Role**: Factory / Service
- **Design Patterns**: Factory Method
- **Key Responsibilities**:
    - Parses JSON responses containing resource key changes.
    - Creates `GetItemForKeyChangeMessage` objects for each identified key change.
    - Manages cancellation requests during the processing of key change messages.
    - Detects and logs issues when the source API does not provide necessary key change information.

## TECHNICAL DETAILS

### Dependencies

This class relies on several external components to perform its function:

- **Newtonsoft.Json**: For parsing JSON data.
- **Microsoft.Extensions.Logging.ILogger**: For logging warnings and debug information.
- **EdFiApiConstants**: Provides constants for API-related properties and paths.
- **CancellationTokenSource**: Used for managing asynchronous cancellation.

### Error Handling

The factory handles a critical error scenario where the source API's response for key changes (`EdFiApiConstants.KeyChangesPathSuffix`) does not include the necessary old and new key values. In such cases:

1.  A warning is logged indicating the lack of support from the source API.
2.  A debug message is logged about gracefully canceling key change processing.
3.  The `CancellationSource` associated with the incoming message is signaled to cancel.
4.  The method returns `null` for the current item, effectively stopping further processing of key changes for that page.

## API REFERENCE

### `CreateProcessDataMessages`
<!-- METHOD: CreateProcessDataMessages -->

**Purpose**: Creates a sequence of `GetItemForKeyChangeMessage` objects from a JSON string representing resource key changes, respecting cancellation tokens.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| message | `StreamResourcePageMessage<GetItemForKeyChangeMessage>` | The incoming message containing resource URL, cancellation token, and other metadata. |
| json | `string` | The JSON string containing the resource key change data. |

**Returns**: `IEnumerable<GetItemForKeyChangeMessage>` - An enumerable collection of messages, each representing a resource key change to be processed. Returns an empty enumerable if cancellation is requested or if an error occurs during parsing or message creation.

**Notes**:
- This method is a generator (`yield return`), meaning it produces messages lazily as they are requested.
- It checks for cancellation at the beginning of the method and within the loop for each item.
- If the source API response is missing key value information, processing is canceled, and `null` is returned for the problematic item, leading to the termination of the enumeration.

<!-- END_METHOD: CreateProcessDataMessages -->

## USAGE EXAMPLES

### Processing Resource Key Changes

This example demonstrates how `ChangeResourceKeyProcessingBlocksFactory` might be used within a larger processing pipeline to handle resource key changes.

```csharp
// Assume 'apiClient' is an instance of EdFiApiClient and 'cancellationToken' is a CancellationToken
// Assume 'sourceApi' is configured to provide key change data

// Simulate receiving a page of key change data from the source API
var resourceUrl = "https://api.example.com/v1/educationStandards/keychanges";
var jsonKeyChanges = @"
[
    {
        ""id"": ""abc-123"",
        ""oldKeyValues"": { ""educationStandardId"": ""old-id-1"" },
        ""newKeyValues"": { ""educationStandardId"": ""new-id-1"" }
    },
    {
        ""id"": ""def-456"",
        ""oldKeyValues"": { ""educationStandardId"": ""old-id-2"" },
        ""newKeyValues"": { ""educationStandardId"": ""new-id-2"" }
    }
]";

var cancellationSource = new CancellationTokenSource();
var streamPageMessage = new StreamResourcePageMessage<GetItemForKeyChangeMessage>(
    resourceUrl,
    cancellationTokenSource.Token,
    new EdFiApiClient(null, null, null, null) // Dummy client for example
);

var factory = new ChangeResourceKeyProcessingBlocksFactory(_logger); // Assuming _logger is an ILogger instance

var keyChangeMessages = factory.CreateProcessDataMessages(streamPageMessage, jsonKeyChanges);

foreach (var message in keyChangeMessages)
{
    // Process each key change message
    Console.WriteLine($"Processing key change for resource: {message.ResourceUrl}");
    Console.WriteLine($"  Source ID: {message.SourceId}");
    Console.WriteLine($"  Old Key Values: {message.ExistingKeyValues}");
    Console.WriteLine($"  New Key Values: {message.NewKeyValues}");

    // In a real scenario, these messages would be passed to further processing blocks
    // to update the target API.
}

// Example of cancellation
cancellationSource.Cancel();
var keyChangeMessagesAfterCancel = factory.CreateProcessDataMessages(streamPageMessage, jsonKeyChanges);
var countAfterCancel = keyChangeMessagesAfterCancel.Count(); // This will be 0
Console.WriteLine($"Messages after cancellation: {countAfterCancel}");
```

### Handling Missing Key Value Data

This example illustrates how the factory handles a scenario where the source API fails to provide the necessary key value information.

```csharp
// Assume 'apiClient' is an instance of EdFiApiClient and 'cancellationToken' is a CancellationToken
// Assume 'sourceApi' is configured to provide key change data

var resourceUrl = "https://api.example.com/v1/educationStandards/keychanges";
var jsonMissingKeyChanges = @"
[
    {
        ""id"": ""abc-123"",
        // Missing 'oldKeyValues' and 'newKeyValues'
        ""someOtherProperty"": ""value""
    }
]";

var cancellationSource = new CancellationTokenSource();
var streamPageMessage = new StreamResourcePageMessage<GetItemForKeyChangeMessage>(
    resourceUrl,
    cancellationTokenSource.Token,
    new EdFiApiClient(null, null, null, null) // Dummy client for example
);

var factory = new ChangeResourceKeyProcessingBlocksFactory(_logger); // Assuming _logger is an ILogger instance

var keyChangeMessages = factory.CreateProcessDataMessages(streamPageMessage, jsonMissingKeyChanges);

// The foreach loop will not execute because the factory will cancel and yield break.
var messageCount = 0;
foreach (var message in keyChangeMessages)
{
    messageCount++;
    Console.WriteLine("This should not be printed.");
}

Console.WriteLine($"Processed {messageCount} key change messages."); // Output will be 0
Console.WriteLine($"Cancellation requested: {cancellationSource.IsCancellationRequested}"); // Output will be true
```

## RELATIONSHIPS

- **Depends On**:
    - `[StreamResourcePageMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: The input message type containing the data to be processed.
    - `[GetItemForKeyChangeMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Messages\GetItemForKeyChangeMessage.md)`: The output message type representing a single resource key change.
    - `[EdFiApiConstants](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\EdFiApiConstants.md)`: Provides constants for property names like `OldKeyValuesPropertyName` and `NewKeyValuesPropertyName`.
    - `[ILogger](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\ChangeResourceKeyProcessingBlocksFactory.md)`: Used for logging informational and error messages. (Note: The provided context doesn't specify the exact namespace for ILogger, assuming it's a standard logging interface).
    - `[CancellationTokenSource](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\ChangeResourceKeyProcessingBlocksFactory.md)`: Used to signal cancellation requests.

- **Used By**:
    - `[StreamResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this factory to obtain processing blocks for key change streams.

- **See Also**:
    - `[ChangeKeyMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Messages\ChangeKeyMessage.md)`: Related message type for key changes.
    - `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Potential message type for handling errors during processing.