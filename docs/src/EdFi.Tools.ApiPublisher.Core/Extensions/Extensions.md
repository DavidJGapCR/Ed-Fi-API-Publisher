## File: HttpStatusCodeExtensions.cs

### 1. OVERVIEW
- **Purpose**: Provides extension methods for `HttpStatusCode` to determine if an HTTP status code represents a potentially transient error.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**:
    - Identify transient HTTP error codes.
    - Extend `HttpStatusCode` functionality.
- **Design Patterns**: Extension Methods

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `System.Net.HttpStatusCode`
- **Error Handling**: N/A
- **Performance**: N/A

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `IsPotentiallyTransientFailure` | Determines if the `HttpStatusCode` represents a transient error. |

### 4. MAIN METHODS
- **Signature**: `IsPotentiallyTransientFailure(this HttpStatusCode httpStatusCode)`
- **Purpose**: Checks if the given HTTP status code indicates a temporary issue that might resolve itself.
- **Key Parameters**:
    - `httpStatusCode`: The `HttpStatusCode` to evaluate.
- **Returns**: `bool`: `true` if the status code is `InternalServerError`, `GatewayTimeout`, or `ServiceUnavailable`; otherwise, `false`.

### 5. RELATIONSHIPS
- **Depends On**:
- **Used By**: [`Version`](../Helpers/Version.md), [`using`](../Processing/StreamingResourceProcessor.md)

## File: IDictionaryExtensions.cs

### 1. OVERVIEW
- **Purpose**: Provides extension methods for `IDictionary` to simplify common operations.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**: Safely retrieve dictionary values, providing a default if the key is not found.
- **Design Patterns**: Extension Methods

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None directly, relies on `System.Collections.Generic`.
- **Error Handling**: Gracefully handles missing keys by returning `default(TValue)`.
- **Performance**: Efficient O(1) average time complexity for dictionary lookups.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| GetValueOrDefault<TKey, TValue>(IDictionary<TKey, TValue> dictionary, TKey key) | Retrieves the value associated with the specified key, or the default value if the key is not found. |

### 4. MAIN METHODS
- **Signature**: `TValue GetValueOrDefault<TKey, TValue>(this IDictionary<TKey, TValue> dictionary, TKey key)`
- **Purpose**: Safely retrieves a value from a dictionary, returning the default value if the key is absent.
- **Key Parameters**:
    - `dictionary`: The dictionary to search within.
    - `key`: The key whose value is to be retrieved.
- **Returns**: The value associated with the key, or `default(TValue)` if the key is not present or is null.

### 5. RELATIONSHIPS
- **Depends On**: None
- **Used By**: [`Version`](../Helpers/Version.md), [`using`](../Processing/StreamingResourceProcessor.md)

## File: StringExtensions.cs

### 1. OVERVIEW
- **Purpose**: Provides extension methods for string manipulation, including suffix management and case conversion.
- **Architectural Role**: Utility
- **Key Responsibilities**:
    - Appending or ensuring a suffix exists on a string.
    - Removing a suffix from a string.
    - Converting strings to camel case, with special handling for acronyms.
    - Performing case-insensitive string comparisons.
- **Design Patterns**: Extension Methods

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `System`, `System.Linq`
- **Error Handling**: Handles null or empty strings gracefully in most methods.
- **Performance**: Methods are generally efficient for typical string operations.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `EnsureSuffixApplied` | Ensures a string ends with a specified suffix. |
| `TryTrimSuffix` | Attempts to remove a specified suffix from the end of a string. |
| `TrimSuffix` | Removes a specified suffix from the end of a string if present. |
| `ToCamelCase` | Converts a string to camel case, handling acronyms. |
| `EqualsIgnoreCase` | Compares two strings for equality, ignoring case. |
| `StartsWithIgnoreCase` | Checks if a string starts with another string, ignoring case. |
| `EndsWithIgnoreCase` | Checks if a string ends with another string, ignoring case. |
| `ContainsIgnoreCase` | Checks if a string contains another string, ignoring case. |

### 4. MAIN METHODS
- **`ToCamelCase(this string text)`**
    - **Purpose**: Converts a string to camel case, detecting and handling acronyms as prefixes and suffixes.
    - **Key Parameters**: `text` - The string to convert.
    - **Returns**: A string in camel case.

- **`EnsureSuffixApplied(this string text, string suffix)`**
    - **Purpose**: Appends a suffix to a string if it does not already end with it.
    - **Key Parameters**: `text` - The original string; `suffix` - The suffix to ensure.
    - **Returns**: The string with the suffix applied.

- **`TrimSuffix(this string text, string suffix)`**
    - **Purpose**: Removes a specified suffix from the end of a string if it exists.
    - **Key Parameters**: `text` - The string to trim; `suffix` - The suffix to remove.
    - **Returns**: The string with the suffix removed, or the original string if the suffix was not present.

### 5. RELATIONSHIPS
- **Depends On**: `Version`, `using`
- **Used By**: None explicitly listed in the provided context.

## File: NullableBooleanExtensions.cs

### 1. OVERVIEW
- **Purpose**: Provides extension methods for safely checking the boolean state of nullable boolean values.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**:
    - Safely evaluate `bool?` values without throwing `NullReferenceException`.
    - Offer clear and readable methods for common nullable boolean checks.
- **Design Patterns**: Extension Methods

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None
- **Error Handling**: Designed to avoid `NullReferenceException` by handling `null` values gracefully.
- **Performance**: Minimal performance overhead as these are simple boolean comparisons.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| IsTrue | Checks if the nullable boolean is explicitly true. |
| IsNotTrue | Checks if the nullable boolean is not explicitly true (i.e., false or null). |
| IsFalse | Checks if the nullable boolean is explicitly false. |
| IsNotFalse | Checks if the nullable boolean is not explicitly false (i.e., true or null). |

### 4. MAIN METHODS
- **Signature**: `bool IsTrue(this bool? value)`
- **Purpose**: Determines if the nullable boolean value is explicitly `true`.
- **Key Parameters**:
    - `value`: The nullable boolean to check.
- **Returns**: `true` if `value` is `true`, otherwise `false`.

- **Signature**: `bool IsFalse(this bool? value)`
- **Purpose**: Determines if the nullable boolean value is explicitly `false`.
- **Key Parameters**:
    - `value`: The nullable boolean to check.
- **Returns**: `true` if `value` is `false`, otherwise `false`.

### 5. RELATIONSHIPS
- **Depends On**: [`Version`](../Helpers/Version.md)
- **Used By**: None