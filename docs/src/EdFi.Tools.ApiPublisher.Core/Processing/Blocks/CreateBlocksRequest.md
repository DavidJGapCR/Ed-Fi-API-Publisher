# CreateBlocksRequest Class

## CLASS OVERVIEW

**Purpose**: Represents a request object used to configure and initiate the creation of processing blocks for API data.
**Architectural Role**: Data Transfer Object (DTO) / Configuration Holder
**Design Patterns**: None explicitly recognized. This class primarily serves as a container for configuration parameters.
**Key Responsibilities**:
*   Aggregates configuration settings required for processing API data blocks.
*   Holds references to essential components like error handling mechanisms and JavaScript module factories.
*   Facilitates the passing of complex initialization data to block creation logic.

## TECHNICAL DETAILS

### Dependencies

This class depends on several other components to define the context for block creation:

*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Provides general configuration settings for the API publisher.
*   `[AuthorizationFailureHandling](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Specifies how to handle authorization failures during API operations.
*   `[ITargetBlock<ErrorItemMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: A dataflow block responsible for processing and handling error items.
*   `[Func<string>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: A delegate that acts as a factory for generating JavaScript modules, likely used for custom processing logic.

## API REFERENCE

### Property Summary

| Name                       | Type                               | Description                                                                                             |
| -------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `Options`                  | `Options`                          | Gets or sets the general configuration options for the API publisher.                                   |
| `AuthorizationFailureHandling` | `AuthorizationFailureHandling[]` | Gets or sets an array specifying how to handle authorization failures.                                  |
| `ErrorHandlingBlock`       | `ITargetBlock<ErrorItemMessage>`   | Gets or sets the dataflow block responsible for processing error items.                                 |
| `JavaScriptModuleFactory`  | `Func<string>`                     | Gets a factory function that produces JavaScript module content, used for custom processing logic.      |

## METHOD DOCUMENTATION

### `CreateBlocksRequest(Options options, AuthorizationFailureHandling[] authorizationFailureHandling, ITargetBlock<ErrorItemMessage> errorHandlingBlock, Func<string> javaScriptModuleFactory)`
<!-- METHOD: CreateBlocksRequest -->

**Purpose**: Initializes a new instance of the `CreateBlocksRequest` class with specified configuration and dependencies.

**Parameters**:
| Name | Type | Description |
|---|---|---|
| `options` | `Options` | The general configuration options for the API publisher. |
| `authorizationFailureHandling` | `AuthorizationFailureHandling[]` | An array specifying how to handle authorization failures. |
| `errorHandlingBlock` | `ITargetBlock<ErrorItemMessage>` | The dataflow block responsible for processing error items. |
| `javaScriptModuleFactory` | `Func<string>` | A factory function that produces JavaScript module content. |

**Returns**: `void` - This is a constructor and does not return a value.

**Throws**:
- None explicitly documented.

**Example**:
```csharp
// Assuming you have instances of Options, AuthorizationFailureHandling, ITargetBlock, and Func<string>
var options = new Options { /* ... */ };
var authFailures = new[] { AuthorizationFailureHandling.Retry };
var errorBlock = new ActionBlock<ErrorItemMessage>(msg => Console.WriteLine($"Error: {msg.Message}"));
Func<string> jsFactory = () => "console.log('Hello from JS module!');";

var request = new CreateBlocksRequest(options, authFailures, errorBlock, jsFactory);
```

**Notes**:
- This constructor is used to bundle all necessary parameters for creating processing blocks.

<!-- END_METHOD: CreateBlocksRequest -->

## USAGE EXAMPLES

### Basic Instantiation

This example demonstrates how to create an instance of `CreateBlocksRequest` with sample configuration.

```csharp
// Assume necessary using statements and definitions for Options, AuthorizationFailureHandling, etc.

// 1. Define configuration options
var publisherOptions = new Options
{
    ApiUrl = "https://api.example.com",
    ApiKey = "your-api-key",
    ApiSecret = "your-api-secret",
    Concurrency = 5
};

// 2. Define authorization failure handling strategy
var authHandling = new[] { AuthorizationFailureHandling.Skip };

// 3. Create an error handling block (e.g., logging errors)
var errorLoggingBlock = new ActionBlock<ErrorItemMessage>(async error =>
{
    Console.WriteLine($"[ERROR] Resource: {error.ResourceName}, Identifier: {error.Identifier}, Message: {error.Message}");
    // In a real scenario, you might log to a file, database, or a dedicated error queue.
    await Task.Delay(10); // Simulate async work
});

// 4. Define a JavaScript module factory (can be null if not used)
Func<string> jsModuleFactory = () =>
{
    // This function would typically return the content of a JavaScript file
    // that might be used for custom transformations or validations.
    return "function transform(data) { return data; }";
};

// 5. Create the CreateBlocksRequest instance
var createBlocksRequest = new CreateBlocksRequest(
    publisherOptions,
    authHandling,
    errorLoggingBlock,
    jsModuleFactory);

// This 'createBlocksRequest' object can now be passed to a service or factory
// responsible for building the actual processing pipeline.
Console.WriteLine("CreateBlocksRequest instance created successfully.");
```

## RELATIONSHIPS

### Depends On

*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Used to pass general configuration settings for the API publisher.
*   `[AuthorizationFailureHandling](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Used to specify the strategy for handling authorization failures.
*   `[ITargetBlock<ErrorItemMessage>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Represents the dataflow block that will receive and process error messages.
*   `[Func<string>](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: A delegate used as a factory to generate JavaScript module content.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses `CreateBlocksRequest` to configure and build the dataflow blocks for processing streaming resources.

### See Also

*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`
*   `[AuthorizationFailureHandling](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`