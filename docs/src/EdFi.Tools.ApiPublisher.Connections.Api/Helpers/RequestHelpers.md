# RequestHelpers

**Purpose**: Provides utility methods for constructing and sending HTTP requests to the Ed-Fi API, with special handling for profile-specific content types.

**Architectural Role**: Helper/Utility Service

**Design Patterns**:
- **Factory Method (Implicit)**: The logic for determining the correct profile-specific `Content-Type` or `Accept` header can be seen as a form of factory, creating the appropriate media type based on the resource URL and profile name.

**Key Responsibilities**:
- Constructs and sends POST requests, applying profile-specific `Content-Type` headers for writable resources when a profile is configured.
- Constructs and sends GET requests, applying profile-specific `Accept` headers for readable resources when a profile is configured.
- Determines whether a profile content type should be applied based on the request URI.

## TECHNICAL DETAILS

### Dependencies

This class relies on several external components:

- **`EdFi.Common.Inflection.CompositeTermInflector`**: Used to derive singular resource names from resource collection names for constructing profile-specific media types.
- **`EdFi.Tools.ApiPublisher.Connections.Api.ApiClientManagement.EdFiApiClient`**: Represents the client connection to the Ed-Fi API, providing the `HttpClient` and connection details (including the profile name).
- **`Microsoft.Extensions.Primitives.StringSegment`**: Used for efficient string manipulation when parsing resource URLs.
- **`System.Net.Http.Headers.MediaTypeWithQualityHeaderValue`**: Used for constructing `Accept` headers with quality values.
- **`System.Text.Encoding`**: Used to specify the encoding for request bodies.

### Thread Safety

The class uses `ConcurrentDictionary` for caching the determined content types for resource URLs. This ensures that the process of determining and caching content types is thread-safe. The static nature of the helper methods and the use of `ConcurrentDictionary` make the class inherently thread-safe for its intended operations.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `SendPostRequestAsync` | Sends a POST request, applying a Profile content type via the Content-Type header, if appropriate. |
| `SendGetRequestAsync` | Sends a GET request, applying an applied Profile content type via the Accept header, if appropriate. |

## METHOD DOCUMENTATION

### `SendPostRequestAsync`
<!-- METHOD: SendPostRequestAsync -->

**Purpose**: Sends a POST request to the Ed-Fi API. If a profile name is configured and the request is deemed suitable for profile application, it constructs a `Content-Type` header with a profile-specific media type (e.g., `application/vnd.ed-fi.student.myprofile.writable+json`). Otherwise, it sends a standard `application/json` POST request.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `edFiApiClient` | `EdFiApiClient` | The Ed-Fi API client instance to use for sending the request. |
| `resourceUrl` | `string` | The base resource URL (e.g., `/students`) used for determining the resource name for the content type. |
| `requestUri` | `string` | The full URI for the POST request. |
| `requestBodyJson` | `string` | The JSON payload of the request body. |
| `ct` | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task<HttpResponseMessage>` - An awaitable task that returns the `HttpResponseMessage` from the API.

**Throws**:
- `ArgumentNullException`: If `edFiApiClient` is null.
- `HttpRequestException`: If an error occurs during the HTTP request.

**Example**:
```csharp
var apiClient = new EdFiApiClient(/* ... connection details ... */);
var studentData = "{ \"firstName\": \"John\", \"lastName\": \"Doe\" }";
var response = await RequestHelpers.SendPostRequestAsync(
    apiClient,
    "/students",
    "/students",
    studentData,
    CancellationToken.None);

if (response.IsSuccessStatusCode)
{
    // Process successful response
}
else
{
    // Handle error
}
```

**Notes**:
- The `resourceUrl` parameter is crucial for deriving the resource name (e.g., "student" from "/students") which is then used to construct the profile-specific `Content-Type`.
- The `ShouldApplyProfileContentType` method is called to ensure profile content types are not applied to certain endpoints like `/deletes` or `/keyChanges`.

<!-- END_METHOD: SendPostRequestAsync -->

### `SendGetRequestAsync`
<!-- METHOD: SendGetRequestAsync -->

**Purpose**: Sends a GET request to the Ed-Fi API. If a profile name is configured and the request is deemed suitable for profile application, it constructs an `Accept` header with a profile-specific media type (e.g., `application/vnd.ed-fi.student.myprofile.readable+json`). Otherwise, it sends a standard GET request.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `edFiApiClient` | `EdFiApiClient` | The Ed-Fi API client instance to use for sending the request. |
| `resourceUrl` | `string` | The base resource URL (e.g., `/students`) used for determining the resource name for the `Accept` header. |
| `requestUri` | `string` | The full URI for the GET request. |
| `ct` | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task<HttpResponseMessage>` - An awaitable task that returns the `HttpResponseMessage` from the API.

