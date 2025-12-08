# ResourcePathHelper Class

**Purpose**: Provides utility methods for parsing and normalizing Ed-Fi resource paths.
**Architectural Role**: Helper/Utility
**Design Patterns**: None explicitly recognized.
**Key Responsibilities**:
*   Parsing comma-separated resource strings into an array of normalized paths.
*   Normalizing resource path formats to a consistent structure.
*   Extracting the base resource URL from a resource key.
*   Determining if a resource URL represents a descriptor.

## TECHNICAL DETAILS

### Dependencies

This class has no direct external dependencies beyond the .NET standard library. Its methods are self-contained utilities.

### Error Handling

The `NormalizeResourcePath` method throws a generic `Exception` if the resource name format is invalid. This indicates a programming error or malformed input that should be addressed at the source.

### Thread Safety

The `ResourcePathHelper` class is a static class containing only static methods. All methods operate on input parameters and do not maintain any instance state. Therefore, it is inherently thread-safe.

## API REFERENCE

### Method Summary

| Method Name                                       | Description                                                                                              |
|---------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| `ParseResourcesCsvToResourcePathArray`            | Parses a CSV string into an array of normalized resource paths, trimming whitespace and handling empty entries. |
| `GetResourcePath`                                 | Extracts the base resource URL from a resource key by removing any fragment identifier.                  |
| `IsDescriptor`                                    | Determines if a given resource URL points to a descriptor resource.                                      |

## METHOD DOCUMENTATION

### `ParseResourcesCsvToResourcePathArray`
<!-- METHOD: ParseResourcesCsvToResourcePathArray -->

**Purpose**: Parses a comma-separated string of resource names into a normalized array of resource paths. Each resource name is trimmed of leading/trailing whitespace, and then normalized to a standard Ed-Fi API path format.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `resourcesCsv` | `string` | The comma-separated string containing resource names. Can be null, empty, or whitespace. |

**Returns**: `string[]` - An array of normalized resource paths. Returns an empty array if the input `resourcesCsv` is null, empty, or whitespace.

**Throws**:
- `Exception`: If a resource name within the CSV has an invalid format (e.g., more than one '/' separator when not expected).

**Example**:
```csharp
string csv = "  educationOrganizations,  tpdm/academicSubjects,  ed-fi/schools ";
string[] paths = ResourcePathHelper.ParseResourcesCsvToResourcePathArray(csv);
// paths will be: ["/ed-fi/educationOrganizations", "/tpdm/academicSubjects", "/ed-fi/schools"]

string emptyCsv = "";
string[] emptyPaths = ResourcePathHelper.ParseResourcesCsvToResourcePathArray(emptyCsv);
// emptyPaths will be: []
```

**Notes**:
- Handles cases where resource names might not include the schema prefix (e.g., "schools" will be normalized to "/ed-fi/schools").
- Resources with explicit schema prefixes (e.g., "tpdm/academicSubjects") are also normalized.
- Empty entries in the CSV are ignored due to `StringSplitOptions.RemoveEmptyEntries`.

<!-- END_METHOD: ParseResourcesCsvToResourcePathArray -->

### `GetResourcePath`
<!-- METHOD: GetResourcePath -->

**Purpose**: Extracts the base resource URL from a resource key by removing any fragment identifier (the part after the '#').

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `resourceKey` | `string` | The resource key, which may include a fragment identifier. |

**Returns**: `string` - The resource URL without the fragment identifier.

**Example**:
```csharp
string resourceKeyWithFragment = "/ed-fi/schools#schoolId=123";
string resourceUrl = ResourcePathHelper.GetResourcePath(resourceKeyWithFragment);
// resourceUrl will be: "/ed-fi/schools"

string resourceKeyWithoutFragment = "/ed-fi/educationOrganizations";
string resourceUrl2 = ResourcePathHelper.GetResourcePath(resourceKeyWithoutFragment);
// resourceUrl2 will be: "/ed-fi/educationOrganizations"
```

**Notes**:
- This method is useful for isolating the resource endpoint from query parameters or identifiers that might be appended to the URL.

