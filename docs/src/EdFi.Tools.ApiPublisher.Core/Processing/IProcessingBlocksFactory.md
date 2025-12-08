# IProcessingBlocksFactory<TProcessDataMessage> Interface

**Purpose**: Defines methods for integrating custom data processing into the pipeline.
**Architectural Role**: Factory / Service
**Design Patterns**: Factory Method
**Key Responsibilities**:
*   Provides a mechanism to create custom processing blocks for the data pipeline.
*   Defines how to transform raw page-level JSON into discrete processing messages.

## TECHNICAL DETAILS

### Dependencies
This interface relies on several types from the `EdFi.Tools.ApiPublisher.Core.Processing` and `EdFi.Tools.ApiPublisher.Core.Processing.Messages` namespaces, as well as the .NET Task Parallel Library (`System.Threading.Tasks.Dataflow`).

### Thread Safety
The implementation of this interface will determine its thread safety. Consumers should consult the specific implementation's documentation.

## API REFERENCE

### Method Summary
| Method | Description |
|---|---|
| `CreateProcessingBlocks` | Creates the blocks for use in the processing pipeline that receives the "process data" messages, and produces 0 or more `ErrorItemMessage` instances as output to the final stage of the whole pipeline (error publishing). |
| `CreateProcessDataMessages` | Creates the custom data processing message(s) from the supplied page-level JSON content. |

## METHOD DOCUMENTATION

### `CreateProcessingBlocks`
<!-- METHOD: CreateProcessingBlocks -->

**Purpose**: Creates the blocks for use in the processing pipeline that receives the "process data" messages, and produces 0 or more `ErrorItemMessage` instances as output to the final stage of the whole pipeline (error publishing).

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `createBlocksRequest` | `CreateBlocksRequest` | An object containing the necessary context and configuration for creating the processing blocks. |

**Returns**: `(ITargetBlock<TProcessDataMessage>, ISourceBlock<ErrorItemMessage>)` - A tuple containing the input target block for `TProcessDataMessage` and the output source block for `ErrorItemMessage` instances.

**Example**:
```csharp
// Assuming 'factory' is an instance of a class implementing IProcessingBlocksFactory<MyProcessDataMessage>
var request = new CreateBlocksRequest(/* ... */);
var (inputBlock, errorBlock) = factory.CreateProcessingBlocks(request);

// inputBlock can now be linked to upstream producers
// errorBlock can be linked to downstream error handling
```

**Notes**:
*   This method is responsible for setting up the core data processing stages within the pipeline.
*   The returned `ITargetBlock<TProcessDataMessage>` is where messages intended for custom processing will be sent.
*   The returned `ISourceBlock<ErrorItemMessage>` will emit any errors encountered during the custom processing stages.

<!-- END_METHOD: CreateProcessingBlocks -->

### `CreateProcessDataMessages`
<!-- METHOD: CreateProcessDataMessages -->

**Purpose**: Creates the custom data processing message(s) from the supplied page-level JSON content.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `message` | `StreamResourcePageMessage<TProcessDataMessage>` | The message containing the context of the current streaming resource, including metadata about the page. |
| `json` | `string` | The JSON payload for the current page of data. |

**Returns**: `IEnumerable<TProcessDataMessage>` - An enumerable of 0 or more messages representing the data to be processed. Each message should be of type `TProcessDataMessage`.

**Example**:
```csharp
// Assuming 'factory' is an instance of a class implementing IProcessingBlocksFactory<MyProcessDataMessage>
var pageMessage = new StreamResourcePageMessage<MyProcessDataMessage>(/* ... */);
var jsonContent = @"{ ""data"": [ { ""id"": 1, ""name"": ""Item 1"" } ] }";

var processMessages = factory.CreateProcessDataMessages(pageMessage, jsonContent);

foreach (var msg in processMessages)
{
    // Process each message
}
```

**Notes**:
*   This method is crucial for deserializing and transforming raw JSON into structured messages that the processing pipeline can handle.
*   Implementations should handle potential JSON parsing errors gracefully, potentially by returning no messages or logging errors.
*   The `StreamResourcePageMessage` provides context, such as the resource endpoint and pagination details, which might be useful during message creation.

