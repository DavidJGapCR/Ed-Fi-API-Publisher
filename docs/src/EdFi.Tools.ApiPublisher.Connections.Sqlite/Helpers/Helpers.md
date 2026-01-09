## File: SqliteTableNameHelper.cs

### 1. OVERVIEW
- **Purpose**: Provides utility methods for parsing SQLite table details from resource paths.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**:
    - Parses schema, table, and context from a resource path string.
    - Formats table names for SQLite compatibility.
- **Design Patterns**: N/A

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None explicitly listed beyond standard .NET libraries.
- **Error Handling**: Relies on `StringSplitOptions.RemoveEmptyEntries` to handle potential empty path segments.
- **Performance**: N/A

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `ParseDetailsFromResourcePath(string resourcePath)` | Parses schema, table, and context from a resource path. |

### 4. MAIN METHODS
- **Signature**: `ParseDetailsFromResourcePath(string resourcePath)`
- **Purpose**: Parses a resource path into its constituent schema, table, and context parts for SQLite.
- **Key Parameters**:
    - `resourcePath`: The input string representing the resource path.
- **Returns**: A tuple containing the parsed schema, table name, and context suffix.

### 5. RELATIONSHIPS
- **Depends On**: `Connections`, `Version`
- **Used By**: N/A