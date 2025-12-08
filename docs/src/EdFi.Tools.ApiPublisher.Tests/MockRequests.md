# MockRequests

- **Purpose**: Provides extension methods for configuring fake HTTP request handlers, primarily used for mocking API responses in tests.
- **Architectural Role**: Test Utility / Mocking Framework Extension
- **Design Patterns**: Extension Methods, Fluent Interface (for chaining responses)
- **Key Responsibilities**:
    - Define mock responses for various HTTP methods (GET, POST).
    - Configure specific status codes and response bodies for mocked requests.
    - Support sequential response configurations for repeated calls.
    - Mock specific API endpoints and query parameters.

## TECHNICAL DETAILS

### Dependencies

This class relies heavily on the `FakeItEasy` mocking library to define and configure mock objects. It also uses `Newtonsoft.Json` for handling JSON response bodies and `System.Net.Http` for `HttpRequestMessage` and `HttpResponseMessage`.

### Error Handling

The `CreateMessageWithAppropriateBody` helper method within `PostResource` handles the creation of error responses (4xx and 5xx status codes) by returning a default JSON error message.

## API REFERENCE

### Method Summary Table

| Method | Description |
|---|---|
| `NotFound(this IFakeHttpClientHandler fakeRequestHandler, string url)` | Configures the fake request handler to return a 404 Not Found response for a specific URL. |
| `PostResource(this IFakeHttpRequestHandler fakeRequestHandler, string url, params HttpStatusCode[] responseCodes)` | Configures the fake request handler to return a sequence of HTTP status codes for POST requests to a given URL. |
| `PostResource(this IFakeHttpRequestHandler fakeRequestHandler, string url, params (HttpStatusCode, JObject)[] responses)` | Configures the fake request handler to return a sequence of HTTP status codes and JSON bodies for POST requests to a given URL. |
| `ResourceCount(this IFakeHttpRequestHandler fakeRequestHandler, string resourcePath = null, int responseTotalCountHeader = 10)` | Configures the fake request handler to return a 200 OK response with a "Total-Count" header for GET requests, optionally targeting a specific resource path. |
| `Dependencies(this IFakeHttpRequestHandler fakeRequestHandler)` | Configures the fake request handler to return a GraphML representation of dependencies for GET requests to the dependencies endpoint. |
| `Dependencies(this IFakeHttpRequestHandler fakeRequestHandler, string resourcePath)` | Configures the fake request handler to return a GraphML representation of dependencies for a specific resource path for GET requests to the dependencies endpoint. |
| `ApiVersionMetadata(this IFakeHttpRequestHandler fakeRequestHandler, string apiVersion = "5.2", string edfiVersion = "3.3.0-a")` | Configures the fake request handler to return API version metadata for GET requests to the root endpoint. |

## METHOD DOCUMENTATION

### `NotFound(this IFakeHttpClientHandler fakeRequestHandler, string url)`
<!-- METHOD: NotFound -->

**Purpose**: Configures the fake request handler to return a 404 Not Found response for a specific URL.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpClientHandler` | The fake HTTP client handler to configure. |
| `url` | `string` | The URL for which to mock a 404 response. |

**Returns**: `void` - This is an extension method and does not return a value.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpClientHandler>();
fakeHandler.NotFound("/api/v5/students/123");

// When fakeHandler.Get("/api/v5/students/123", ...) is called, it will return a 404.
```

**Notes**:
- This method is commented out in the provided code snippet. It's likely intended for use in tests where a specific resource is expected to be not found.

<!-- END_METHOD: NotFound -->

### `RequestMatchesParameters(HttpRequestMessage request, IDictionary<string, string> parameters)`
<!-- METHOD: RequestMatchesParameters -->

**Purpose**: Determines if the query parameters of an `HttpRequestMessage` match a given dictionary of expected parameters.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `request` | `HttpRequestMessage` | The HTTP request message to inspect. |
| `parameters` | `IDictionary<string, string>` | A dictionary of key-value pairs representing the expected query parameters. |

**Returns**: `bool` - `true` if all parameters match, `false` otherwise.

