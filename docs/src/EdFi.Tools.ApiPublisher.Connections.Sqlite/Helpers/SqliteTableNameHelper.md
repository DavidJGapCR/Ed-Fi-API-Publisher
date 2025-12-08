# SqliteTableNameHelper

**Purpose**: Provides utility methods for parsing and manipulating SQLite table names derived from Ed-Fi resource paths.
**Architectural Role**: Utility/Helper
**Design Patterns**: None
**Key Responsibilities**:
*   Parses resource paths to extract schema, table name, and context components.
*   Transforms resource path components into valid SQLite table name segments.

## TECHNICAL DETAILS

### Dependencies
This class has no direct external dependencies beyond standard .NET libraries.

### Thread Safety
The `SqliteTableNameHelper` class is thread-safe as it contains only static methods and does not maintain any instance state.

## API REFERENCE

### Method Summary
| Method | Description |
|---|---|
| `ParseDetailsFromResourcePath(string resourcePath)` | Parses a resource path string to extract schema, table, and context details for SQLite table naming. |

## METHOD DOCUMENTATION

### `ParseDetailsFromResourcePath(string resourcePath)`
<!-- METHOD: ParseDetailsFromResourcePath -->

**Purpose**: Parses a resource path string (e.g., "ed-fi/students/school") to extract schema, table, and context details suitable for constructing SQLite table names. It converts hyphens in the schema to underscores and appends the context (if present) as a suffix.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| resourcePath | `string` | The Ed-Fi resource path to parse. |

**Returns**: `(string schema, string table, string context)` - A tuple containing:
*   `schema`: The parsed schema name, with hyphens replaced by underscores.
*   `table`: The parsed table name.
*   `context`: The parsed context name, prefixed with an underscore if present, otherwise `null`.

**Throws**:
- `IndexOutOfRangeException`: If the `resourcePath` does not contain at least two parts after splitting by '/'.

**Example**:
```csharp
var (schema, table, context) = SqliteTableNameHelper.ParseDetailsFromResourcePath("ed-fi/students/school");
// schema will be "ed_fi"
// table will be "students"
// context will be "_school"

var (schema2, table2, context2) = SqliteTableNameHelper.ParseDetailsFromResourcePath("ed-fi/schools");
// schema2 will be "ed_fi"
// table2 will be "schools"
// context2 will be null
```

**Notes**:
*   The method splits the `resourcePath` by the '/' character, removing any empty entries.
*   The first part is treated as the schema and any hyphens are replaced with underscores.
*   The second part is treated as the table name.
*   If a third part exists, it's considered the context and will be appended to the table name with a preceding underscore.

<!-- END_METHOD: ParseDetailsFromResourcePath -->

## USAGE EXAMPLES

### Parsing Resource Paths for SQLite Table Names
This helper is crucial when mapping Ed-Fi API resources to SQLite tables, especially when dealing with versioned or contextualized resources.

```csharp
// Assume we have a resource path from an API call
string apiResourcePath = "ed-fi/students/2023";

// Use the helper to get components for a SQLite table name
var (schema, table, context) = SqliteTableNameHelper.ParseDetailsFromResourcePath(apiResourcePath);

// Construct the SQLite table name
string sqliteTableName = $"{schema}.{table}{context ?? string.Empty}";

Console.WriteLine($"SQLite Table Name: {sqliteTableName}");
// Output: SQLite Table Name: ed_fi.students_2023
```

## RELATIONSHIPS

### Depends On
- `[StringSplitOptions](https://learn.microsoft.com/en-us/dotnet/api/system.stringsplitoptions)`
- `[String](https://learn.microsoft.com/en-us/dotnet/api/system.string)`

### Used By
- This class is a utility and is not directly "used by" other specific classes in a dependency chain. Its methods are called directly when needed for SQLite table name generation.

### See Also
- `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`
- `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`