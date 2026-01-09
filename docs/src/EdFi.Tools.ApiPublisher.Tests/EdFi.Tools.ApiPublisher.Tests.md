## File: MockRateLimitingMethod.cs

### 1. OVERVIEW
- **Purpose**: Provides a mock implementation for testing rate limiting logic.
- **Architectural Role**: Test Utility
- **Key Responsibilities**:
    - Simulates rate-limited execution of an asynchronous operation.
    - Returns a successful HTTP response after a simulated delay.
- **Design Patterns**: Decorator (implicitly, by wrapping `IRateLimiting`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Polly.RateLimit.IRateLimiting<HttpResponseMessage>`
- **Error Handling**: Relies on the underlying `IRateLimiting` implementation for error handling.
- **Performance**: Introduces a 100ms delay to simulate execution time.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `ExecuteAsync(int id = 0)` | Executes a simulated operation with rate limiting. |

### 4. MAIN METHODS
- **Signature**: `Task<HttpResponseMessage> ExecuteAsync(int id = 0)`
- **Purpose**: Executes a simulated operation, applying rate limiting and returning a mock HTTP response.
- **Key Parameters**:
    - `id`: An integer identifier (defaults to 0).
- **Returns**: An awaitable `Task` that resolves to an `HttpResponseMessage` indicating successful execution.

### 5. RELATIONSHIPS
- **Depends On**: [`IRateLimiting`](../EdFi.Tools.ApiPublisher.Core/Configuration/IRateLimiting.md)
- **Used By**: None

## File: MockRequests.cs

### 1. OVERVIEW
- **Purpose**: Provides extension methods for configuring fake HTTP request handlers to simulate API responses for testing purposes.
- **Architectural Role**: Test Utility
- **Key Responsibilities**:
    - Mocking GET and POST requests with various status codes and response bodies.
    - Simulating specific API endpoints like resource counts and dependencies.
    - Configuring responses for different API versions.
- **Design Patterns**: Extension Methods

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `FakeResponse`, `IFakeHttpRequestHandler`, `HttpStatusCode`, `HttpRequestMessage`, `JObject`, `Regex`, `Encoding`, `IDictionary`.
- **Error Handling**: Returns `FakeResponse.NotFound()` for specific scenarios. Handles various `HttpStatusCode` values for simulated responses.
- **Performance**: Not applicable in a testing context.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `NotFound(this IFakeHttpClientHandler fakeRequestHandler, string url)` | Mocks a GET request to return a 404 Not Found response. |
| `RequestMatchesParameters(HttpRequestMessage request, IDictionary<string, string> parameters)` | Checks if the query parameters of an HttpRequestMessage match the provided dictionary. |
| `PostResource(this IFakeHttpRequestHandler fakeRequestHandler, string url, params HttpStatusCode[] responseCodes)` | Mocks POST requests to a given URL, allowing for a sequence of HTTP status codes. |
| `PostResource(this IFakeHttpRequestHandler fakeRequestHandler, string url, params (HttpStatusCode, JObject)[] responses)` | Mocks POST requests to a given URL, allowing for a sequence of HTTP status codes and JSON bodies. |
| `ResourceCount(this IFakeHttpRequestHandler fakeRequestHandler, string resourcePath = null, int responseTotalCountHeader = 10)` | Mocks a GET request to return a response with a "Total-Count" header. |
| `HasTotalCountParameter(HttpRequestMessage request)` | Checks if the "totalCount" query parameter is present and set to "true". |
| `Dependencies(this IFakeHttpRequestHandler fakeRequestHandler)` | Mocks a GET request to the dependencies endpoint, returning GraphML data. |
| `Dependencies(this IFakeHttpRequestHandler fakeRequestHandler, string resourcePath)` | Mocks a GET request to the dependencies endpoint for a specific resource, returning GraphML data. |
| `ApiVersionMetadata(this IFakeHttpRequestHandler fakeRequestHandler, string apiVersion = "5.2", string edfiVersion = "3.3.0-a")` | Mocks a GET request to the root API endpoint, returning version metadata. |

### 4. MAIN METHODS
- **Signature**: `PostResource(this IFakeHttpRequestHandler fakeRequestHandler, string url, params HttpStatusCode[] responseCodes)`
- **Purpose**: Configures a fake HTTP handler to simulate POST requests to a specified URL with a sequence of HTTP status codes.
- **Key Parameters**:
    - `url`: The URL to match for the POST request.
    - `responseCodes`: An array of `HttpStatusCode` values to be returned sequentially.
- **Returns**: The `IFakeHttpRequestHandler` instance for further chaining.

- **Signature**: `ResourceCount(this IFakeHttpRequestHandler fakeRequestHandler, string resourcePath = null, int responseTotalCountHeader = 10)`
- **Purpose**: Configures a fake HTTP handler to simulate a GET request for resource counts, including a "Total-Count" header.
- **Key Parameters**:
    - `resourcePath`: Optional path of the resource to count.
    - `responseTotalCountHeader`: The value for the "Total-Count" header.
- **Returns**: The `IFakeHttpRequestHandler` instance for further chaining.

- **Signature**: `ApiVersionMetadata(this IFakeHttpRequestHandler fakeRequestHandler, string apiVersion = "5.2", string edfiVersion = "3.3.0-a")`
- **Purpose**: Configures a fake HTTP handler to simulate a GET request to the API root, returning version information.
- **Key Parameters**:
    - `apiVersion`: The API version string.
    - `edfiVersion`: The Ed-Fi data model version string.
- **Returns**: The `IFakeHttpRequestHandler` instance for further chaining.

### 5. RELATIONSHIPS
- **Depends On**: [`FakeResponse`](FakeResponse.md), [`IFakeHttpRequestHandler`](IFakeHttpRequestHandler.md), [`Version`](../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md), [`Iso8601UtcDateOnlyConverter`](Serialization/Iso8601UtcDateOnlyConverter.md), [`using`](../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md)
- **Used By**: Not specified in the provided code.

---

### 1. OVERVIEW
- **Purpose**: Provides extension methods for configuring fake HTTP request handlers to simulate API responses for testing purposes.
- **Architectural Role**: Test Utility
- **Key Responsibilities**:
    - Mocking API endpoints for version metadata, OAuth tokens, and snapshot data.
    - Configuring base URLs and URL segments for the fake request handler.
- **Design Patterns**: Extension Methods

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IFakeHttpRequestHandler`, `FakeResponse`, `Snapshot`, `Newtonsoft.Json.JsonConvert`, `Newtonsoft.Json.Linq.JObject`, `Microsoft.VisualStudio.TestTools.UnitTesting.A`
- **Error Handling**: Primarily relies on `FakeResponse.NotFound()` for simulating 404 errors.
- **Performance**: Not applicable, as this is for test mocking.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| ApiVersionMetadataUrls | Mocks the API version metadata endpoint. |
| OAuthToken | Mocks the OAuth token endpoint. |
| SeparateAuthServiceToken | Mocks a separate authentication service token endpoint. |
| Snapshots | Mocks the snapshots endpoint with provided data. |
| SnapshotsEmpty | Mocks the snapshots endpoint to return an empty array. |
| SnapshotsNotFound | Mocks the snapshots endpoint to return a 404 Not Found. |
| LegacySnapshotsNotFound | Mocks a legacy snapshots endpoint to return a 404 Not Found. |
| AvailableChangeVersions | Mocks the available change versions endpoint. |
| SetBaseUrl | Configures the base URL for the fake request handler. |
| SetDataManagementUrlSegment | Configures the data management URL segment. |
| SetChangeQueriesUrlSegment | Configures the change queries URL segment. |

### 4. MAIN METHODS
- **Signature**: `IFakeHttpRequestHandler ApiVersionMetadataUrls(this IFakeHttpRequestHandler fakeRequestHandler, string apiVersion, string edfiVersion, Dictionary<string, string> urls)`
- **Purpose**: Configures the fake request handler to return API version metadata.
- **Key Parameters**: `apiVersion`, `edfiVersion`, `urls`
- **Returns**: The configured `IFakeHttpRequestHandler`.

- **Signature**: `IFakeHttpRequestHandler OAuthToken(this IFakeHttpRequestHandler fakeRequestHandler)`
- **Purpose**: Configures the fake request handler to return a mock OAuth token.
- **Key Parameters**: None
- **Returns**: The configured `IFakeHttpRequestHandler`.

- **Signature**: `IFakeHttpRequestHandler Snapshots(this IFakeHttpRequestHandler fakeRequestHandler, Snapshot[] data)`
- **Purpose**: Configures the fake request handler to return mock snapshot data.
- **Key Parameters**: `data` (an array of `Snapshot` objects)
- **Returns**: The configured `IFakeHttpRequestHandler`.

### 5. RELATIONSHIPS
- **Depends On**: [`Snapshot`](Models/Snapshot.md), [`FakeResponse`](FakeResponse.md), [`IFakeHttpRequestHandler`](IFakeHttpRequestHandler.md), [`Version`](../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md), [`Iso8601UtcDateOnlyConverter`](Serialization/Iso8601UtcDateOnlyConverter.md), [`using`](../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md)
- **Used By**: Unknown

## File: FakeResponse.cs

### 1. OVERVIEW
- **Purpose**: Provides utility methods for creating fake `HttpResponseMessage` objects for testing purposes.
- **Architectural Role**: Test Utility
- **Key Responsibilities**:
    - Generate `HttpResponseMessage` with OK status and JSON content.
    - Generate `HttpResponseMessage` with NotFound status.
    - Extend `HttpResponseMessage` to append headers.
- **Design Patterns**: Factory Method (for creating `HttpResponseMessage`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Newtonsoft.Json`, `System.Net`, `System.Net.Http`, `System.Text`
- **Error Handling**: Not explicitly defined, relies on underlying .NET and Newtonsoft.Json error handling.
- **Performance**: N/A (test utility)

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `FakeResponse.OK(string content)` | Creates an `HttpResponseMessage` with `HttpStatusCode.OK` and the provided string content as JSON. |
| `FakeResponse.OK(object data)` | Creates an `HttpResponseMessage` with `HttpStatusCode.OK` and serialized JSON content from the provided object. |
| `FakeResponse.NotFound()` | Creates an `HttpResponseMessage` with `HttpStatusCode.NotFound`. |
| `HttpResponseMessageExtensions.AppendHeaders(this HttpResponseMessage message, params (string, string)[] headers)` | Appends a collection of key-value pair headers to an `HttpResponseMessage`. |

### 4. MAIN METHODS
- **Signature**: `HttpResponseMessage OK(object data)`
- **Purpose**: Creates a successful HTTP response with JSON content serialized from a given object.
- **Key Parameters**: `object data`: The object to serialize into JSON content.
- **Returns**: `HttpResponseMessage`: An `HttpResponseMessage` with `HttpStatusCode.OK` and JSON content.

- **Signature**: `HttpResponseMessage AppendHeaders(this HttpResponseMessage message, params (string, string)[] headers)`
- **Purpose**: Adds custom headers to an existing `HttpResponseMessage`.
- **Key Parameters**:
    - `HttpResponseMessage message`: The message to append headers to.
    - `params (string, string)[] headers`: A variable number of header key-value tuples.
- **Returns**: `HttpResponseMessage`: The modified `HttpResponseMessage` with appended headers.

### 5. RELATIONSHIPS
- **Depends On**: [`MockRequests`](MockRequests.md)
- **Used By**: [`Version`](../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md), [`using`](../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md)

## File: HttpClientHandlerFakeBridge.cs

### 1. OVERVIEW
- **Purpose**: This class acts as a bridge to mock `HttpClientHandler` behavior for testing purposes.
- **Architectural Role**: Test Utility
- **Key Responsibilities**: Intercepts HTTP requests, delegates handling to an `IFakeHttpRequestHandler`, and returns mock `HttpResponseMessage` objects.
- **Design Patterns**: Decorator (implicitly, by extending `HttpClientHandler` and delegating)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IFakeHttpRequestHandler`
- **Error Handling**: Throws `NotSupportedException` for unhandled HTTP methods.
- **Performance**: Designed for testing, performance is not a primary concern.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `HttpClientHandlerFakeBridge(IFakeHttpRequestHandler handler)` | Initializes the fake handler with a specific request handler. |
| `SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)` | Overrides the base method to intercept and mock HTTP requests. |

### 4. MAIN METHODS
- **Signature**: `Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)`
- **Purpose**: Intercepts outgoing HTTP requests and routes them to the appropriate fake handler method based on the HTTP verb.
- **Key Parameters**:
    - `request`: The outgoing `HttpRequestMessage` to be handled.
    - `cancellationToken`: A token to monitor for cancellation requests.
- **Returns**: A `Task` that resolves to an `HttpResponseMessage` representing the mocked response.

### 5. RELATIONSHIPS
- **Depends On**: [`IFakeHttpRequestHandler`](IFakeHttpRequestHandler.md)
- **Used By**: None explicitly listed in the provided context.

## File: IFakeHttpRequestHandler.cs

### 1. OVERVIEW
- **Purpose**: Defines an interface for faking HTTP requests for testing purposes.
- **Architectural Role**: Test Utility
- **Key Responsibilities**:
    - Mocking HTTP request methods (GET, POST, PUT, DELETE).
    - Providing configurable URL segments for test scenarios.
- **Design Patterns**: Interface

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `System.Net.Http.HttpResponseMessage`
- **Error Handling**: Not explicitly defined in the interface.
- **Performance**: N/A (Test utility)

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `Get` | Mocks an HTTP GET request. |
| `Post` | Mocks an HTTP POST request. |
| `Put` | Mocks an HTTP PUT request. |
| `Delete` | Mocks an HTTP DELETE request. |

### 4. MAIN METHODS
- **Signature**: `HttpResponseMessage Get(string url, HttpRequestMessage request)`
- **Purpose**: Mocks an HTTP GET request to a specified URL.
- **Key Parameters**:
    - `url`: The URL to request.
    - `request`: The HTTP request message.
- **Returns**: A mocked `HttpResponseMessage`.

- **Signature**: `HttpResponseMessage Post(string url, HttpRequestMessage request)`
- **Purpose**: Mocks an HTTP POST request to a specified URL.
- **Key Parameters**:
    - `url`: The URL to request.
    - `request`: The HTTP request message.
- **Returns**: A mocked `HttpResponseMessage`.

- **Signature**: `HttpResponseMessage Put(string url, HttpRequestMessage request)`
- **Purpose**: Mocks an HTTP PUT request to a specified URL.
- **Key Parameters**:
    - `url`: The URL to request.
    - `request`: The HTTP request message.
- **Returns**: A mocked `HttpResponseMessage`.

- **Signature**: `HttpResponseMessage Delete(string url, HttpRequestMessage request)`
- **Purpose**: Mocks an HTTP DELETE request to a specified URL.
- **Key Parameters**:
    - `url`: The URL to request.
    - `request`: The HTTP request message.
- **Returns**: A mocked `HttpResponseMessage`.

### 5. RELATIONSHIPS
- **Depends On**: `System.Net.Http.HttpRequestMessage`, `System.Net.Http.HttpResponseMessage`
- **Used By**: Not explicitly defined in the provided context.