**Example**:
```csharp
var request = new HttpRequestMessage(HttpMethod.Get, "http://example.com/api/data?id=1&name=test");
var expectedParams = new Dictionary<string, string>
{
    { "id", "1" },
    { "name", "test" }
};

bool matches = MockRequests.RequestMatchesParameters(request, expectedParams); // matches will be true
```

**Notes**:
- This is a private helper method.
- It handles cases where `parameters` is null, returning `true`.
- It parses the query string from the `RequestUri`.

<!-- END_METHOD: RequestMatchesParameters -->

### `PostResource(this IFakeHttpRequestHandler fakeRequestHandler, string url, params HttpStatusCode[] responseCodes)`
<!-- METHOD: PostResource -->

**Purpose**: Configures the fake request handler to return a sequence of HTTP status codes for POST requests to a given URL.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake HTTP client handler to configure. |
| `url` | `string` | The URL to match for POST requests. Can be a direct match or a regex pattern. |
| `responseCodes` | `params HttpStatusCode[]` | A variable number of HTTP status codes to return sequentially for matching POST requests. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake HTTP request handler, allowing for fluent chaining.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
fakeHandler.PostResource("/api/v5/students", HttpStatusCode.Created, HttpStatusCode.BadRequest);

// First POST to /api/v5/students will return 201 Created.
// Second POST to /api/v5/students will return 400 Bad Request.
```

**Notes**:
- Uses `FakeItEasy`'s `A.CallTo` and `Matches` to intercept POST requests.
- Supports regex matching for the URL.
- The `CreateMessageWithAppropriateBody` helper creates a default JSON error message for 4xx/5xx status codes.

<!-- END_METHOD: PostResource -->

### `PostResource(this IFakeHttpRequestHandler fakeRequestHandler, string url, params (HttpStatusCode, JObject)[] responses)`
<!-- METHOD: PostResource -->

**Purpose**: Configures the fake request handler to return a sequence of HTTP status codes and JSON bodies for POST requests to a given URL.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake HTTP client handler to configure. |
| `url` | `string` | The URL to match for POST requests. Can be a direct match or a regex pattern. |
| `responses` | `params (HttpStatusCode, JObject)[]` | A variable number of tuples, each containing an `HttpStatusCode` and a `JObject` representing the response body, to return sequentially for matching POST requests. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake HTTP request handler, allowing for fluent chaining.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
var successBody = JObject.Parse("{ 'id': '123' }");
var errorBody = JObject.Parse("{ 'message': 'Invalid data' }");

fakeHandler.PostResource("/api/v5/schools", (HttpStatusCode.Created, successBody), (HttpStatusCode.BadRequest, errorBody));

// First POST to /api/v5/schools will return 201 Created with the success body.
// Second POST to /api/v5/schools will return 400 Bad Request with the error body.
```

**Notes**:
- Uses `FakeItEasy`'s `A.CallTo` and `Matches` to intercept POST requests.
- Supports regex matching for the URL.
- The `CreateMessageWithAppropriateBody` helper serializes the provided `JObject` into the response content.

<!-- END_METHOD: PostResource -->

### `ResourceCount(this IFakeHttpRequestHandler fakeRequestHandler, string resourcePath = null, int responseTotalCountHeader = 10)`
<!-- METHOD: ResourceCount -->

**Purpose**: Configures the fake request handler to return a 200 OK response with a "Total-Count" header for GET requests, optionally targeting a specific resource path.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake HTTP client handler to configure. |
| `resourcePath` | `string` | An optional path to a specific resource. If provided, the mock will only apply to GET requests to this resource path. If null, it applies to any GET request. |
| `responseTotalCountHeader` | `int` | The value to set for the "Total-Count" header in the response. Defaults to 10. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake HTTP request handler, allowing for fluent chaining.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
fakeHandler.ResourceCount("/api/v5/students", responseTotalCountHeader: 50);

