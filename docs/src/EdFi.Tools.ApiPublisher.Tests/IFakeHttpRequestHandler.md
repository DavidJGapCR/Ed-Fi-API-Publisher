# IFakeHttpRequestHandler Interface

## CLASS OVERVIEW

**Purpose**: Defines a contract for handling fake HTTP requests, enabling test scenarios by simulating HTTP responses.
**Architectural Role**: Test Utility/Mocking Interface
**Design Patterns**: None explicitly, but facilitates the **Mock Object** pattern.
**Key Responsibilities**:
*   Provide access to simulated base and segment URLs.
*   Define methods for simulating common HTTP verbs (GET, POST, PUT, DELETE).
*   Allow for the configuration of responses to specific HTTP requests during testing.

## TECHNICAL DETAILS

### Dependencies

This interface does not have direct external code dependencies beyond the `System.Net.Http` namespace for `HttpResponseMessage`. Its implementation would typically depend on a mocking framework or custom test classes.

### Thread Safety

The interface itself is not inherently thread-safe. Thread safety would be a concern for any concrete implementation of this interface, depending on how it manages its internal state and handles concurrent requests.

## API REFERENCE

### Method Summary

| Method Signature | Description |
|---|---|
| `HttpResponseMessage Get(string url, HttpRequestMessage request)` | Simulates an HTTP GET request. |
| `HttpResponseMessage Post(string url, HttpRequestMessage request)` | Simulates an HTTP POST request. |
| `HttpResponseMessage Put(string url, HttpRequestMessage request)` | Simulates an HTTP PUT request. |
| `HttpResponseMessage Delete(string url, HttpRequestMessage request)` | Simulates an HTTP DELETE request. |

### Property Summary

| Property Name | Type | Description |
|---|---|---|
| `string BaseUrl` | `string` | Gets the base URL for the fake HTTP requests. |
| `string DataManagementUrlSegment` | `string` | Gets the URL segment for data management operations. |
| `string ChangeQueriesUrlSegment` | `string` | Gets the URL segment for change query operations. |

## METHOD DOCUMENTATION

### `HttpResponseMessage Get(string url, HttpRequestMessage request)`
<!-- METHOD: Get -->

**Purpose**: Simulates an HTTP GET request to a specified URL with the given request details.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `url` | `string` | The URL to which the GET request is directed. |
| `request` | `HttpRequestMessage` | The HTTP request message containing details like headers and content. |

**Returns**: `HttpResponseMessage` - A simulated HTTP response message.

**Throws**:
- No specific exceptions are defined by the interface. Implementations may throw exceptions based on their internal logic.

**Example**:
```csharp
// Assuming 'fakeHandler' is an instance implementing IFakeHttpRequestHandler
var request = new HttpRequestMessage(HttpMethod.Get, "http://example.com/api/resource/123");
HttpResponseMessage response = fakeHandler.Get("http://example.com/api/resource/123", request);
```

**Notes**:
- This method is intended for use in unit tests to mock the behavior of actual HTTP GET calls.
- The implementation of this method would typically return a pre-configured `HttpResponseMessage` based on the provided `url` and `request`.

<!-- END_METHOD: Get -->

### `HttpResponseMessage Post(string url, HttpRequestMessage request)`
<!-- METHOD: Post -->

**Purpose**: Simulates an HTTP POST request to a specified URL with the given request details.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `url` | `string` | The URL to which the POST request is directed. |
| `request` | `HttpRequestMessage` | The HTTP request message containing details like headers and content. |

**Returns**: `HttpResponseMessage` - A simulated HTTP response message.

**Throws**:
- No specific exceptions are defined by the interface. Implementations may throw exceptions based on their internal logic.

**Example**:
```csharp
// Assuming 'fakeHandler' is an instance implementing IFakeHttpRequestHandler
var request = new HttpRequestMessage(HttpMethod.Post, "http://example.com/api/resource");
request.Content = new StringContent("{\"name\": \"New Resource\"}");
HttpResponseMessage response = fakeHandler.Post("http://example.com/api/resource", request);
```

**Notes**:
- This method is intended for use in unit tests to mock the behavior of actual HTTP POST calls.
- The implementation of this method would typically return a pre-configured `HttpResponseMessage` based on the provided `url` and `request`.

<!-- END_METHOD: Post -->

### `HttpResponseMessage Put(string url, HttpRequestMessage request)`
<!-- METHOD: Put -->

**Purpose**: Simulates an HTTP PUT request to a specified URL with the given request details.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `url` | `string` | The URL to which the PUT request is directed. |
| `request` | `HttpRequestMessage` | The HTTP request message containing details like headers and content. |

