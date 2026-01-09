## File: SqliteSourceTotalCountProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides a mechanism to retrieve the total count of resources from a SQLite data source.
- **Architectural Role**: Data Access / Service
- **Key Responsibilities**:
    - Connects to a SQLite database.
    - Queries a `ResourceItemCount` table for a specific resource's count.
    - Returns the resource count or an indicator if the count is not found.
- **Design Patterns**: Factory Method (via `Func<SqliteConnection>`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Microsoft.Data.Sqlite` for database interaction.
- **Error Handling**: Returns a tuple `(bool, long)` where the boolean indicates success (count >= 0) and the long is the count. A count of -1 signifies the resource was not found.
- **Performance**: Direct SQL query execution for efficient count retrieval.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `TryGetTotalCountAsync` | Attempts to retrieve the total count for a given resource URL from the SQLite source. |

### 4. MAIN METHODS
- **`TryGetTotalCountAsync`**
    - **Signature**: `Task<(bool, long)> TryGetTotalCountAsync(string resourceUrl, Options options, ChangeWindow changeWindow, ITargetBlock<ErrorItemMessage> errorHandlingBlock, CancellationToken cancellationToken)`
    - **Purpose**: Asynchronously retrieves the total count of items for a specified resource from the SQLite database.
    - **Key Parameters**:
        - `resourceUrl`: The path of the resource to count.
        - `cancellationToken`: Token to signal cancellation.
    - **Returns**: A tuple containing a boolean indicating if the count was found and the total count as a long.

### 5. RELATIONSHIPS
- **Depends On**: [`ChangeWindow`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/ChangeWindow.md), [`ISourceTotalCountProvider`](../../../../EdFi.Tools.ApiPublisher.Core/Counting/ISourceTotalCountProvider.md), [`Options`](../../../../EdFi.Tools.ApiPublisher.Core/Configuration/ApiPublisherSettings.md), [`ErrorItemMessage`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/Messages/ErrorItemMessage.md)
- **Used By**: (No direct dependents identified in provided context)