// A GET request to "/api/v5/students?totalCount=true" will return 200 OK with "Total-Count: 50".
```

**Notes**:
- This method specifically mocks GET requests that include the `totalCount=true` query parameter.
- It constructs the full URL to match if `resourcePath` is provided.

<!-- END_METHOD: ResourceCount -->

### `HasTotalCountParameter(HttpRequestMessage request)`
<!-- METHOD: HasTotalCountParameter -->

**Purpose**: A private helper method to check if an `HttpRequestMessage` contains the `totalCount=true` query parameter.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `request` | `HttpRequestMessage` | The HTTP request message to inspect. |

**Returns**: `bool` - `true` if the `totalCount` parameter is present and set to "true", `false` otherwise.

**Example**:
```csharp
// This is a private helper and not intended for direct external use.
// Example of internal usage:
// var queryString = request.RequestUri.ParseQueryString();
// return queryString["totalCount"] == "true";
```

**Notes**:
- This is a private helper method.

<!-- END_METHOD: HasTotalCountParameter -->

### `Dependencies(this IFakeHttpRequestHandler fakeRequestHandler)`
<!-- METHOD: Dependencies -->

**Purpose**: Configures the fake request handler to return a GraphML representation of dependencies for GET requests to the dependencies endpoint.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake HTTP client handler to configure. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake HTTP request handler, allowing for fluent chaining.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpClientHandler>();
fakeHandler.Dependencies();

// A GET request to "/api/v5/metadata/Ed-Fi/dependencies" will return a GraphML string.
```

**Notes**:
- Assumes a default GraphML structure is available via `TestData.Dependencies.GraphML()`.
- Mocks GET requests to the specific URL: `${fakeRequestHandler.BaseUrl}/metadata/${fakeRequestHandler.DataManagementUrlSegment}/dependencies`.

<!-- END_METHOD: Dependencies -->

### `Dependencies(this IFakeHttpRequestHandler fakeRequestHandler, string resourcePath)`
<!-- METHOD: Dependencies -->

**Purpose**: Configures the fake request handler to return a GraphML representation of dependencies for a specific resource path for GET requests to the dependencies endpoint.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake HTTP client handler to configure. |
| `resourcePath` | `string` | The specific resource path for which to generate a GraphML dependency representation. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake HTTP request handler, allowing for fluent chaining.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpClientHandler>();
fakeHandler.Dependencies("/api/v5/students");

// A GET request to "/api/v5/metadata/Ed-Fi/dependencies" will return a GraphML string
// containing a node for "/api/v5/students".
```

**Notes**:
- Mocks GET requests to the specific URL: `${fakeRequestHandler.BaseUrl}/metadata/${fakeRequestHandler.DataManagementUrlSegment}/dependencies`.
- Generates a simple GraphML with a single node representing the provided `resourcePath`.

<!-- END_METHOD: Dependencies -->

### `ApiVersionMetadata(this IFakeHttpRequestHandler fakeRequestHandler, string apiVersion = "5.2", string edfiVersion = "3.3.0-a")`
<!-- METHOD: ApiVersionMetadata -->

**Purpose**: Configures the fake request handler to return API version metadata for GET requests to the root endpoint.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake HTTP client handler to configure. |
| `apiVersion` | `string` | The API version string to return in the metadata. Defaults to "5.2". |
| `edfiVersion` | `string` | The Ed-Fi version string to return in the metadata. Defaults to "3.3.0-a". |

**Returns**: `IFakeHttpRequestHandler` - The configured fake HTTP request handler, allowing for fluent chaining.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpClientHandler>();
fakeHandler.ApiVersionMetadata(apiVersion: "6.0", edfiVersion: "4.0.0");

// A GET request to "/" will return a JSON object with version and dataModels information.
```

**Notes**:
- Mocks GET requests to the root URL: `${fakeRequestHandler.BaseUrl}/`.
- Returns a JSON object containing `version` and `dataModels` properties.

<!-- END_METHOD: ApiVersionMetadata -->

## USAGE EXAMPLES

### Mocking a Successful Resource POST with Response Body

This example demonstrates how to mock a POST request that returns a 201 Created status code and a specific JSON response body.