**Returns**: `HttpResponseMessage` - A simulated HTTP response message.

**Throws**:
- No specific exceptions are defined by the interface. Implementations may throw exceptions based on their internal logic.

**Example**:
```csharp
// Assuming 'fakeHandler' is an instance implementing IFakeHttpRequestHandler
var request = new HttpRequestMessage(HttpMethod.Put, "http://example.com/api/resource/123");
request.Content = new StringContent("{\"name\": \"Updated Resource\"}");
HttpResponseMessage response = fakeHandler.Put("http://example.com/api/resource/123", request);
```

**Notes**:
- This method is intended for use in unit tests to mock the behavior of actual HTTP PUT calls.
- The implementation of this method would typically return a pre-configured `HttpResponseMessage` based on the provided `url` and `request`.

<!-- END_METHOD: Put -->

### `HttpResponseMessage Delete(string url, HttpRequestMessage request)`
<!-- METHOD: Delete -->

**Purpose**: Simulates an HTTP DELETE request to a specified URL with the given request details.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `url` | `string` | The URL to which the DELETE request is directed. |
| `request` | `HttpRequestMessage` | The HTTP request message containing details like headers and content. |

**Returns**: `HttpResponseMessage` - A simulated HTTP response message.

**Throws**:
- No specific exceptions are defined by the interface. Implementations may throw exceptions based on their internal logic.

**Example**:
```csharp
// Assuming 'fakeHandler' is an instance implementing IFakeHttpRequestHandler
var request = new HttpRequestMessage(HttpMethod.Delete, "http://example.com/api/resource/123");
HttpResponseMessage response = fakeHandler.Delete("http://example.com/api/resource/123", request);
```

**Notes**:
- This method is intended for use in unit tests to mock the behavior of actual HTTP DELETE calls.
- The implementation of this method would typically return a pre-configured `HttpResponseMessage` based on the provided `url` and `request`.

<!-- END_METHOD: Delete -->

## USAGE EXAMPLES

### Basic Mocking Setup

This example demonstrates how `IFakeHttpRequestHandler` might be used in a test to mock a simple GET request.

```csharp
using System.Net;
using System.Net.Http;
using Moq; // Assuming Moq is used for concrete implementation

// Assume a class that uses IFakeHttpRequestHandler
public class ApiService
{
    private readonly IFakeHttpRequestHandler _httpClient;

    public ApiService(IFakeHttpRequestHandler httpClient)
    {
        _httpClient = httpClient;
    }

    public string GetResource(string id)
    {
        var request = new HttpRequestMessage(HttpMethod.Get, $"{_httpClient.BaseUrl}/resources/{id}");
        var response = _httpClient.Get($"{_httpClient.BaseUrl}/resources/{id}", request);

        if (response.IsSuccessStatusCode)
        {
            return response.Content.ReadAsStringAsync().Result;
        }
        else
        {
            throw new HttpRequestException($"Failed to get resource: {response.StatusCode}");
        }
    }
}

// In a test:
[Test]
public void GetResource_WhenSuccess_ReturnsContent()
{
    // Arrange
    var mockHandler = new Mock<IFakeHttpRequestHandler>();
    var expectedContent = "{\"id\": \"123\", \"name\": \"Sample\"}";
    var responseMessage = new HttpResponseMessage(HttpStatusCode.OK)
    {
        Content = new StringContent(expectedContent)
    };

    mockHandler.Setup(h => h.Get(It.IsAny<string>(), It.IsAny<HttpRequestMessage>()))
               .Returns(responseMessage);
    mockHandler.SetupGet(h => h.BaseUrl).Returns("http://fakeapi.com");

    var apiService = new ApiService(mockHandler.Object);

    // Act
    string result = apiService.GetResource("123");

    // Assert
    Assert.AreEqual(expectedContent, result);
    mockHandler.Verify(h => h.Get("http://fakeapi.com/resources/123", It.IsAny<HttpRequestMessage>()), Times.Once);
}
```

## RELATIONSHIPS

### Depends On

*   `System.Net.Http.HttpRequestMessage`: Used as a parameter for request details.
*   `System.Net.Http.HttpResponseMessage`: Used as a return type to simulate HTTP responses.

### Used By

*   This interface is intended to be implemented by concrete classes that will be used within test scenarios. Its direct users are typically test classes or mocking frameworks.

### See Also

*   `[HttpResponseMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\HttpResponseMessage.md)`: For understanding the structure of simulated HTTP responses.