<!-- END_METHOD: GetResourcePath -->

### `IsDescriptor`
<!-- METHOD: IsDescriptor -->

**Purpose**: Determines if a given resource URL represents a descriptor resource by checking if the path (before any query parameters) ends with "Descriptors".

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `resourceUrl` | `string` | The URL of the resource to check. |

**Returns**: `bool` - `true` if the resource URL is identified as a descriptor, `false` otherwise.

**Example**:
```csharp
string descriptorUrl = "/ed-fi/schools/Descriptors/SchoolCategoryDescriptor";
bool isDescriptor = ResourcePathHelper.IsDescriptor(descriptorUrl);
// isDescriptor will be: true

string nonDescriptorUrl = "/ed-fi/schools";
bool isDescriptor2 = ResourcePathHelper.IsDescriptor(nonDescriptorUrl);
// isDescriptor2 will be: false

string descriptorUrlWithQuery = "/ed-fi/schools/Descriptors/SchoolCategoryDescriptor?id=1";
bool isDescriptor3 = ResourcePathHelper.IsDescriptor(descriptorUrlWithQuery);
// isDescriptor3 will be: true
```

**Notes**:
- This check is based on a common convention in the Ed-Fi API where descriptor resources are pluralized and end with "Descriptors".

<!-- END_METHOD: IsDescriptor -->

## USAGE EXAMPLES

### Parsing a List of Resources

This example demonstrates how to take a raw string of resource names, potentially from a configuration file or command-line argument, and convert it into a usable array of normalized API paths.

```csharp
using EdFi.Tools.ApiPublisher.Core.Helpers;

// Assume this string comes from user input or configuration
string rawResourceInput = "  educationOrganizations,  tpdm/academicSubjects,  ed-fi/schools,  grades";

// Parse the input into an array of normalized paths
string[] apiResourcePaths = ResourcePathHelper.ParseResourcesCsvToResourcePathArray(rawResourceInput);

// Now apiResourcePaths can be used to make API calls or configure processing
foreach (var path in apiResourcePaths)
{
    Console.WriteLine($"Processing resource: {path}");
}
// Expected Output:
// Processing resource: /ed-fi/educationOrganizations
// Processing resource: /tpdm/academicSubjects
// Processing resource: /ed-fi/schools
// Processing resource: /ed-fi/grades
```

### Identifying Descriptor Resources

This example shows how to use the `IsDescriptor` method to conditionally handle descriptor resources differently from standard resources.

```csharp
using EdFi.Tools.ApiPublisher.Core.Helpers;

string[] potentialResourceUrls = {
    "/ed-fi/schools",
    "/ed-fi/schools/Descriptors/SchoolCategoryDescriptor",
    "/tpdm/academicSubjects",
    "/tpdm/academicSubjects/Descriptors/AcademicSubjectDescriptor"
};

foreach (var url in potentialResourceUrls)
{
    if (ResourcePathHelper.IsDescriptor(url))
    {
        Console.WriteLine($"'{url}' is a descriptor resource.");
    }
    else
    {
        Console.WriteLine($"'{url}' is a standard resource.");
    }
}
// Expected Output:
// ' /ed-fi/schools' is a standard resource.
// ' /ed-fi/schools/Descriptors/SchoolCategoryDescriptor' is a descriptor resource.
// ' /tpdm/academicSubjects' is a standard resource.
// ' /tpdm/academicSubjects/Descriptors/AcademicSubjectDescriptor' is a descriptor resource.
```

## RELATIONSHIPS

### Depends On

- `System.String`: For string manipulation methods like `IsNullOrWhiteSpace`, `Split`, `Trim`, `Contains`, `EndsWith`.
- `System.Array`: For `Array.Empty<string>()`.
- `System.Linq`: For LINQ extension methods like `Select` and `ToArray`.

### Used By

- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses `ResourcePathHelper` to parse and normalize resource paths during streaming operations.

### See Also

- `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Another helper class within the same namespace, potentially related to versioning or metadata of resources.