```csharp
// Assume fakeHandler is an instance of IFakeHttpRequestHandler
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();

// Define the expected response body
var successResponse = JObject.Parse(@"{
    ""id"": ""a1b2c3d4-e5f6-7890-1234-567890abcdef"",
    ""message"": ""Resource created successfully""
}");

// Configure the mock to return 201 Created with the successResponse for POST requests to "/api/v5/resources"
fakeHandler.PostResource("/api/v5/resources", (HttpStatusCode.Created, successResponse));

// Now, when a client makes a POST request to "/api/v5/resources" using this fakeHandler,
// it will receive the configured response.
```

### Mocking Sequential Responses for Resource Retrieval

This example shows how to configure a mock to return different status codes for subsequent calls to the same endpoint, simulating scenarios like initial creation followed by an update or error.

```csharp
// Assume fakeHandler is an instance of IFakeHttpRequestHandler
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();

// Configure the mock for POST requests to "/api/v5/items"
// First call will return 201 Created, subsequent calls will return 409 Conflict.
fakeHandler.PostResource("/api/v5/items", HttpStatusCode.Created, HttpStatusCode.Conflict);

// First POST to "/api/v5/items" will result in a 201 Created response.
// Second POST to "/api/v5/items" will result in a 409 Conflict response.
```

### Mocking a Resource Count Endpoint

This example demonstrates how to mock a GET request to an endpoint that returns a total count of resources, often used for pagination.

```csharp
// Assume fakeHandler is an instance of IFakeHttpRequestHandler
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();

// Configure the mock for GET requests to "/api/v5/users" with a total count of 100.
fakeHandler.ResourceCount("/api/v5/users", responseTotalCountHeader: 100);

// When a GET request is made to "/api/v5/users?totalCount=true",
// the response will have a "Total-Count: 100" header and an empty JSON array "[]".
```

## RELATIONSHIPS

### Depends On

- `[FakeItEasy](https://github.com/FakeItEasy/FakeItEasy)`: A mocking library used for creating fake objects and configuring their behavior.
- `[Newtonsoft.Json.Linq.JObject](https://www.newtonsoft.com/json)`: Used for constructing and serializing JSON response bodies.
- `[System.Net.Http.HttpRequestMessage](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httprequestmessage)`: Represents an HTTP request.
- `[System.Net.Http.HttpResponseMessage](https://learn.microsoft.com/en-us/dotnet/api/system.net.http.httpresponsemessage)`: Represents an HTTP response.
- `[System.Text.Encoding](https://learn.microsoft.com/en-us/dotnet/api/system.text.encoding)`: Used for specifying the encoding of the response content.
- `[System.Text.RegularExpressions.Regex](https://learn.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex)`: Used for pattern matching URLs.
- `[IFakeHttpClientHandler](docs\src\EdFi.Tools.ApiPublisher.Tests\IFakeHttpRequestHandler.md)`: An interface representing a fake HTTP client handler, which these extension methods operate on.
- `[FakeResponse](docs\src\EdFi.Tools.ApiPublisher.Tests\FakeResponse.md)`: A helper class for creating common fake HTTP responses.

### Used By

- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This class likely uses `MockRequests` to set up mock HTTP handlers for testing the streaming resource processing logic.

### See Also

- `[FakeResponse](docs\src\EdFi.Tools.ApiPublisher.Tests\FakeResponse.md)`: For creating predefined fake HTTP responses.
- `[IFakeHttpClientHandler](docs\src\EdFi.Tools.ApiPublisher.Tests\IFakeHttpRequestHandler.md)`: The interface that these extension methods extend.

---

# MockRequests

**Purpose**: Provides extension methods for `IFakeHttpRequestHandler` to mock various API responses for testing purposes.
**Architectural Role**: Test Utility / Mocking Helper
**Design Patterns**: Mocking Framework Extensions
**Key Responsibilities**:
*   Configures fake HTTP request handlers to return predefined responses for specific API endpoints.
*   Simulates different API behaviors, including successful responses, not found errors, and token retrieval.
*   Facilitates the creation of isolated and repeatable integration tests for the API Publisher.

## TECHNICAL DETAILS

