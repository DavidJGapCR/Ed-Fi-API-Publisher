# EdFiApiConstants Class

**Purpose**: Defines constant values for common Ed-Fi API paths and property names used in the API Publisher.
**Architectural Role**: Utility/Configuration
**Design Patterns**: None
**Key Responsibilities**:
*   Centralizes API endpoint path segments.
*   Provides consistent naming for key-related properties in API payloads.
*   Facilitates maintainability by avoiding hardcoded strings throughout the codebase.

## TECHNICAL DETAILS

### Dependencies

This class does not have any direct external dependencies that require specific documentation beyond the standard .NET framework.

### Thread Safety

As this is a static class containing only `const` fields, it is inherently thread-safe.

## API REFERENCE

### Property Summary

| Name | Type | Description |
|---|---|---|
| `DeletesPathSuffix` | `string` | Gets the path suffix to the "deletes" child resource under each of the data management API's resources. |
| `KeyChangesPathSuffix` | `string` | Gets the path suffix to the "deletes" child resource under each of the data management API's resources. |
| `DataManagementApiSegment` | `string` | Gets the path segment to the data management API, including the version. |
| `ChangeQueriesApiSegment` | `string` | Gets the path segment to the change queries feature of the API, including the version. |
| `KeyValuesPropertyName` | `string` | Gets the name of the property which holds the natural key values for a deleted item (if supported by the source API). |
| `OldKeyValuesPropertyName` | `string` | Gets the name of the property which holds the old (previous) natural key values for an item whose key has changed (if supported by the source API). |
| `NewKeyValuesPropertyName` | `string` | Gets the name of the property which holds the new natural key values for an item whose key has changed (if supported by the source API). |

## USAGE EXAMPLES

The `EdFiApiConstants` class is used to construct API URIs and to interpret API responses related to key changes and deletions.

```csharp
// Example of constructing a deletes endpoint URL
string resourceName = "students";
string deletesUrl = $"{resourceName}{EdFiApiConstants.DeletesPathSuffix}";
// deletesUrl will be "students/deletes"

// Example of accessing the data management API segment
string apiUrl = $"https://api.example.com/{EdFiApiConstants.DataManagementApiSegment}";
// apiUrl will be "https://api.example.com/data/v3"

// Example of interpreting a key change payload (hypothetical)
// Assume a JSON payload like:
// {
//   "oldKeyValues": { "studentUniqueId": "12345" },
//   "newKeyValues": { "studentUniqueId": "67890" }
// }
// When processing such a payload, you might use these constants:
// var oldKeys = jsonObject.GetValue(EdFiApiConstants.OldKeyValuesPropertyName);
// var newKeys = jsonObject.GetValue(EdFiApiConstants.NewKeyValuesPropertyName);
```

## RELATIONSHIPS

### Depends On

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)` - Used implicitly for understanding API versioning context.
*   `[which](docs\src\EdFi.Tools.ApiPublisher.Tests\Models\Snapshot.md)` - Used implicitly in the context of snapshotting and potentially key changes.

### Used By

*   This class is a utility and is likely used by various components within the `EdFi.Tools.ApiPublisher.Core` namespace and potentially other related projects that interact with the Ed-Fi API.

### See Also

*   `EdFiApiPublisher.Core.Processing` namespace documentation.