**Throws**:
- `ArgumentNullException`: If `edFiApiClient` is null.
- `HttpRequestException`: If an error occurs during the HTTP request.

**Example**:
```csharp
var apiClient = new EdFiApiClient(/* ... connection details ... */);
var response = await RequestHelpers.SendGetRequestAsync(
    apiClient,
    "/students",
    "/students/123",
    CancellationToken.None);

if (response.IsSuccessStatusCode)
{
    var content = await response.Content.ReadAsStringAsync();
    // Process retrieved student data
}
else
{
    // Handle error
}
```

**Notes**:
- The `resourceUrl` parameter is used to derive the resource name for the `Accept` header.
- The `ShouldApplyProfileContentType` method is invoked to prevent profile `Accept` headers from being applied to specific endpoints.

<!-- END_METHOD: SendGetRequestAsync -->

## USAGE EXAMPLES

### Sending a Profile-Aware POST Request

This example demonstrates how to send a POST request for a student resource, leveraging a configured profile named "MyCustomProfile".

```csharp
using EdFi.Tools.ApiPublisher.Connections.Api.ApiClientManagement;
using EdFi.Tools.ApiPublisher.Connections.Api.Helpers;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;

// Assume edFiApiClient is already configured with ConnectionDetails including ProfileName = "MyCustomProfile"
EdFiApiClient edFiApiClient = /* ... get your configured EdFiApiClient ... */;

string studentJson = @"{
    ""studentUniqueId"": ""12345"",
    ""firstName"": ""Jane"",
    ""lastSurname"": ""Doe"",
    ""educationOrganizations"": [
        {
            ""educationOrganizationId"": 255901
        }
    ]
}";

try
{
    HttpResponseMessage response = await RequestHelpers.SendPostRequestAsync(
        edFiApiClient,
        "/students", // resourceUrl for deriving resource name
        "/students", // requestUri for the actual POST
        studentJson,
        CancellationToken.None);

    if (response.IsSuccessStatusCode)
    {
        Console.WriteLine("Student created successfully.");
    }
    else
    {
        Console.WriteLine($"Error creating student: {response.StatusCode} - {await response.Content.ReadAsStringAsync()}");
    }
}
catch (Exception ex)
{
    Console.WriteLine($"An exception occurred: {ex.Message}");
}
```

### Sending a Profile-Aware GET Request

This example shows how to retrieve a student resource using a profile-specific `Accept` header.

```csharp
using EdFi.Tools.ApiPublisher.Connections.Api.ApiClientManagement;
using EdFi.Tools.ApiPublisher.Connections.Api.Helpers;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;

// Assume edFiApiClient is already configured with ConnectionDetails including ProfileName = "MyCustomProfile"
EdFiApiClient edFiApiClient = /* ... get your configured EdFiApiClient ... */;
string studentId = "12345";

try
{
    HttpResponseMessage response = await RequestHelpers.SendGetRequestAsync(
        edFiApiClient,
        "/students", // resourceUrl for deriving resource name
        $"/students/{studentId}", // requestUri for the actual GET
        CancellationToken.None);

    if (response.IsSuccessStatusCode)
    {
        string studentData = await response.Content.ReadAsStringAsync();
        Console.WriteLine($"Retrieved student data: {studentData}");
    }
    else
    {
        Console.WriteLine($"Error retrieving student: {response.StatusCode} - {await response.Content.ReadAsStringAsync()}");
    }
}
catch (Exception ex)
{
    Console.WriteLine($"An exception occurred: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On

- **`EdFi.Common.Inflection.CompositeTermInflector`**: Used to singularize resource collection names to derive resource names for profile content types.
- **`EdFi.Tools.ApiPublisher.Connections.Api.ApiClientManagement.EdFiApiClient`**: Represents the client connection and provides the `HttpClient` and connection details, including the profile name.
- **`Microsoft.Extensions.Primitives.StringSegment`**: Used for efficient string parsing of URLs to extract resource names.
- **`System.Net.Http.Headers.MediaTypeWithQualityHeaderValue`**: Used to construct `Accept` headers for GET requests.
- **`System.Text.Encoding`**: Used to specify UTF-8 encoding for request bodies.

### Used By

- `[EdFiApiClient](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiClient.md)`: Likely uses these helpers internally for sending requests.
- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: May utilize these helpers for processing streaming resources.
- `[ConnectionConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: While not directly calling, the configuration of `EdFiApiClient` with profile names influences the behavior of these helpers.

### See Also

- `[EdFiApiClient](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\EdFiApiClient.md)`: The primary object representing an API connection.
- `[CompositeTermInflector](docs\src\EdFi.Tools.ApiPublisher.Core\Inflection\CompositeTermInflector.md)`: The utility for pluralization/singularization.