### Dependencies
*   `A` (from FakeItEasy): Used for setting up assertions and method call expectations on the `IFakeHttpRequestHandler`.
*   `FakeResponse`: A helper class to construct fake HTTP responses.
*   `JObject`: From Newtonsoft.Json, used for serializing dictionary objects into JSON.
*   `JsonConvert`: From Newtonsoft.Json, used for serializing objects into JSON strings.
*   `Snapshot`: Represents a snapshot object used in API responses.
*   `IFakeHttpRequestHandler`: The interface being extended, representing a mock HTTP request handler.

### Thread Safety
The methods in this class are designed for use within test contexts and are not intended for use in multi-threaded production environments. Each method configures a mock object, and the thread safety of the underlying mocking framework should be considered if these mocks are shared across threads in a test.

## API REFERENCE

### Method Summary Table

| Method Name                | Description                                                                                             |
| -------------------------- | ------------------------------------------------------------------------------------------------------- |
| `ApiVersionMetadataUrls`   | Mocks the API version metadata endpoint to return specific API and Ed-Fi versions, along with URLs.     |
| `OAuthToken`               | Mocks the OAuth token endpoint to return a fake access token.                                           |
| `SeparateAuthServiceToken` | Mocks a separate authentication service token endpoint to return a fake access token.                   |
| `Snapshots`                | Mocks the snapshots endpoint to return a list of provided snapshot data.                                |
| `SnapshotsEmpty`           | Mocks the snapshots endpoint to return an empty list of snapshots.                                      |
| `SnapshotsNotFound`        | Mocks the snapshots endpoint to return a "Not Found" response.                                          |
| `LegacySnapshotsNotFound`  | Mocks the legacy snapshots endpoint to return a "Not Found" response.                                   |
| `AvailableChangeVersions`  | Mocks the available change versions endpoint to return the newest available change version.             |
| `SetBaseUrl`               | Configures the `BaseUrl` property of the `IFakeHttpRequestHandler`.                                     |
| `SetDataManagementUrlSegment` | Configures the `DataManagementUrlSegment` property of the `IFakeHttpRequestHandler`.                    |
| `SetChangeQueriesUrlSegment` | Configures the `ChangeQueriesUrlSegment` property of the `IFakeHttpRequestHandler`.                     |

## METHOD DOCUMENTATION

### `ApiVersionMetadataUrls`
<!-- METHOD: ApiVersionMetadataUrls -->

**Purpose**: Mocks the API version metadata endpoint to return specific API and Ed-Fi versions, along with URLs.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake request handler to configure. |
| `apiVersion` | `string` | The version of the API. |
| `edfiVersion` | `string` | The version of the Ed-Fi data model. |
| `urls` | `Dictionary<string, string>` | A dictionary of URL mappings for the API. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake request handler.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
var urls = new Dictionary<string, string>
{
    { "metadata", "/metadata/v3" },
    { "data", "/data/v3" }
};
fakeHandler.ApiVersionMetadataUrls("v3", "3.3.0", urls);
```

**Notes**:
*   This method configures a GET request to the root URL (`/`).
*   The response body is a JSON object containing `version`, `dataModels`, and `urls`.

<!-- END_METHOD: ApiVersionMetadataUrls -->

### `OAuthToken`
<!-- METHOD: OAuthToken -->

**Purpose**: Mocks the OAuth token endpoint to return a fake access token.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake request handler to configure. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake request handler.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
fakeHandler.OAuthToken();
```

**Notes**:
*   This method configures a POST request to the `/oauth/token` endpoint.
*   The response body is a JSON object containing an `access_token`.

<!-- END_METHOD: OAuthToken -->

### `SeparateAuthServiceToken`
<!-- METHOD: SeparateAuthServiceToken -->

**Purpose**: Mocks a separate authentication service token endpoint to return a fake access token.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake request handler to configure. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake request handler.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
fakeHandler.SeparateAuthServiceToken();
```

**Notes**:
*   This method configures a POST request to the `SourceAuthenticateServiceUrl` endpoint.
*   The response body is a JSON object containing an `access_token`.

<!-- END_METHOD: SeparateAuthServiceToken -->

### `Snapshots`
<!-- METHOD: Snapshots -->

**Purpose**: Mocks the snapshots endpoint to return a list of provided snapshot data.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake request handler to configure. |
| `data` | `Snapshot[]` | An array of `Snapshot` objects to return. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake request handler.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
var snapshots = new Snapshot[] { new Snapshot { Id = "1", Name = "Snapshot1" } };
fakeHandler.Snapshots(snapshots);
```

