## File: ISourceTotalCountProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides a mechanism to retrieve the total count of resources from a source API.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Attempts to fetch the total count of a specific resource.
    - Returns a boolean indicating success and the count if successful.
    - Integrates with error handling mechanisms.
- **Design Patterns**: Strategy (likely, as different implementations could exist for different source types)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `EdFi.Tools.ApiPublisher.Core.Configuration.Options`, `EdFi.Tools.ApiPublisher.Core.Processing.ChangeWindow`, `EdFi.Tools.ApiPublisher.Core.Processing.Messages.ErrorItemMessage`, `System.Threading.CancellationToken`.
- **Error Handling**: Utilizes an `ITargetBlock<ErrorItemMessage>` for reporting errors encountered during count retrieval.
- **Performance**: The efficiency of retrieving the total count is dependent on the underlying implementation and the source API's performance.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| TryGetTotalCountAsync | Asynchronously attempts to retrieve the total count of a resource. |

### 4. MAIN METHODS
- **Signature**: `Task<(bool, long)> TryGetTotalCountAsync(string resourceUrl, Options options, ChangeWindow changeWindow, ITargetBlock<ErrorItemMessage> errorHandlingBlock, CancellationToken cancellationToken)`
- **Purpose**: Asynchronously attempts to retrieve the total count of a specified resource from the source.
- **Key Parameters**:
    - `resourceUrl`: The URL of the resource to count.
    - `options`: Configuration options for the API publisher.
    - `changeWindow`: Defines the time window for changes.
    - `errorHandlingBlock`: A dataflow block for handling errors.
    - `cancellationToken`: To signal cancellation.
- **Returns**: A tuple containing a boolean indicating success and the total count (long) if successful.

### 5. RELATIONSHIPS
- **Depends On**: [`ChangeWindow`](../Processing/ChangeWindow.md), [`Options`](../Configuration/Options.md), [`ErrorItemMessage`](../Processing/Messages/ErrorItemMessage.md)
- **Used By**: `StreamingResourceProcessor`