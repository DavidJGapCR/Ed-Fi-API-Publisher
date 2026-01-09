## File: EdFiApiSourceTotalCountProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides the total count of resources from an Ed-Fi API source, supporting change tracking and processing.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Retrieves total resource counts from the Ed-Fi API using `totalCount=true` query parameter.
    - Implements retry logic for transient API failures and rate limiting.
    - Handles API errors and publishes them to an error handling block.
- **Design Patterns**: Retry Pattern (Polly)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ISourceEdFiApiClientProvider`, `IRateLimiting`, `ApiRequestHelper`, `RequestHelpers`, `Polly` for resilience.
- **Error Handling**: Catches `RateLimitRejectedException`, handles non-success status codes, and logs/publishes errors for unrecoverable issues like missing `total-count` headers or parsing failures.
- **Performance**: Utilizes `limit=1` and `totalCount=true` for efficient count retrieval. Implements exponential backoff for retries.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `TryGetTotalCountAsync` | Attempts to retrieve the total count of resources for a given URL, applying retry and rate limiting policies. |
| `HandleResourceCountRequestErrorAsync` | Logs and publishes an error message for a failed resource count request. |

### 4. MAIN METHODS
- **Signature**: `Task<(bool, long)> TryGetTotalCountAsync(string resourceUrl, Options options, ChangeWindow changeWindow, ITargetBlock<ErrorItemMessage> errorHandlingBlock, CancellationToken cancellationToken)`
- **Purpose**: Asynchronously attempts to get the total count of a resource from the Ed-Fi API.
- **Key Parameters**:
    - `resourceUrl`: The API endpoint for the resource.
    - `options`: Configuration options for the API publisher.
    - `changeWindow`: Defines the time window for change tracking.
    - `errorHandlingBlock`: A dataflow block to send error messages to.
    - `cancellationToken`: For cancellation of the operation.
- **Returns**: A tuple containing a boolean indicating success and the total count (long).

### 5. RELATIONSHIPS
- **Depends On**:
    - [`ApiRequestHelper`](../../../../EdFi.Tools.ApiPublisher.Core/Helpers/ApiRequestHelper.md)
    - [`ChangeWindow`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/ChangeWindow.md)
    - [`ErrorItemMessage`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/Messages/ErrorItemMessage.md)
    - [`IRateLimiting`](../../../../EdFi.Tools.ApiPublisher.Core/Configuration/IRateLimiting.md)
    - [`Options`](../../../../EdFi.Tools.ApiPublisher.Core/Configuration/ApiPublisherSettings.md)
    - [`RequestHelpers`](../../../Helpers/RequestHelpers.md)
    - [`ResourcePathHelper`](../../../../EdFi.Tools.ApiPublisher.Core/Helpers/ResourcePathHelper.md)
    - [`ISourceEdFiApiClientProvider`](../../../ApiClientManagement/ISourceEdFiApiClientProvider.md)
    - [`ISourceTotalCountProvider`](../../../../EdFi.Tools.ApiPublisher.Core/Counting/ISourceTotalCountProvider.md)
- **Used By**:
    - [`StreamingResourceProcessor`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md)