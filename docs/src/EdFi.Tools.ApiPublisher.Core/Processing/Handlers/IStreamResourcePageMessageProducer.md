# IStreamResourcePageMessageProducer Interface

## CLASS OVERVIEW

**Purpose**: Defines a contract for producing messages representing pages of streamed resource data.
**Architectural Role**: Producer/Service Interface
**Design Patterns**: Strategy (the `createProcessDataMessages` delegate allows for pluggable message creation logic)
**Key Responsibilities**:
*   Abstracting the process of generating page-level messages from a raw stream message.
*   Facilitating the creation of individual data processing messages from a page of data.
*   Providing a mechanism for integrating with an error handling pipeline.

## TECHNICAL DETAILS

### Dependencies

This interface relies on several other components to fulfill its contract:

*   `EdFi.Tools.ApiPublisher.Core.Configuration.Options`: Provides configuration settings for the API publisher, likely influencing how data is streamed and processed.
*   `EdFi.Tools.ApiPublisher.Core.Processing.Messages.StreamResourceMessage`: Represents the initial message containing information about the resource to be streamed.
*   `EdFi.Tools.ApiPublisher.Core.Processing.Messages.StreamResourcePageMessage<TProcessDataMessage>`: The type of message produced, representing a page of data ready for processing.
*   `EdFi.Tools.ApiPublisher.Core.Processing.Messages.ErrorItemMessage`: Used for reporting errors encountered during the message production process.
*   `System.Threading.CancellationToken`: For cooperative cancellation of the asynchronous operation.
*   `System.Threading.Tasks.Dataflow.ITargetBlock<ErrorItemMessage>`: A dataflow block used to send error messages to a downstream consumer.
*   `System.Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>>`: A delegate that defines the logic for transforming a `StreamResourcePageMessage` into a collection of `TProcessDataMessage` items.

### Error Handling

The interface explicitly includes an `ITargetBlock<ErrorItemMessage>` parameter, indicating that implementations are expected to report any errors encountered during message production by sending `ErrorItemMessage` instances to this block.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `ProduceMessagesAsync<TProcessDataMessage>` | Asynchronously produces a collection of `StreamResourcePageMessage<TProcessDataMessage>` instances from a given `StreamResourceMessage`. |

## METHOD DOCUMENTATION

### `Task<IEnumerable<StreamResourcePageMessage<TProcessDataMessage>>> ProduceMessagesAsync<TProcessDataMessage>(StreamResourceMessage message, Options options, ITargetBlock<ErrorItemMessage> errorHandlingBlock, Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>> createProcessDataMessages, CancellationToken cancellationToken)`
<!-- METHOD: ProduceMessagesAsync -->

**Purpose**: Asynchronously produces a collection of `StreamResourcePageMessage<TProcessDataMessage>` instances from a given `StreamResourceMessage`, transforming the raw page data into specific process data messages.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `message` | `StreamResourceMessage` | The initial message containing details about the resource to be streamed. |
| `options` | `Options` | The configuration options for the API publisher, which may influence streaming and processing behavior. |
| `errorHandlingBlock` | `ITargetBlock<ErrorItemMessage>` | A dataflow target block to which any encountered error messages should be posted. |
| `createProcessDataMessages` | `Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>>` | A delegate responsible for converting a `StreamResourcePageMessage` into a collection of specific `TProcessDataMessage` items. The delegate receives the page message and a resource endpoint URL. |
| `cancellationToken` | `CancellationToken` | A token to signal cancellation of the asynchronous operation. |

**Returns**: `Task<IEnumerable<StreamResourcePageMessage<TProcessDataMessage>>>` - A task that, when completed, yields an enumerable collection of `StreamResourcePageMessage<TProcessDataMessage>` instances.

**Throws**:
- `OperationCanceledException`: If the `cancellationToken` is signaled before the operation completes.
- Other exceptions may be thrown depending on the underlying streaming and processing logic.

**Example**:
```csharp
// Assuming 'producer' is an instance of a class implementing IStreamResourcePageMessageProducer
// and 'streamMessage', 'apiOptions', 'errorBlock', and 'messageConverter' are appropriately initialized.

var pageMessages = await producer.ProduceMessagesAsync<MyProcessData>(
    streamMessage,
    apiOptions,
    errorBlock,
    (page, endpoint) => {
        // Custom logic to convert page data into MyProcessData items
        var processDataItems = new List<MyProcessData>();
        // ... populate processDataItems from page.Data ...
        return processDataItems;
    },
    cancellationTokenSource.Token);

// pageMessages now contains a collection of StreamResourcePageMessage<MyProcessData>
```

**Notes**:
- Implementations of this interface are responsible for fetching data in pages from the source API, potentially handling pagination logic.
- The `createProcessDataMessages` delegate is crucial for defining how raw page data is transformed into actionable messages for downstream processing.
- Error reporting to the `errorHandlingBlock` is a key aspect of robust implementation.

<!-- END_METHOD: ProduceMessagesAsync -->

## USAGE EXAMPLES

### Basic Streaming and Message Production

