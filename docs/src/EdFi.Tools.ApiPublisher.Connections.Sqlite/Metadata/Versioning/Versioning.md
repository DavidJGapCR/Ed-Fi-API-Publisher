## File: SourceSqliteVersionMetadataProvider.cs

### 1. OVERVIEW
- **Purpose**: Retrieves Ed-Fi API version metadata from a SQLite database.
- **Architectural Role**: Data Provider/Service
- **Key Responsibilities**:
    - Establishes a connection to a SQLite database.
    - Queries a specific table for version metadata.
    - Parses and returns the metadata as a JObject.
- **Design Patterns**: Dependency Injection (for connection factory)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Microsoft.Data.Sqlite`, `Newtonsoft.Json.Linq`, `EdFi.Tools.ApiPublisher.Core.Versioning.ISourceEdFiApiVersionMetadataProvider`
- **Error Handling**: Assumes `SourceVersionMetadata` column contains valid JSON; `JObject.Parse` may throw if data is malformed.
- **Performance**: Direct SQL query, performance is dependent on SQLite and table indexing.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| GetVersionMetadata | Asynchronously retrieves and parses version metadata from the SQLite database. |

### 4. MAIN METHODS
- **Signature**: `Task<JObject> GetVersionMetadata()`
- **Purpose**: Asynchronously retrieves and parses version metadata from the SQLite database.
- **Key Parameters**: None
- **Returns**: A `JObject` representing the version metadata, or `null` if no metadata is found.

### 5. RELATIONSHIPS
- **Depends On**: [`ISourceEdFiApiVersionMetadataProvider`](../../../EdFi.Tools.ApiPublisher.Core/Versioning/ISourceEdFiApiVersionMetadataProvider.md)
- **Used By**: Unknown