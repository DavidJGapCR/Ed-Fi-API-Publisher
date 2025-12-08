# IErrorPublisher Interface

## CLASS OVERVIEW

**Purpose**: Defines a contract for publishing errors encountered during API publishing operations.
**Architectural Role**: Service Interface
**Design Patterns**: None explicitly. Implements the Strategy pattern implicitly by allowing different implementations for publishing errors.
**Key Responsibilities**:
*   Publishing a collection of error messages.
*   Providing a mechanism to retrieve the count of published errors.

## TECHNICAL DETAILS

### Dependencies

This interface depends on `ErrorItemMessage` for the type of messages it publishes.

### Error Handling

Implementations of this interface are responsible for handling the persistence or transmission of error information. The specific error handling strategy is determined by the concrete implementation.

## API REFERENCE

### Method Summary

| Method Signature | Description |
|---|---|
| `Task PublishErrorsAsync(ErrorItemMessage[] messages)` | Asynchronously publishes a batch of error messages. |
| `long GetPublishedErrorCount()` | Retrieves the total count of errors that have been published. |

## METHOD DOCUMENTATION

### `Task PublishErrorsAsync(ErrorItemMessage[] messages)`
<!-- METHOD: PublishErrorsAsync -->

**Purpose**: Asynchronously publishes a collection of `ErrorItemMessage` objects. This method is intended to be used to report errors that occur during the API publishing process.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| messages | `ErrorItemMessage[]` | An array of `ErrorItemMessage` objects representing the errors to be published. |

**Returns**: `Task` - A task that represents the asynchronous operation.

**Throws**:
- `ArgumentNullException`: If the `messages` array is null.
- `Exception`: Implementations may throw exceptions if there are issues publishing the errors (e.g., network issues, database errors).

**Example**:
```csharp
// Assuming 'errorPublisher' is an instance of a class implementing IErrorPublisher
var errorsToPublish = new ErrorItemMessage[]
{
    new ErrorItemMessage { Resource = "Students", ErrorCode = "E1001", Message = "Invalid student identifier." },
    new ErrorItemMessage { Resource = "Courses", ErrorCode = "E2005", Message = "Course code already exists." }
};

await errorPublisher.PublishErrorsAsync(errorsToPublish);
```

**Notes**:
- The specific destination and format of the published errors are determined by the concrete implementation of this interface.
- This method should be designed to handle potentially large volumes of errors efficiently.

<!-- END_METHOD: PublishErrorsAsync -->

### `long GetPublishedErrorCount()`
<!-- METHOD: GetPublishedErrorCount -->

**Purpose**: Retrieves the total number of errors that have been successfully published by this error publisher.

**Parameters**:
None

**Returns**: `long` - The total count of published errors.

**Example**:
```csharp
// Assuming 'errorPublisher' is an instance of a class implementing IErrorPublisher
long publishedCount = errorPublisher.GetPublishedErrorCount();
Console.WriteLine($"Total errors published: {publishedCount}");
```

**Notes**:
- This method provides a way to monitor the volume of errors encountered and reported.
- The count should reflect errors that have been successfully processed and published, not necessarily errors that are still pending or failed to publish.

<!-- END_METHOD: GetPublishedErrorCount -->

## USAGE EXAMPLES

### Basic Error Publishing

This example demonstrates how to use an implementation of `IErrorPublisher` to report errors.

```csharp
// Assume 'MyErrorPublisher' is a concrete implementation of IErrorPublisher
IErrorPublisher errorPublisher = new MyErrorPublisher();

var errors = new ErrorItemMessage[]
{
    new ErrorItemMessage { Resource = "EdFi.Ods.Api.Controllers.StudentsController", ErrorCode = "400", Message = "Invalid request payload for student." },
    new ErrorItemMessage { Resource = "EdFi.Ods.Api.Controllers.CoursesController", ErrorCode = "404", Message = "Course with ID 'XYZ' not found." }
};

await errorPublisher.PublishErrorsAsync(errors);

long count = errorPublisher.GetPublishedErrorCount();
Console.WriteLine($"Successfully published {count} errors.");
```

## RELATIONSHIPS

### Depends On
- `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Represents a single error item that can be published.

### Used By
- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses `IErrorPublisher` to report errors encountered during resource processing.

### See Also
- `[IErrorPublisher](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IErrorPublisher.md)`: The interface itself.