**Notes**:
*   This method configures a GET request to the `/snapshots` endpoint, relative to the `ChangeQueriesUrlSegment`.
*   The response body is a JSON array of the provided `Snapshot` objects.

<!-- END_METHOD: Snapshots -->

### `SnapshotsEmpty`
<!-- METHOD: SnapshotsEmpty -->

**Purpose**: Mocks the snapshots endpoint to return an empty list of snapshots.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake request handler to configure. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake request handler.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
fakeHandler.SnapshotsEmpty();
```

**Notes**:
*   This method configures a GET request to the `/snapshots` endpoint, relative to the `ChangeQueriesUrlSegment`.
*   The response body is an empty JSON array (`[]`).

<!-- END_METHOD: SnapshotsEmpty -->

### `SnapshotsNotFound`
<!-- METHOD: SnapshotsNotFound -->

**Purpose**: Mocks the snapshots endpoint to return a "Not Found" response.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake request handler to configure. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake request handler.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
fakeHandler.SnapshotsNotFound();
```

**Notes**:
*   This method configures a GET request to the `/snapshots` endpoint, relative to the `ChangeQueriesUrlSegment`.
*   The response is a `FakeResponse.NotFound()`.

<!-- END_METHOD: SnapshotsNotFound -->

### `LegacySnapshotsNotFound`
<!-- METHOD: LegacySnapshotsNotFound -->

**Purpose**: Mocks the legacy snapshots endpoint to return a "Not Found" response.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake request handler to configure. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake request handler.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
fakeHandler.LegacySnapshotsNotFound();
```

**Notes**:
*   This method configures a GET request to the `/publishing/snapshots` endpoint, relative to the `DataManagementUrlSegment`.
*   The response is a `FakeResponse.NotFound()`.

<!-- END_METHOD: LegacySnapshotsNotFound -->

### `AvailableChangeVersions`
<!-- METHOD: AvailableChangeVersions -->

**Purpose**: Mocks the available change versions endpoint to return the newest available change version.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake request handler to configure. |
| `newestAvailableChangeVersion` | `int` | The newest available change version number. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake request handler.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
fakeHandler.AvailableChangeVersions(2099);
```

**Notes**:
*   This method configures a GET request to the `/availableChangeVersions` endpoint, relative to the `ChangeQueriesUrlSegment`.
*   The response body is a JSON object containing `newestChangeVersion`.

<!-- END_METHOD: AvailableChangeVersions -->

### `SetBaseUrl`
<!-- METHOD: SetBaseUrl -->

**Purpose**: Configures the `BaseUrl` property of the `IFakeHttpRequestHandler`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake request handler to configure. |
| `apiBaseUrl` | `string` | The base URL to set. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake request handler.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
fakeHandler.SetBaseUrl("http://localhost:5000");
```

**Notes**:
*   This method uses FakeItEasy's `A.CallTo(() => fakeRequestHandler.BaseUrl).Returns(apiBaseUrl);` to mock property access.

<!-- END_METHOD: SetBaseUrl -->

### `SetDataManagementUrlSegment`
<!-- METHOD: SetDataManagementUrlSegment -->

**Purpose**: Configures the `DataManagementUrlSegment` property of the `IFakeHttpRequestHandler`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake request handler to configure. |
| `urlSegment` | `string` | The URL segment to set. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake request handler.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
fakeHandler.SetDataManagementUrlSegment("dataManagement/v1");
```

**Notes**:
*   This method uses FakeItEasy's `A.CallTo(() => fakeRequestHandler.DataManagementUrlSegment).Returns(urlSegment);` to mock property access.

<!-- END_METHOD: SetDataManagementUrlSegment -->

### `SetChangeQueriesUrlSegment`
<!-- METHOD: SetChangeQueriesUrlSegment -->

