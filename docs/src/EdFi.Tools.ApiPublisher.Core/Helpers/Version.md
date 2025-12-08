# Version Class

**Purpose**: Represents a version number with major, minor, and revision components, providing comparison and string representation capabilities.

**Architectural Role**: Utility/Model

**Design Patterns**: None explicitly, but implements `IEquatable<T>` for value-based equality.

**Key Responsibilities**:
*   Parses a version string into its constituent integer parts.
*   Provides immutable properties for major, minor, and revision components.
*   Enables value-based equality comparison between `Version` objects.
*   Offers a standardized string representation of the version.

## TECHNICAL DETAILS

### Dependencies

This class has no significant external dependencies beyond the standard .NET `System` namespace.

### Thread Safety

The `Version` class is immutable after instantiation. Its properties are read-only, and its methods do not modify internal state. Therefore, it is inherently thread-safe.

## API REFERENCE

### Method Summary Table

| Method | Description |
|---|---|
| `Version(string versionText)` | Initializes a new instance of the `Version` class from a string representation. |
| `ToString()` | Returns the string representation of the version. |
| `Equals(Version other)` | Determines whether the specified `Version` object is equal to the current `Version` object. |
| `Equals(object obj)` | Determines whether the specified object is equal to the current `Version` object. |
| `GetHashCode()` | Returns the hash code for the current `Version` object. |

### Property Summary Table

| Property | Type | Description |
|---|---|---|
| `Major` | `int` | Gets the major version component. |
| `Minor` | `int` | Gets the minor version component. |
| `Revision` | `int` | Gets the revision version component. |

## METHOD DOCUMENTATION

### `Version(string versionText)`
<!-- METHOD: Version -->

**Purpose**: Initializes a new instance of the `Version` class by parsing a string representation of the version.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `versionText` | `string` | The string to parse, expected in the format "Major.Minor.Revision" (e.g., "1.2.3"). Components beyond the major version are optional. |

**Returns**: `void` - This is a constructor.

**Throws**:
- `FormatException`: If any part of the version string cannot be converted to an integer.
- `IndexOutOfRangeException`: If the `versionText` is null or empty, or if it does not contain at least a major version component.

**Example**:
```csharp
var apiVersion = new EdFi.Tools.ApiPublisher.Core.Helpers.Version("2.5.1");
Console.WriteLine(apiVersion.Major); // Output: 2
Console.WriteLine(apiVersion.Minor); // Output: 5
Console.WriteLine(apiVersion.Revision); // Output: 1

var simpleVersion = new EdFi.Tools.ApiPublisher.Core.Helpers.Version("1.0");
Console.WriteLine(simpleVersion.Major); // Output: 1
Console.WriteLine(simpleVersion.Minor); // Output: 0
Console.WriteLine(simpleVersion.Revision); // Output: 0
```

**Notes**:
- The constructor expects version components to be separated by dots (`.`).
- If only a major version is provided (e.g., "1"), minor and revision will default to 0.
- If major and minor versions are provided (e.g., "1.2"), revision will default to 0.

<!-- END_METHOD: Version -->

### `ToString()`
<!-- METHOD: ToString -->

**Purpose**: Returns the string representation of the version in the format "vMajor.Minor.Revision".

**Parameters**:
None

**Returns**: `string` - The formatted version string.

**Example**:
```csharp
var apiVersion = new EdFi.Tools.ApiPublisher.Core.Helpers.Version("3.1.0");
string versionString = apiVersion.ToString(); // versionString will be "v3.1.0"
Console.WriteLine(versionString); // Output: v3.1.0
```

**Notes**:
- The string is prefixed with "v" for clarity.

<!-- END_METHOD: ToString -->

### `Equals(Version other)`
<!-- METHOD: Equals -->

**Purpose**: Determines whether the specified `Version` object is equal to the current `Version` object based on their major, minor, and revision components.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `other` | `Version` | The `Version` object to compare with the current object. |

**Returns**: `bool` - `true` if the specified `Version` object is equal to the current object; otherwise, `false`.

