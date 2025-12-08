# VersionHelper Class

## CLASS OVERVIEW

**Purpose**: Provides extension methods for the `System.Version` class to facilitate version comparisons.
**Architectural Role**: Helper/Utility
**Design Patterns**: Extension Methods
**Key Responsibilities**:
*   Enables checking if a given API version is at least a specified major and minor version.

## TECHNICAL DETAILS

### Dependencies

This class depends on the `System.Version` class from the .NET Framework.

### Thread Safety

The `VersionExtensions` class is stateless and all its methods are static. Therefore, it is inherently thread-safe.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `IsAtLeast` | Checks if the current `Version` object is at least the specified major and minor version. |

## METHOD DOCUMENTATION

### `IsAtLeast(this Version apiVersion, int majorVersion, int minorVersion)`
<!-- METHOD: IsAtLeast -->

**Purpose**: Checks if the current `Version` object is at least the specified major and minor version.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| apiVersion | `Version` | The version to compare against. |
| majorVersion | `int` | The target major version number. |
| minorVersion | `int` | The target minor version number. |

**Returns**: `bool` - `true` if `apiVersion` is greater than or equal to the specified `majorVersion` and `minorVersion`; otherwise, `false`.

**Throws**:
- None explicitly documented. Standard `System.Version` comparison rules apply.

**Example**:
```csharp
using System;
using EdFi.Tools.ApiPublisher.Core.Helpers; // Assuming VersionExtensions is in this namespace

// Example 1: Version is greater
Version currentVersion1 = new Version("2.3.0");
bool isAtLeast2_2 = currentVersion1.IsAtLeast(2, 2); // true

// Example 2: Version is equal
Version currentVersion2 = new Version("2.2.0");
bool isAtLeast2_2_equal = currentVersion2.IsAtLeast(2, 2); // true

// Example 3: Version is less
Version currentVersion3 = new Version("2.1.0");
bool isAtLeast2_2_less = currentVersion3.IsAtLeast(2, 2); // false

// Example 4: Major version is less
Version currentVersion4 = new Version("1.5.0");
bool isAtLeast2_2_major_less = currentVersion4.IsAtLeast(2, 2); // false
```

**Notes**:
- This extension method simplifies version comparison logic, making it more readable and less prone to errors compared to manual comparison of `Major` and `Minor` properties.
- The comparison prioritizes the major version first. If the major versions match, it then compares the minor version.

<!-- END_METHOD: IsAtLeast -->

## USAGE EXAMPLES

### Basic Version Check

This example demonstrates how to use the `IsAtLeast` extension method to determine if an API version meets a minimum requirement.

```csharp
using System;
using EdFi.Tools.ApiPublisher.Core.Helpers;

// Assume 'publishedApiVersion' is obtained from an API response or configuration
Version publishedApiVersion = new Version("3.1.0");

if (publishedApiVersion.IsAtLeast(3, 0))
{
    Console.WriteLine("API version is 3.0 or higher. Proceeding with compatible operations.");
    // Perform operations compatible with API v3.0+
}
else
{
    Console.WriteLine("API version is older than 3.0. Some features may not be available.");
    // Handle older API versions
}
```

## RELATIONSHIPS

### Depends On
- `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: The core .NET class used for representing version numbers.

### Used By
- (No classes explicitly documented as using `VersionExtensions` in the provided context.)

### See Also
- `System.Version`: The underlying .NET class for version management.