This example illustrates how a consumer might use an implementation of `IStreamResourcePageMessageProducer` to obtain messages for processing.

```csharp
using EdFi.Tools.ApiPublisher.Core.Configuration;
using EdFi.Tools.ApiPublisher.Core.Processing.Handlers;
using EdFi.Tools.ApiPublisher.Core.Processing.Messages;
using System.Threading.Tasks.Dataflow;
using System.Threading;
using System;
using System.Collections.Generic;

// Assume these are defined elsewhere:
// - MyStreamResourceProducer: An implementation of IStreamResourcePageMessageProducer
// - MyProcessData: The specific data type for processing
// - ApiPublisherSettings: Configuration object
// - CancellationTokenSource: For cancellation

public class ExampleUsage
{
    public async Task ProcessStreamedData(
        MyStreamResourceProducer producer,
        StreamResourceMessage streamMessage,
        ApiPublisherSettings settings,
        CancellationToken cancellationToken)
    {
        var errorBlock = new ActionBlock<ErrorItemMessage>(async error =>
        {
            Console.Error.WriteLine($"Error processing resource: {error.Message}");
            // Handle error, e.g., log it, retry, etc.
        });

        var options = new Options
        {
            // Populate options from settings
            ApiUrl = settings.ApiUrl,
            EducationOrganizationId = settings.EducationOrganizationId
            // ... other relevant options
        };

        // Define the logic to convert a page of data into MyProcessData items
        Func<StreamResourcePageMessage<MyProcessData>, string, IEnumerable<MyProcessData>> messageConverter =
            (pageMessage, endpoint) =>
            {
                Console.WriteLine($"Converting page for resource: {endpoint}");
                var processDataItems = new List<MyProcessData>();
                // Example: Assuming pageMessage.Data is a JsonDocument or similar
                // and MyProcessData can be deserialized from it.
                // In a real scenario, this would involve parsing and mapping.
                // For demonstration, let's assume a simple mapping.
                // processDataItems.Add(new MyProcessData { /* ... from pageMessage.Data ... */ });
                return processDataItems;
            };

        try
        {
            var pageMessages = await producer.ProduceMessagesAsync<MyProcessData>(
                streamMessage,
                options,
                errorBlock,
                messageConverter,
                cancellationToken);

            // Now 'pageMessages' can be used by a downstream processor
            foreach (var page in pageMessages)
            {
                Console.WriteLine($"Produced page message with {page.ProcessDataMessages.Count()} items.");
                // Further processing of 'page' or 'page.ProcessDataMessages'
            }
        }
        catch (OperationCanceledException)
        {
            Console.WriteLine("Operation was cancelled.");
        }
        catch (Exception ex)
        {
            Console.Error.WriteLine($"An unexpected error occurred: {ex.Message}");
            // Handle other potential exceptions
        }
        finally
        {
            // Ensure the error block is completed if necessary
            errorBlock.Complete();
            await errorBlock.Completion;
        }
    }
}

// Placeholder for MyProcessData and MyStreamResourceProducer for compilation
public class MyProcessData { }
public class MyStreamResourceProducer : IStreamResourcePageMessageProducer
{
    public Task<IEnumerable<StreamResourcePageMessage<TProcessDataMessage>>> ProduceMessagesAsync<TProcessDataMessage>(StreamResourceMessage message, Options options, ITargetBlock<ErrorItemMessage> errorHandlingBlock, Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>> createProcessDataMessages, CancellationToken cancellationToken)
    {
        // Dummy implementation for example
        var page = new StreamResourcePageMessage<TProcessDataMessage>
        {
            ProcessDataMessages = createProcessDataMessages(new StreamResourcePageMessage<TProcessDataMessage>(), "dummy/endpoint")
        };
        return Task.FromResult<IEnumerable<StreamResourcePageMessage<TProcessDataMessage>>>(new[] { page });
    }
}

public class StreamResourceMessage { } // Placeholder
public class Options { public string ApiUrl { get; set; } public int EducationOrganizationId { get; set; } } // Placeholder
public class ApiPublisherSettings { public string ApiUrl { get; set; } public int EducationOrganizationId { get; set; } } // Placeholder
public class ErrorItemMessage { public string Message { get; set; } } // Placeholder
```

## RELATIONSHIPS

**Depends On**:
*   `[StreamResourceMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourceMessage.md)`: Represents the input message containing details about the resource to be streamed.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Provides configuration settings that influence the streaming and processing behavior.
*   `[ITargetBlock<ErrorItemMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: A dataflow block used for reporting errors encountered during message production.
*   `[StreamResourcePageMessage<TProcessDataMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`: The type of message produced, representing a page of data ready for processing.
*   `[Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>>]`: A delegate used to define the custom logic for converting a page message into specific process data messages.
*   `[CancellationToken]`: Used for cooperative cancellation of the asynchronous operation.

**Used By**:
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This interface is likely used by a processor that orchestrates the streaming of resources, delegating the page message production to implementations of this interface.

**See Also**:
*   `[StreamResourceMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourceMessage.md)`
*   `[StreamResourcePageMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.md)`
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`