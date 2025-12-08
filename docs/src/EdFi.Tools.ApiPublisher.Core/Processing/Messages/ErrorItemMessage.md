# ErrorItemMessage

## CLASS OVERVIEW

**Purpose**: Represents a structured message for reporting errors encountered during API publishing operations.
**Architectural Role**: Data Transfer Object (DTO) / Message
**Design Patterns**: None explicitly recognizable.
**Key Responsibilities**:
*   To encapsulate detailed information about an error, including the HTTP request details, response content, and any associated exceptions.
*   To provide a standardized format for error reporting across different processing stages.
*   To automatically record the timestamp of when the error occurred.

## TECHNICAL DETAILS

### Dependencies

This class has no significant external dependencies beyond standard .NET libraries and `Newtonsoft.Json.Linq`.

### Error Handling

This class is designed to *contain* error information rather than handle errors itself. The `Exception` property is intended to store the raw exception object that occurred.

## API REFERENCE

### Property Summary

| Property Name     | Type                               | Description                                                                                                                            |
|-------------------|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| `DateTime`        | `DateTime`                         | The date and time (UTC) when the error message was created.                                                                            |
| `Method`          | `string`                           | The HTTP method used for the request that resulted in the error (e.g., "POST", "PUT", "DELETE").                                     |
| `ResourceUrl`     | `string`                           | The URL of the resource that was being processed when the error occurred.                                                              |
| `Id`              | `string?`                          | An optional identifier for the specific item or resource that caused the error.                                                        |
| `Body`            | `JObject?`                         | An optional JSON object representing the request body sent to the API, useful for debugging.                                           |
| `ResponseStatus`  | `HttpStatusCode?`                  | The HTTP status code received from the API response, if available.                                                                     |
| `ResponseContent` | `string`                           | The raw content of the API response, which often contains detailed error messages from the server.                                     |
| `Exception`       | `Exception`                        | The exception object that was thrown during the processing of the request, providing technical details about the failure.              |

## METHOD DOCUMENTATION

### `ErrorItemMessage()`
<!-- METHOD: ErrorItemMessage -->

**Purpose**: Initializes a new instance of the `ErrorItemMessage` class, automatically setting the `DateTime` property to the current UTC time.

**Parameters**:
None

**Returns**: `ErrorItemMessage` - A new instance of the `ErrorItemMessage` class.

**Throws**:
None

**Example**:
```csharp
var errorItem = new ErrorItemMessage();
// errorItem.DateTime will be set to the current UTC time
```

**Notes**:
This is the default constructor.

<!-- END_METHOD: ErrorItemMessage -->

## USAGE EXAMPLES

### Basic Error Reporting

This example demonstrates how an `ErrorItemMessage` might be populated when an API request fails.

```csharp
try
{
    // Simulate an API call that fails
    var response = new HttpResponseMessage(HttpStatusCode.BadRequest)
    {
        Content = new StringContent("{\"message\": \"Invalid data provided.\"}")
    };

    // Assume some processing logic
    throw new HttpRequestException("API returned an error status.");

}
catch (HttpRequestException httpEx)
{
    var errorItem = new ErrorItemMessage
    {
        Method = "POST",
        ResourceUrl = "/api/v2/students",
        Id = "12345",
        ResponseStatus = HttpStatusCode.BadRequest,
        ResponseContent = "{\"message\": \"Invalid data provided.\"}",
        Exception = httpEx
    };

    // In a real scenario, this errorItem would be logged or sent to an error handling service.
    Console.WriteLine($"Error occurred at {errorItem.DateTime}: {errorItem.Exception.Message}");
}
```

## RELATIONSHIPS

### Depends On

*   `[Newtonsoft.Json.Linq.JObject](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Used to represent the JSON body of a request.
*   `[System.DateTime](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Used to record the timestamp of the error.
*   `[System.Net.HttpStatusCode](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Used to represent the HTTP status code of a response.
*   `[System.Exception](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Used to store the exception that occurred.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses `ErrorItemMessage` to report errors encountered during streaming resource processing.

### See Also

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Potentially related for versioning context in error reporting.