## File: SqliteSourceCurrentChangeVersionProvider.cs

### 1. OVERVIEW
- **Purpose**: Retrieves the current change version from a SQLite database.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Connects to a SQLite data source.
    - Queries the `PublishingMetadata` table for the `CurrentChangeVersion`.
    - Returns the version as a nullable long.
- **Design Patterns**: Dependency Injection (for connection factory).

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Microsoft.Data.Sqlite`, `EdFi.Tools.ApiPublisher.Core.Versioning.ISourceCurrentChangeVersionProvider`
- **Error Handling**: Returns `null` if `CurrentChangeVersion` is not found.
- **Performance**: Assumes efficient SQLite query execution.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `GetCurrentChangeVersionAsync` | Asynchronously retrieves the current change version from the SQLite source. |

### 4. MAIN METHODS
- **Signature**: `Task<long?> GetCurrentChangeVersionAsync()`
- **Purpose**: Asynchronously retrieves the current change version from the SQLite source.
- **Key Parameters**: None
- **Returns**: A nullable `long` representing the current change version, or `null` if not found.

### 5. RELATIONSHIPS
- **Depends On**: `ISourceCurrentChangeVersionProvider`
- **Used By**: Not specified in the provided context.