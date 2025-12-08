# FakeResponse Class

## Overview

**Purpose**: Provides static factory methods for creating fake `HttpResponseMessage` objects for use in testing.
**Architectural Role**: Test Utility / Mocking Helper
**Design Patterns**: Factory Method
**Key Responsibilities**:
*   Generate `HttpResponseMessage` instances with specific HTTP status codes.
*   Populate `HttpResponseMessage` content with JSON strings or serialized objects.
*   Provide a convenient way to create common HTTP responses for API simulation.

# FakeResponse Class

## Technical Details

### Dependencies

*   `Newtonsoft.Json`: Used for serializing C# objects into JSON strings for the response content.
*   `System.Net`: Provides `HttpStatusCode` and `HttpResponseMessage`.
*   `System.Net.Http`: Provides `HttpResponseMessage` and `StringContent`.
*   `System.Text`: Provides `Encoding` for specifying character encoding.

### Thread Safety

The static methods in `FakeResponse` are inherently thread-safe as they do not rely on any mutable shared state. Each call creates and returns a new `HttpResponseMessage` instance.

# API Reference

## Method Summary

| Method Name | Description |
|---|---|
| `OK(string content)` | Creates an `HttpResponseMessage` with `HttpStatusCode.OK` and the provided string content. |
| `OK(object data)` | Creates an `HttpResponseMessage` with `HttpStatusCode.OK` and JSON-serialized object data. |
| `NotFound()` | Creates an `HttpResponseMessage` with `HttpStatusCode.NotFound`. |

# Method Documentation

### `OK(string content)`
<!-- METHOD: OK -->

**Purpose**: Creates an `HttpResponseMessage` representing a successful HTTP request (200 OK) with specified string content, assuming UTF-8 encoding and JSON content type.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| content | `string` | The raw string content to be included in the response body. |

**Returns**: `HttpResponseMessage` - A new `HttpResponseMessage` instance with `HttpStatusCode.OK` and the provided content.

**Example**:
```csharp
var response = FakeResponse.OK("{\"message\": \"Success!\"}");
```

**Notes**:
*   The `Content-Type` header will be set to `application/json`.
*   The character encoding will be set to `UTF-8`.

<!-- END_METHOD: OK -->

### `OK(object data)`
<!-- METHOD: OK -->

**Purpose**: Creates an `HttpResponseMessage` representing a successful HTTP request (200 OK) by serializing a given object into a JSON string for the response body.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| data | `object` | The object to be serialized into JSON and used as the response content. |

**Returns**: `HttpResponseMessage` - A new `HttpResponseMessage` instance with `HttpStatusCode.OK` and JSON-serialized object data.

**Example**:
```csharp
var apiData = new { Id = 1, Name = "Example Resource" };
var response = FakeResponse.OK(apiData);
```

**Notes**:
*   Uses `MockRequests.SerializerSettings` for JSON serialization, ensuring consistency with other mock request configurations.
*   The `Content-Type` header will be set to `application/json`.
*   The character encoding will be set to `UTF-8`.

<!-- END_METHOD: OK -->

### `NotFound()`
<!-- METHOD: NotFound -->

**Purpose**: Creates an `HttpResponseMessage` representing a resource not found error (404 Not Found).

**Parameters**:
*None*

**Returns**: `HttpResponseMessage` - A new `HttpResponseMessage` instance with `HttpStatusCode.NotFound`.

**Example**:
```csharp
var response = FakeResponse.NotFound();
```

**Notes**:
*   This method creates a response with an empty body.

<!-- END_METHOD: NotFound -->

# HttpResponseMessageExtensions Class

## Overview

**Purpose**: Provides extension methods to enhance the functionality of `HttpResponseMessage` objects, primarily for adding headers.
**Architectural Role**: Test Utility / Mocking Helper (Extension Methods)
**Design Patterns**: None explicitly, but follows the Extension Method pattern.
**Key Responsibilities**:
*   Simplify the process of adding multiple headers to an `HttpResponseMessage`.

