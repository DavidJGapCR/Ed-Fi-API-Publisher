# HttpRequestMessageExtensions

**Purpose**: Provides extension methods for `HttpRequestMessage` to simplify querying URL parameters.
**Architectural Role**: Utility/Extension
**Design Patterns**: Extension Methods
**Key Responsibilities**:
*   Checking for the existence of a specific query string parameter.
*   Retrieving the value of a specific query string parameter and converting it to a specified type.

## TECHNICAL DETAILS

### Dependencies
This class has no significant external dependencies beyond the standard .NET libraries for `System.Net.Http` and `System.Linq`.

### Error Handling
The extension methods are designed to gracefully handle `null` values for `HttpRequestMessage` and `RequestUri`. If a parameter is not found, `HasParameter` returns `false`, and `QueryString` returns the default value for the target type.

### Thread Safety
The extension methods are stateless and operate on immutable properties of `HttpRequestMessage` and `Uri`. Therefore, they are thread-safe.

## API REFERENCE

### Method Summary Table

| Method Name    | Description                                                              |
| -------------- | ------------------------------------------------------------------------ |
| `HasParameter` | Checks if a specified query string parameter exists in the request URL.  |
| `QueryString`  | Retrieves the value of a specified query string parameter, converting it to the target type. |

## METHOD DOCUMENTATION

### `HasParameter(string parameterName)`
<!-- METHOD: HasParameter -->

**Purpose**: Checks if a specified query string parameter exists in the request URL.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| parameterName | `string` | The name of the query string parameter to check for. |

**Returns**: `bool` - `true` if the parameter exists, `false` otherwise.

**Example**:
```csharp
var request = new HttpRequestMessage(HttpMethod.Get, "http://example.com/api/resource?id=123&status=active");

bool hasId = request.HasParameter("id"); // true
bool hasName = request.HasParameter("name"); // false
```

**Notes**:
- This method safely handles cases where the `HttpRequestMessage` or its `RequestUri` is null.
- It considers a parameter to exist if its value is not null after parsing the query string.

<!-- END_METHOD: HasParameter -->

### `QueryString<T>(string parameterName)`
<!-- METHOD: QueryString -->

**Purpose**: Retrieves the value of a specified query string parameter and converts it to the target type `T`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| parameterName | `string` | The name of the query string parameter to retrieve. |

**Returns**: `T` - The value of the parameter converted to type `T`, or the default value of `T` if the parameter is not found or cannot be converted.

**Throws**:
- `InvalidCastException`: If the parameter value cannot be converted to type `T`.

**Example**:
```csharp
var request = new HttpRequestMessage(HttpMethod.Get, "http://example.com/api/resource?id=123&limit=50");

int id = request.QueryString<int>("id"); // id will be 123
int limit = request.QueryString<int>("limit"); // limit will be 50
string nonExistent = request.QueryString<string>("nonExistent"); // nonExistent will be null

// Example with potential conversion error
// var invalidValue = request.QueryString<int>("status"); // This would throw InvalidCastException if status was not a valid integer
```

**Notes**:
- This method safely handles cases where the `HttpRequestMessage` or its `RequestUri` is null, returning `default(T)`.
- It uses `Convert.ChangeType` for type conversion, which supports common conversions (e.g., string to int, string to bool).
- If the parameter is not found, `default(T)` is returned.

<!-- END_METHOD: QueryString -->

## USAGE EXAMPLES

### Basic Querying
This example demonstrates how to check for the presence of a parameter and retrieve its value.

```csharp
using System.Net.Http;
using EdFi.Tools.ApiPublisher.Tests.Extensions; // Assuming this is the namespace

var request = new HttpRequestMessage(HttpMethod.Get, "https://api.example.com/data?filter=active&page=2&pageSize=100");

// Check if a parameter exists
if (request.HasParameter("filter"))
{
    Console.WriteLine("The 'filter' parameter is present.");
}

// Retrieve a parameter value and convert it to a specific type
string filterValue = request.QueryString<string>("filter");
int pageNumber = request.QueryString<int>("page");
int pageSize = request.QueryString<int>("pageSize");

Console.WriteLine($"Filter: {filterValue}, Page: {pageNumber}, Page Size: {pageSize}");
```

### Handling Missing Parameters
This example shows how to safely retrieve parameter values, expecting that they might not always be present.

```csharp
using System.Net.Http;
using EdFi.Tools.ApiPublisher.Tests.Extensions;

var request = new HttpRequestMessage(HttpMethod.Get, "https://api.example.com/data?id=xyz");

// Retrieve an optional parameter with a default value
int? optionalLimit = request.QueryString<int?>("limit"); // Will be null if 'limit' is not present

if (optionalLimit.HasValue)
{
    Console.WriteLine($"Limit set to: {optionalLimit.Value}");
}
else
{
    Console.WriteLine("Limit parameter not specified, using default.");
}

// Retrieve a string parameter that might be missing
string sortOrder = request.QueryString<string>("sortOrder") ?? "ascending"; // Provide a default value if null
Console.WriteLine($"Sort order: {sortOrder}");
```

## RELATIONSHIPS

### Depends On
- `System.Net.Http.HttpRequestMessage`: The primary object being extended.
- `System.Net.Http.HttpMethod`: Used in example instantiation.
- `System.Uri`: The underlying object for the request's URI.
- `System.Linq.Enumerable`: Used for LINQ operations like `SingleOrDefault`.
- `System.Convert`: Used for type casting of query string values.

### Used By
- `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: This dependency is inferred from the provided context.
- `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This dependency is inferred from the provided context.

### See Also
- `System.Net.Http.HttpRequestMessage`: For general information about HTTP requests.
- `System.Uri`: For understanding URI structure and query string parsing.