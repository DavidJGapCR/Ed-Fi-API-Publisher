## File: EdFiApiStreamResourcePageMessageHandler.cs

### 1. OVERVIEW
- **Purpose**: Handles the retrieval and processing of paginated resource data from an Ed-Fi API source.
- **Architectural Role**: Service/Handler
- **Key Responsibilities**:
    - Fetches pages of resource data from the source Ed-Fi API using offset/limit pagination.
    - Implements retry logic for transient API failures and rate limiting.
    - Transforms raw API response content into processable messages.
- **Design Patterns**: Strategy (for handling different paging strategies, though currently focused on offset/limit), Decorator (for applying retry and rate limiting policies).

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ISourceEdFiApiClientProvider` for API client access, `IRateLimiting` for rate limiting, `ApiRequestHelper` for constructing query parameters, `RequestHelpers` for sending HTTP requests, `Polly` for resilience policies.
- **Error Handling**: Catches API call exceptions, JSON parsing errors, and rate limit rejections, publishing `ErrorItemMessage` to a designated error handling block.
- **Performance**: Utilizes `Polly` for exponential backoff retries and integrates with an `IRateLimiting` implementation to manage API request rates.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `HandleStreamResourcePageAsync<TProcessDataMessage>` | Handles the asynchronous processing of a page of resource data from the source API. |

### 4. MAIN METHODS
- **Signature**: `async Task<IEnumerable<TProcessDataMessage>> HandleStreamResourcePageAsync<TProcessDataMessage>(StreamResourcePageMessage<TProcessDataMessage> message, Options options, ITargetBlock<ErrorItemMessage> errorHandlingBlock)`
- **Purpose**: Retrieves a page of resource data from the source API, applies resilience policies, and transforms it into processable messages.
- **Key Parameters**:
    - `message`: Contains information about the resource page to retrieve (URL, offset, limit, change window).
    - `options`: Configuration options for the API publisher, including retry and rate limiting settings.
    - `errorHandlingBlock`: A dataflow block to send error messages to.
- **Returns**: An enumerable collection of `TProcessDataMessage` representing the processed data from the page.

### 5. RELATIONSHIPS
- **Depends On**: [`ChangeWindow`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/ChangeWindow.md), [`RequestHelpers`](../../../Helpers/RequestHelpers.md), [`ApiRequestHelper`](../../../../EdFi.Tools.ApiPublisher.Core/Helpers/ApiRequestHelper.md), [`Options`](../../../../EdFi.Tools.ApiPublisher.Core/Configuration/ApiPublisherSettings.md), [`ErrorItemMessage`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/Messages/ErrorItemMessage.md), [`IStreamResourcePageMessageHandler`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/Handlers/IStreamResourcePageMessageHandler.md), [`IRateLimiting`](../../../../EdFi.Tools.ApiPublisher.Core/Configuration/IRateLimiting.md), [`StreamResourcePageMessage`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/Messages/StreamResourcePageMessage.md), [`ISourceEdFiApiClientProvider`](../../../ApiClientManagement/ISourceEdFiApiClientProvider.md)
- **Used By**: (Unknown from provided context)