# Technical Details

### Dependencies

*   `System.Net.Http`: Provides `HttpResponseMessage`.

### Thread Safety

The `AppendHeaders` extension method is thread-safe as it operates on the `HttpResponseMessage` instance passed to it and does not introduce any shared mutable state.

# API Reference

## Method Summary

| Method Name | Description |
|---|---|
| `AppendHeaders(this HttpResponseMessage message, params (string, string)[] headers)` | Appends a collection of HTTP headers to the `HttpResponseMessage`. |

# Method Documentation

### `AppendHeaders(this HttpResponseMessage message, params (string, string)[] headers)`
<!-- METHOD: AppendHeaders -->

**Purpose**: Appends one or more HTTP headers to the `HttpResponseMessage`.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| message | `HttpResponseMessage` | The `HttpResponseMessage` instance to which headers will be appended. |
| headers | `params (string, string)[]` | A variable number of tuples, where each tuple contains a header name and its corresponding value. |

**Returns**: `HttpResponseMessage` - The modified `HttpResponseMessage` instance with the appended headers.

**Example**:
```csharp
var response = FakeResponse.OK("Some data")
                           .AppendHeaders(("X-Request-ID", "abc-123"), ("Cache-Control", "no-cache"));
```

**Notes**:
*   This method modifies the `Headers` collection of the provided `HttpResponseMessage`.

<!-- END_METHOD: AppendHeaders -->

# Usage Examples

## Creating Mock Responses for Tests

This class is primarily used within the `EdFi.Tools.ApiPublisher.Tests` project to simulate API responses during unit and integration testing.

### Simulating a Successful GET Request

```csharp
// In a test method:
var mockData = new { id = "123", name = "Sample Resource" };
var mockResponse = FakeResponse.OK(mockData);

// Assertions would then check mockResponse.StatusCode, mockResponse.Content, etc.
Assert.AreEqual(HttpStatusCode.OK, mockResponse.StatusCode);
var responseContent = await mockResponse.Content.ReadAsStringAsync();
Assert.IsTrue(responseContent.Contains("\"id\":\"123\""));
```

### Simulating a Resource Not Found

```csharp
// In a test method:
var notFoundResponse = FakeResponse.NotFound();

// Assertions:
Assert.AreEqual(HttpStatusCode.NotFound, notFoundResponse.StatusCode);
```

### Adding Custom Headers to a Response

```csharp
// In a test method:
var successResponseWithHeaders = FakeResponse.OK("Operation completed successfully.")
                                             .AppendHeaders(
                                                 ("X-RateLimit-Limit", "1000"),
                                                 ("X-RateLimit-Remaining", "999")
                                             );

// Assertions:
Assert.AreEqual(HttpStatusCode.OK, successResponseWithHeaders.StatusCode);
Assert.AreEqual("1000", successResponseWithHeaders.Headers.GetValues("X-RateLimit-Limit").FirstOrDefault());
Assert.AreEqual("999", successResponseWithHeaders.Headers.GetValues("X-RateLimit-Remaining").FirstOrDefault());
```

# Relationships

## Depends On

*   `[Newtonsoft.Json.JsonConvert](docs\src\EdFi.Tools.ApiPublisher.Tests\MockRequests.md)`: Used for serializing objects to JSON.
*   `[System.Net.HttpStatusCode](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Used to specify the HTTP status code of the response.
*   `[System.Net.Http.HttpResponseMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: The core type being created and manipulated.
*   `[System.Net.Http.StringContent](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Used to create the content of the `HttpResponseMessage`.
*   `[System.Text.Encoding](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Used to specify the character encoding for the response content.

## Used By

*   This class is primarily used by test classes within the `EdFi.Tools.ApiPublisher.Tests` project.

## See Also

*   `[MockRequests](docs\src\EdFi.Tools.ApiPublisher.Tests\MockRequests.md)`: Likely contains related mocking utilities.