**Purpose**: Configures the `ChangeQueriesUrlSegment` property of the `IFakeHttpRequestHandler`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `fakeRequestHandler` | `IFakeHttpRequestHandler` | The fake request handler to configure. |
| `urlSegment` | `string` | The URL segment to set. |

**Returns**: `IFakeHttpRequestHandler` - The configured fake request handler.

**Example**:
```csharp
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
fakeHandler.SetChangeQueriesUrlSegment("changeQueries/v1");
```

**Notes**:
*   This method uses FakeItEasy's `A.CallTo(() => fakeRequestHandler.ChangeQueriesUrlSegment).Returns(urlSegment);` to mock property access.

<!-- END_METHOD: SetChangeQueriesUrlSegment -->

## USAGE EXAMPLES

### Mocking a Full API Interaction for Change Queries
This example demonstrates how to set up a fake HTTP handler to simulate a sequence of API calls related to change queries, including getting API version, obtaining a token, and fetching snapshots.

```csharp
// Arrange
var fakeHandler = A.Fake<IFakeHttpRequestHandler>();
var apiBaseUrl = "http://localhost:5000";
var changeQueriesSegment = "changeQueries/v1";
var apiVersion = "v3";
var edfiVersion = "3.3.0";
var urls = new Dictionary<string, string>
{
    { "metadata", "/metadata/v3" },
    { "data", "/data/v3" }
};
var snapshotsData = new Snapshot[]
{
    new Snapshot { Id = "snapshot-1", Name = "Initial Snapshot" },
    new Snapshot { Id = "snapshot-2", Name = "Updated Snapshot" }
};

fakeHandler
    .SetBaseUrl(apiBaseUrl)
    .SetChangeQueriesUrlSegment(changeQueriesSegment)
    .ApiVersionMetadataUrls(apiVersion, edfiVersion, urls)
    .OAuthToken()
    .Snapshots(snapshotsData);

// Act
// In a real test, you would now instantiate the service that uses fakeHandler
// and call its methods, then assert the results.
// For demonstration, we'll just show how the mock would be set up.

// Example of how a service might use the mocked handler:
// var changeProcessor = new ChangeProcessor(fakeHandler); // Assuming ChangeProcessor takes IFakeHttpRequestHandler
// var result = await changeProcessor.GetSnapshotsAsync();

// Assert (example assertions you might make on the service's behavior or returned data)
// Assert.AreEqual(snapshotsData.Length, result.Count);
// Assert.AreEqual("snapshot-1", result[0].Id);

Console.WriteLine("Fake HTTP handler configured for change queries.");
```

## RELATIONSHIPS

### Depends On
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Used implicitly in the context of API versioning.
*   `[FakeResponse](docs\src\EdFi.Tools.ApiPublisher.Tests\FakeResponse.md)`: Used to construct mock HTTP responses.
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Indicates that `StreamingResourceProcessor` likely uses `IFakeHttpRequestHandler` which these mocks configure.
*   `[Iso8601UtcDateOnlyConverter](docs\src\EdFi.Tools.ApiPublisher.Tests\Serialization\Iso8601UtcDateOnlyConverter.md)`: May be used in serialization of dates within mock responses.
*   `[IFakeHttpRequestHandler](docs\src\EdFi.Tools.ApiPublisher.Tests\IFakeHttpRequestHandler.md)`: The interface that these extension methods operate on.
*   `[Snapshot](docs\src\EdFi.Tools.ApiPublisher.Tests\Models\Snapshot.md)`: Represents the data structure for snapshots returned by the API.

### Used By
*   Tests within the `EdFi.Tools.ApiPublisher.Tests` project that require mocking HTTP requests.

### See Also
*   `[FakeResponse](docs\src\EdFi.Tools.ApiPublisher.Tests\FakeResponse.md)`: For creating mock HTTP responses.
*   `[IFakeHttpRequestHandler](docs\src\EdFi.Tools.ApiPublisher.Tests\IFakeHttpRequestHandler.md)`: The interface for mock HTTP request handlers.
*   `[Snapshot](docs\src\EdFi.Tools.ApiPublisher.Tests\Models\Snapshot.md)`: The model for snapshot data.