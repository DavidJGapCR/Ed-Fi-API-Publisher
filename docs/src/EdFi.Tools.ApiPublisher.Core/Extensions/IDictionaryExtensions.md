# IDictionaryExtensions Class

## CLASS OVERVIEW

**Purpose**: Provides extension methods for `IDictionary<TKey, TValue>` to simplify common dictionary operations.
**Architectural Role**: Utility/Helper Class.
**Design Patterns**: Extension Methods.
**Key Responsibilities**:
*   Safely retrieve values from a dictionary, providing a default if the key is not found.

## TECHNICAL DETAILS

### Dependencies

This class has no significant external dependencies beyond the standard .NET library.

### Thread Safety

The `GetValueOrDefault` method is thread-safe as it operates on a read-only basis on the provided `IDictionary` instance. However, the thread safety of the underlying `IDictionary` itself is not guaranteed by this extension method. If the dictionary is modified concurrently by other threads, unpredictable behavior may occur.

## API REFERENCE

### Method Summary Table

| Method Name          | Description                                                               |
|----------------------|---------------------------------------------------------------------------|
| `GetValueOrDefault`  | Retrieves the value associated with the specified key, or a default value if the key is not found. |

## METHOD DOCUMENTATION

### `GetValueOrDefault<TKey, TValue>(this IDictionary<TKey, TValue> dictionary, TKey key)`
<!-- METHOD: GetValueOrDefault -->

**Purpose**: Retrieves the value associated with the specified key from the dictionary. If the key is not present in the dictionary, it returns the default value for the type `TValue`.

**Parameters**:

| Name       | Type                                  | Description                                                              |
|------------|---------------------------------------|--------------------------------------------------------------------------|
| `dictionary` | `IDictionary<TKey, TValue>`           | The dictionary from which to retrieve the value.                         |
| `key`      | `TKey`                                | The key of the element to retrieve.                                      |

**Returns**: `TValue` - The value associated with the specified key, or `default(TValue)` if the key is not found.

**Throws**:
- None explicitly. Behavior depends on the underlying `IDictionary.TryGetValue` implementation.

**Example**:

```csharp
var configuration = new Dictionary<string, string>
{
    { "ApiUrl", "http://example.com/api" },
    { "TimeoutSeconds", "30" }
};

// Key exists
string apiUrl = configuration.GetValueOrDefault("ApiUrl"); // "http://example.com/api"

// Key does not exist
string apiVersion = configuration.GetValueOrDefault("ApiVersion"); // null (for string)

// Key does not exist, but value type is int
int timeout = configuration.GetValueOrDefault("TimeoutSeconds", 60); // 30
int retryCount = configuration.GetValueOrDefault("RetryCount", 5); // 5
```

**Notes**:
- This method is particularly useful for avoiding `KeyNotFoundException` when accessing dictionary elements.
- The `default(TValue)` will be `null` for reference types and `0` for numeric types.

<!-- END_METHOD: GetValueOrDefault -->

## USAGE EXAMPLES

This class provides extension methods, so it is used implicitly when calling the extension method on an `IDictionary` instance.

### Retrieving Configuration Values Safely

When dealing with configuration dictionaries, it's common to retrieve values that might not always be present. `GetValueOrDefault` simplifies this by providing a fallback.

```csharp
using System.Collections.Generic;
using EdFi.Tools.ApiPublisher.Core.Extensions; // Ensure this namespace is included

// Assume this dictionary holds application settings
var appSettings = new Dictionary<string, string>
{
    { "Endpoint", "https://api.example.com" },
    { "MaxRetries", "3" }
};

// Safely get the endpoint URL, providing a default if not found
string endpointUrl = appSettings.GetValueOrDefault("Endpoint", "http://localhost:5000");
Console.WriteLine($"Endpoint: {endpointUrl}");

// Safely get the maximum number of retries, parsing to an integer
// If "MaxRetries" is not found or cannot be parsed, use a default of 5.
int maxRetries = int.Parse(appSettings.GetValueOrDefault("MaxRetries", "5"));
Console.WriteLine($"Max Retries: {maxRetries}");

// Attempt to get a setting that doesn't exist
string logLevel = appSettings.GetValueOrDefault("LogLevel", "Information");
Console.WriteLine($"Log Level: {logLevel}");
```

## RELATIONSHIPS

**Depends On**:
- `System.Collections.Generic.IDictionary<TKey, TValue>`: The interface for which extension methods are provided.
- `System.Collections.Generic.KeyValuePair<TKey, TValue>`: Used internally by `TryGetValue`.

**Used By**:
- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this extension to safely access configuration or state within the processor.

**See Also**:
- `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Another helper class within the same project.