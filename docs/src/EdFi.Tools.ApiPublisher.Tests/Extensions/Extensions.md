## File: ObjectExtensions.cs

### 1. OVERVIEW
- **Purpose**: Provides extension methods for object manipulation, including conversion to and from dictionaries and query string parameters.
- **Architectural Role**: Utility/Extension
- **Key Responsibilities**:
    - Convert object properties to a dictionary.
    - Populate object properties from a dictionary.
    - Convert object to query string parameters.
- **Design Patterns**: Extension Methods

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: Newtonsoft.Json, Serilog, System.ComponentModel, System.Reflection, System.Web
- **Error Handling**: Catches and logs exceptions during property value retrieval, specifically handling `TargetInvocationException` wrapping `ArgumentException`.
- **Performance**: No critical performance considerations noted.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `ToDictionary` | Converts an object's properties into a dictionary. |
| `FromDictionary` | Populates an object's properties from a dictionary. |
| `ToQueryStringParams` | Serializes an object to JSON and then converts its properties into a dictionary of string key-value pairs suitable for query strings. |
| `ParseQueryString` | Parses the query string of a URI into a `NameValueCollection`. |

### 4. MAIN METHODS
- **`ToDictionary(this object instance, Func<PropertyDescriptor, object, bool> selector = null)`**
    - **Purpose**: Converts an object's properties into a dictionary, with an optional selector to filter properties.
    - **Key Parameters**:
        - `instance`: The object to convert.
        - `selector`: An optional function to filter which properties are included.
    - **Returns**: `IDictionary<string, object>` representing the object's properties.

- **`FromDictionary(this object instance, IDictionary<string, object> values, Func<PropertyDescriptor, object, bool> selector = null)`**
    - **Purpose**: Populates an object's properties from a dictionary, with an optional selector to filter which properties are set.
    - **Key Parameters**:
        - `instance`: The object to populate.
        - `values`: The dictionary containing property values.
        - `selector`: An optional function to filter which properties are set.
    - **Returns**: void

- **`ToQueryStringParams(this object instance)`**
    - **Purpose**: Serializes an object to JSON and converts its properties into a dictionary of string key-value pairs.
    - **Key Parameters**:
        - `instance`: The object to convert.
    - **Returns**: `IDictionary<string, string>` suitable for query string parameters.

### 5. RELATIONSHIPS
- **Depends On**: [`MockRequests`](../MockRequests.md)
- **Used By**: None explicitly listed in the provided context.

## File: HttpRequestMessageExtensions.cs

### 1. OVERVIEW
- **Purpose**: Provides extension methods for `HttpRequestMessage` to easily access query string parameters.
- **Architectural Role**: Utility/Extension
- **Key Responsibilities**:
    - Check for the existence of a query string parameter.
    - Retrieve and convert a query string parameter's value to a specified type.
- **Design Patterns**: Extension Methods

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `System.Net.Http.HttpRequestMessage`, `System.Web.HttpUtility` (implicitly via `ParseQueryString`)
- **Error Handling**: Returns `default` for the specified type if the parameter is not found.
- **Performance**: Minimal performance impact as it primarily involves string parsing and type conversion.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `HasParameter` | Checks if a given query string parameter exists in the request. |
| `QueryString` | Retrieves and converts a query string parameter's value to the specified type. |

### 4. MAIN METHODS
- **Signature**: `bool HasParameter(this HttpRequestMessage request, string parameterName)`
- **Purpose**: Determines if a specific query string parameter is present in the HTTP request.
- **Key Parameters**:
    - `parameterName`: The name of the query string parameter to check.
- **Returns**: `true` if the parameter exists, `false` otherwise.

- **Signature**: `T QueryString<T>(this HttpRequestMessage request, string parameterName)`
- **Purpose**: Retrieves the value of a query string parameter and converts it to the specified generic type `T`.
- **Key Parameters**:
    - `parameterName`: The name of the query string parameter to retrieve.
- **Returns**: The converted value of the parameter, or `default(T)` if the parameter is not found.

### 5. RELATIONSHIPS
- **Depends On**: `System.Net.Http.HttpRequestMessage`
- **Used By**: `[`Version`](../../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md)`, `[`using`](../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md)