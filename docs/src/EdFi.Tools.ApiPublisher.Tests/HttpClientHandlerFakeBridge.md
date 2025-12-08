# HttpClientHandlerFakeBridge

**Purpose**: A custom `HttpClientHandler` that intercepts HTTP requests and delegates their handling to a provided `IFakeHttpRequestHandler` for testing purposes.
**Architectural Role**: Test Utility / Mocking Framework Component
**Design Patterns**: Dependency Injection, Strategy (delegating request handling)
**Key Responsibilities**:
*   Intercepts outgoing `HttpRequestMessage` instances.
*   Routes requests to an `IFakeHttpRequestHandler` based on the HTTP method and URI.
*   Provides a mechanism for faking HTTP responses in unit tests.

## TECHNICAL DETAILS

### Dependencies

*   `System.Net.Http.HttpClientHandler`: Inherits from this base class to leverage existing `HttpClient` infrastructure.
*   `IFakeHttpRequestHandler`: An interface that defines the contract for handling fake HTTP requests. This class depends on an implementation of this interface to provide the actual fake responses.

### Thread Safety

This class is not inherently thread-safe. While `HttpClientHandler` itself is generally designed for reuse, the `SendAsync` method's reliance on the `_handler` instance means that concurrent calls to `SendAsync` on the same `HttpClientHandlerFakeBridge` instance could lead to race conditions if the `IFakeHttpRequestHandler` implementation is not thread-safe. In typical unit testing scenarios, a single instance of `HttpClientHandlerFakeBridge` is used per test, mitigating this risk.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `HttpClientHandlerFakeBridge` | Initializes a new instance of the `HttpClientHandlerFakeBridge` class. |
| `SendAsync` | Sends an HTTP request to the handler. |

## METHOD DOCUMENTATION

### `HttpClientHandlerFakeBridge(IFakeHttpRequestHandler handler)`
<!-- METHOD: HttpClientHandlerFakeBridge -->

**Purpose**: Initializes a new instance of the `HttpClientHandlerFakeBridge` class with a specific fake HTTP request handler.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| handler | `IFakeHttpRequestHandler` | The handler responsible for providing fake responses to HTTP requests. |

**Returns**: `void` - This is a constructor.

**Throws**:
- `ArgumentNullException`: If the provided `handler` is null.

**Example**:
```csharp
var fakeHandler = new MyFakeHttpRequestHandler(); // Assuming MyFakeHttpRequestHandler implements IFakeHttpRequestHandler
var bridge = new HttpClientHandlerFakeBridge(fakeHandler);
```

**Notes**:
- The `handler` parameter is crucial for defining how fake HTTP requests will be processed.

<!-- END_METHOD: HttpClientHandlerFakeBridge -->

### `protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)`
<!-- METHOD: SendAsync -->

**Purpose**: Overrides the base `SendAsync` method to intercept HTTP requests and delegate them to the configured `IFakeHttpRequestHandler`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| request | `HttpRequestMessage` | The HTTP request to send. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task<HttpResponseMessage>` - A task that represents the asynchronous operation, containing the `HttpResponseMessage` from the fake handler.

**Throws**:
- `NotSupportedException`: If the HTTP method of the request is not supported (e.g., not GET, PUT, POST, or DELETE).

**Example**:
```csharp
// This method is typically called internally by HttpClient
// Example of how it might be invoked within a test setup:
var fakeHandler = new MyFakeHttpRequestHandler();
var bridge = new HttpClientHandlerFakeBridge(fakeHandler);
var httpClient = new HttpClient(bridge);

// When httpClient.GetAsync(...) is called, SendAsync will be invoked.
var response = await httpClient.GetAsync("http://example.com/api/resource");
```

**Notes**:
- Logs the requested URL to the console for debugging.
- Constructs a `requestPath` string from the `RequestUri`.
- Supports GET, PUT, POST, and DELETE methods by calling the corresponding methods on the `_handler`.
- Uses `Task.FromResult` to wrap the synchronous return value of the `_handler` methods into a `Task<HttpResponseMessage>`.

<!-- END_METHOD: SendAsync -->

## USAGE EXAMPLES

### Basic Mocking Setup

This example demonstrates how to set up `HttpClientHandlerFakeBridge` to mock a GET request.

```csharp
// 1. Define your fake request handler implementation
public class MyFakeHttpRequestHandler : IFakeHttpRequestHandler
{
    public HttpResponseMessage Get(string requestPath, HttpRequestMessage request)
    {
        if (requestPath == "http://example.com/api/users/1")
        {
            return new HttpResponseMessage
            {
                StatusCode = System.Net.HttpStatusCode.OK,
                Content = new StringContent("{\"id\": 1, \"name\": \"John Doe\"}")
            };
        }
        return new HttpResponseMessage { StatusCode = System.Net.HttpStatusCode.NotFound };
    }

    public HttpResponseMessage Put(string requestPath, HttpRequestMessage request)
    {
        throw new NotImplementedException(); // Or implement as needed
    }

    public HttpResponseMessage Post(string requestPath, HttpRequestMessage request)
    {
        throw new NotImplementedException(); // Or implement as needed
    }

    public HttpResponseMessage Delete(string requestPath, HttpRequestMessage request)
    {
        throw new NotImplementedException(); // Or implement as needed
    }
}

// 2. In your test:
[Test]
public async Task Should_Get_User_Successfully()
{
    // Arrange
    var fakeHandler = new MyFakeHttpRequestHandler();
    var httpHandlerBridge = new HttpClientHandlerFakeBridge(fakeHandler);
    var httpClient = new HttpClient(httpHandlerBridge);

    // Act
    var response = await httpClient.GetAsync("http://example.com/api/users/1");

    // Assert
    Assert.That(response.StatusCode, Is.EqualTo(System.Net.HttpStatusCode.OK));
    var content = await response.Content.ReadAsStringAsync();
    Assert.That(content, Is.EqualTo("{\"id\": 1, \"name\": \"John Doe\"}"));
}
```

## RELATIONSHIPS

### Depends On

*   `IFakeHttpRequestHandler`: This interface defines the contract for handling fake HTTP requests. `HttpClientHandlerFakeBridge` delegates the actual request processing to an implementation of this interface.

### Used By

*   This class is typically used within the `EdFi.Tools.ApiPublisher.Tests` project to facilitate the testing of components that rely on `HttpClient`.

### See Also

*   `IFakeHttpRequestHandler`: The interface that defines the contract for custom request handling logic.
*   `HttpClient`: The .NET class for making HTTP requests, which this handler is designed to mock.