**Example**:
```csharp
var version1 = new EdFi.Tools.ApiPublisher.Core.Helpers.Version("1.2.3");
var version2 = new EdFi.Tools.ApiPublisher.Core.Helpers.Version("1.2.3");
var version3 = new EdFi.Tools.ApiPublisher.Core.Helpers.Version("1.2.4");

bool areEqual12 = version1.Equals(version2); // areEqual12 will be true
bool areEqual13 = version1.Equals(version3); // areEqual13 will be false
```

**Notes**:
- This method implements the `IEquatable<Version>` interface.

<!-- END_METHOD: Equals -->

### `Equals(object obj)`
<!-- METHOD: Equals -->

**Purpose**: Determines whether the specified object is equal to the current `Version` object.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `obj` | `object` | The object to compare with the current `Version` object. |

**Returns**: `bool` - `true` if the specified object is equal to the current object; otherwise, `false`.

**Example**:
```csharp
var version1 = new EdFi.Tools.ApiPublisher.Core.Helpers.Version("1.2.3");
object objVersion2 = new EdFi.Tools.ApiPublisher.Core.Helpers.Version("1.2.3");
object objVersion3 = "1.2.3"; // Not a Version object

bool areEqual12 = version1.Equals(objVersion2); // areEqual12 will be true
bool areEqual13 = version1.Equals(objVersion3); // areEqual13 will be false
```

**Notes**:
- This method overrides the base `Object.Equals` method. It first checks for reference equality, then type compatibility, and finally delegates to the `Equals(Version other)` method for value comparison.

<!-- END_METHOD: Equals -->

### `GetHashCode()`
<!-- METHOD: GetHashCode -->

**Purpose**: Returns the hash code for the current `Version` object.

**Parameters**:
None

**Returns**: `int` - A hash code for the current `Version` object.

**Example**:
```csharp
var version1 = new EdFi.Tools.ApiPublisher.Core.Helpers.Version("1.2.3");
int hashCode = version1.GetHashCode();
Console.WriteLine(hashCode); // Output: A specific integer hash code
```

**Notes**:
- This method is essential for using `Version` objects in hash-based collections like `Dictionary` or `HashSet`.
- The hash code is generated based on the `Major`, `Minor`, and `Revision` components.

<!-- END_METHOD: GetHashCode -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to create `Version` objects and access their properties.

```csharp
using EdFi.Tools.ApiPublisher.Core.Helpers;

// Create a version object
var apiVersion = new Version("2.7.0");

// Access version components
Console.WriteLine($"Major: {apiVersion.Major}");
Console.WriteLine($"Minor: {apiVersion.Minor}");
Console.WriteLine($"Revision: {apiVersion.Revision}");

// Get the string representation
Console.WriteLine($"Version String: {apiVersion.ToString()}");

// Create another version object for comparison
var anotherVersion = new Version("2.7.0");

// Compare versions
if (apiVersion.Equals(anotherVersion))
{
    Console.WriteLine("Versions are equal.");
}
```

### Version Comparison

This example shows how to compare `Version` objects for equality.

```csharp
using EdFi.Tools.ApiPublisher.Core.Helpers;

var versionA = new Version("1.5.2");
var versionB = new Version("1.5.2");
var versionC = new Version("1.6.0");
var versionD = new Version("2.0.0");

Console.WriteLine($"Version A equals Version B: {versionA.Equals(versionB)}"); // True
Console.WriteLine($"Version A equals Version C: {versionA.Equals(versionC)}"); // False
Console.WriteLine($"Version A equals Version D: {versionA.Equals(versionD)}"); // False
```

## RELATIONSHIPS

### Depends On

*   `System.String.Split`: Used to parse the version string.
*   `System.Convert.ToInt32`: Used to convert version string parts to integers.
*   `System.IEquatable<Version>`: Interface implemented for value-based equality.
*   `System.HashCode.Combine`: Used for generating the hash code.

### Used By

*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This indicates that `StreamingResourceProcessor` likely uses the `Version` class, potentially for comparing API versions or managing versioned resources.

### See Also

*   `System.Version`: The built-in .NET class for handling version numbers, which this custom class may complement or replace in specific contexts.