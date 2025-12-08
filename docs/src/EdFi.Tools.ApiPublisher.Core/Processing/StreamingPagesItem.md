# StreamingPagesItem

**Purpose**: Represents an item processed within a streaming pagination workflow, holding dependency information and a completion block for error reporting.
**Architectural Role**: Model/Data Transfer Object (DTO)
**Design Patterns**: Not explicitly implementing a common design pattern, but serves as a data carrier for asynchronous processing.
**Key Responsibilities**:
*   Stores information about the dependencies of a paginated item.
*   Provides a mechanism (`CompletionBlock`) to signal the completion status and potential errors of a processed item.

## TECHNICAL DETAILS

### Dependencies

This class has a direct dependency on `ErrorItemMessage` for reporting errors and `ISourceBlock<ErrorItemMessage>` from `System.Threading.Tasks.Dataflow` for asynchronous communication.

### Thread Safety

The class itself is a simple data holder and is not inherently thread-safe. Its thread safety depends on how instances are created and accessed by the calling asynchronous processing components.

## API REFERENCE

### Properties

| Name              | Type                               | Description                                                                                                                              |
| ----------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `DependencyPaths` | `string[]`                         | An array of strings representing the paths of dependencies associated with this paginated item.                                          |
| `CompletionBlock` | `ISourceBlock<ErrorItemMessage>` | A dataflow block that can be used to post `ErrorItemMessage` instances, signaling the completion status and any errors encountered during processing. |

## METHOD DOCUMENTATION

There are no public methods defined in this class.

## USAGE EXAMPLES

`StreamingPagesItem` is primarily used internally by the `EdFi.Tools.ApiPublisher.Core.Processing` components to manage the state and error reporting of paginated data processing.

```csharp
// Example of how a StreamingPagesItem might be created and used internally
// (This is a conceptual example, actual usage is within the processing pipeline)

// Assume 'errorBlock' is an ISourceBlock<ErrorItemMessage> configured elsewhere
ISourceBlock<ErrorItemMessage> errorBlock = new BufferBlock<ErrorItemMessage>();

var streamingItem = new StreamingPagesItem
{
    DependencyPaths = new string[] { "/resource1", "/resource2" },
    CompletionBlock = errorBlock
};

// Later, when processing is complete for this item, an error might be posted:
// streamingItem.CompletionBlock.Post(new ErrorItemMessage { /* ... error details ... */ });
```

## RELATIONSHIPS

**Depends On**:
*   `ErrorItemMessage` - Used to represent and communicate errors encountered during processing.
*   `ISourceBlock<ErrorItemMessage>` - A dataflow block interface from the TPL Dataflow library, used for asynchronous communication of completion status and errors.

**Used By**:
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)` - Likely uses `StreamingPagesItem` to manage the processing of individual pages or items within a paginated resource.

**See Also**:
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`