<!-- END_METHOD: CreateProcessDataMessages -->

## USAGE EXAMPLES

### Integrating Custom Processing Logic

This interface is designed to allow external systems or custom logic to be injected into the Ed-Fi API Publisher's processing pipeline. A typical scenario involves:

1.  **Implementing `IProcessingBlocksFactory<TProcessDataMessage>`**: Create a concrete class that implements this interface. This class will define how to:
    *   Create specific `Dataflow` blocks (e.g., `TransformBlock`, `ActionBlock`) that perform the custom processing.
    *   Define how to convert a page of JSON data into the `TProcessDataMessage` objects that these custom blocks will consume.

2.  **Registering the Factory**: The custom factory implementation needs to be registered with the dependency injection container used by the API Publisher.

3.  **Pipeline Configuration**: The API Publisher will then use the registered factory to obtain the processing blocks and integrate them into its overall data flow.

```csharp
// Example of a custom implementation (simplified)
public class MyCustomProcessingFactory : IProcessingBlocksFactory<MyCustomDataMessage>
{
    public (ITargetBlock<MyCustomDataMessage>, ISourceBlock<ErrorItemMessage>) CreateProcessingBlocks(CreateBlocksRequest createBlocksRequest)
    {
        // Example: A block that transforms data and potentially creates errors
        var transformBlock = new TransformBlock<MyCustomDataMessage, MyCustomDataMessage>(async msg =>
        {
            // Custom processing logic here...
            if (msg.SomeProperty == "invalid")
            {
                // In a real scenario, you'd likely have a separate error reporting mechanism
                // or return a specific error message type. For simplicity, we'll just log.
                Console.WriteLine($"Error processing message: {msg.Id}");
                return null; // Or handle error reporting via a dedicated error block
            }
            return msg; // Return processed message
        });

        // For this example, we'll create a dummy error block.
        // A real implementation would link the transformBlock's potential errors to this.
        var bufferBlock = new BufferBlock<ErrorItemMessage>();

        return (transformBlock, bufferBlock);
    }

    public IEnumerable<MyCustomDataMessage> CreateProcessDataMessages(StreamResourcePageMessage<MyCustomDataMessage> message, string json)
    {
        // Example: Deserialize JSON into MyCustomDataMessage objects
        var pageData = System.Text.Json.JsonSerializer.Deserialize<PageData<MyCustomDataMessage>>(json);
        return pageData.Data.Select(item =>
        {
            // Potentially enrich the message with context from 'message'
            item.SourceEndpoint = message.ResourceEndpoint;
            return item;
        });
    }
}

// Helper classes for the example
public class MyCustomDataMessage
{
    public int Id { get; set; }
    public string SomeProperty { get; set; }
    public string SourceEndpoint { get; set; }
}

public class PageData<T>
{
    public List<T> Data { get; set; }
}
```

## RELATIONSHIPS

### Depends On
*   `[CreateBlocksRequest](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\CreateBlocksRequest.md)`: Used as input to `CreateProcessingBlocks` to provide context for block creation.
*   `[StreamResourcePageMessage<TProcessDataMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: Used as input to `CreateProcessDataMessages` to provide context about the current data page.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: The type of messages produced by the error output block created by `CreateProcessingBlocks`.
*   `[ITargetBlock<TProcessDataMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\ITargetBlock.md)`: The input block type for custom processing messages.
*   `[ISourceBlock<ErrorItemMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\ISourceBlock.md)`: The output block type for error messages.
*   `[System.Collections.Generic.IEnumerable<T>]`: Used for the return type of `CreateProcessDataMessages`.
*   `[System.Threading.Tasks.Dataflow.ITargetBlock<T>]`: Used for defining the input end of a dataflow block.
*   `[System.Threading.Tasks.Dataflow.ISourceBlock<T>]`: Used for defining the output end of a dataflow block.

### Used By
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses an implementation of this factory to build and integrate custom processing stages into its pipeline.

### See Also
*   `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: The interface being documented.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Represents an error encountered during processing.
*   `[StreamResourcePageMessage<TProcessDataMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: Represents a page of data being streamed.