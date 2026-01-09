## File: VersionHelper.cs

### 1. OVERVIEW
- **Purpose**: Provides extension methods for comparing `Version` objects.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**:
    - Extends the `Version` class with comparison logic.
    - Facilitates version checking against specific major and minor version numbers.
- **Design Patterns**: Extension Methods

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: [`Version`](Version.md)
- **Error Handling**: N/A
- **Performance**: N/A

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| IsAtLeast | Checks if the current version is greater than or equal to a specified major and minor version. |

### 4. MAIN METHODS
- **Signature**: `IsAtLeast(this Version apiVersion, int majorVersion, int minorVersion)`
- **Purpose**: Determines if the `apiVersion` is at least the specified `majorVersion` and `minorVersion`.
- **Key Parameters**:
    - `majorVersion`: The target major version number.
    - `minorVersion`: The target minor version number.
- **Returns**: `bool` - `true` if the `apiVersion` is at least the specified version, `false` otherwise.

### 5. RELATIONSHIPS
- **Depends On**: [`Version`](Version.md)
- **Used By**: Unknown

## File: ApiRequestHelper.cs

### 1. OVERVIEW
- **Purpose**: Provides helper methods for constructing API requests.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**: Generates query string parameters for API requests.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ChangeWindow`
- **Error Handling**: None explicitly shown.
- **Performance**: Minimal performance impact, purely string manipulation.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `GetChangeWindowQueryStringParameters` | Generates query string parameters for change version filtering. |

### 4. MAIN METHODS
- **Signature**: `GetChangeWindowQueryStringParameters(ChangeWindow changeWindow)`
- **Purpose**: Constructs a query string fragment for filtering API results by change version.
- **Key Parameters**:
    - `changeWindow`: An object containing `MinChangeVersion` and `MaxChangeVersion`.
- **Returns**: A string representing the query parameters (e.g., `&minChangeVersion=X&maxChangeVersion=Y`) or an empty string if `changeWindow` is null.

### 5. RELATIONSHIPS
- **Depends On**: [`ChangeWindow`](../Processing/ChangeWindow.md)
- **Used By**: None explicitly shown in provided context.

## File: Version.cs

### 1. OVERVIEW
- **Purpose**: Represents and parses version strings into major, minor, and revision components.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**:
    - Parse a version string into its numerical components.
    - Provide equality comparison for version objects.
    - Format the version object back into a string representation.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `System` namespace for `IEquatable<T>`, `Convert`, and `HashCode`.
- **Error Handling**: Assumes valid version string format; `Convert.ToInt32` will throw `FormatException` or `OverflowException` if parts are not valid integers.
- **Performance**: Minimal performance impact; operations are simple string manipulation and integer conversions.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| Version(string versionText) | Initializes a new instance of the `Version` class from a string. |
| ToString() | Returns a string representation of the version. |
| Equals(Version other) | Compares this `Version` instance to another object for equality. |
| Equals(object obj) | Compares this `Version` instance to another object for equality. |
| GetHashCode() | Returns the hash code for this instance. |

### 4. MAIN METHODS
- **Signature**: `Version(string versionText)`
- **Purpose**: Initializes a new instance of the `Version` class by parsing a version string.
- **Key Parameters**:
    - `versionText`: The string representation of the version (e.g., "1.2.3").
- **Returns**: A new `Version` object.

- **Signature**: `ToString()`
- **Purpose**: Returns a formatted string representation of the version.
- **Returns**: A string in the format "vMajor.Minor.Revision".

### 5. RELATIONSHIPS
- **Depends On**: `System.IEquatable<T>`, `System.Convert`, `System.HashCode`
- **Used By**: [`StreamingResourceProcessor`](../Processing/StreamingResourceProcessor.md)

## File: ExponentialBackOffHelper.cs

### 1. OVERVIEW
- **Purpose**: Provides a mechanism for implementing exponential back-off delays in thread execution.
- **Architectural Role**: Helper
- **Key Responsibilities**:
    - Introduces a delay to the current thread.
    - Doubles the delay duration for subsequent calls.
    - Logs debug information about the delay.
- **Design Patterns**: None explicitly identifiable.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Serilog` for logging, `System.Threading` for `Thread.Sleep`.
- **Error Handling**: No explicit error handling is present; relies on `Thread.Sleep` behavior.
- **Performance**: Introduces blocking delays, which should be used judiciously in performance-sensitive or asynchronous scenarios.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `PerformDelay(ref int delay)` | Pauses the current thread for a specified duration and then doubles that duration for the next call. |

### 4. MAIN METHODS
- **Signature**: `PerformDelay(ref int delay)`
- **Purpose**: Implements a single step of an exponential back-off delay.
- **Key Parameters**:
    - `delay`: An integer representing the current delay in milliseconds. This parameter is passed by reference and will be updated to double its value after the delay.
- **Returns**: None.

### 5. RELATIONSHIPS
- **Depends On**: `Serilog`, `System.Threading`
- **Used By**: [`Version`](Version.md), [`using`](../Processing/StreamingResourceProcessor.md)

## File: ResourcePathHelper.cs

### 1. OVERVIEW
- **Purpose**: Provides utility methods for parsing and normalizing Ed-Fi resource paths.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**:
    - Parsing CSV strings into resource path arrays.
    - Normalizing resource paths to a standard format.
    - Determining if a resource URL represents a descriptor.
- **Design Patterns**: N/A

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `System.Linq`, `System`
- **Error Handling**: Throws `Exception` for invalid resource name formats.
- **Performance**: N/A

### 3. METHOD SUMMARY
| Method                                         | Description                                                                                             |
|------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| ParseResourcesCsvToResourcePathArray           | Parses a CSV string into an array of normalized resource paths.                                         |
| GetResourcePath                                | Extracts the resource path from a resource key.                                                         |
| IsDescriptor                                   | Determines if a given resource URL points to a descriptor resource.                                     |

### 4. MAIN METHODS
- **Signature**: `string[] ParseResourcesCsvToResourcePathArray(string resourcesCsv)`
- **Purpose**: Parses a comma-separated string of resources into a normalized array of resource paths.
- **Key Parameters**:
    - `resourcesCsv`: The CSV string containing resource names.
- **Returns**: An array of normalized resource path strings.

- **Signature**: `string NormalizeResourcePath(string resource)`
- **Purpose**: Converts a resource name into a standardized API path format.
- **Key Parameters**:
    - `resource`: The resource name to normalize.
- **Returns**: The normalized resource path string.

- **Signature**: `bool IsDescriptor(string resourceUrl)`
- **Purpose**: Checks if a given resource URL corresponds to a descriptor resource.
- **Key Parameters**:
    - `resourceUrl`: The URL of the resource to check.
- **Returns**: `true` if the resource is a descriptor, `false` otherwise.

### 5. RELATIONSHIPS
- **Depends On**: `Version`
- **Used By**: `[`StreamingResourceProcessor`](../Processing/StreamingResourceProcessor.md)`