# EdFiApiStreamResourcePageMessageHandler

**Purpose**: Handles the retrieval and processing of a single page of resource data from a source Ed-Fi API.
**Architectural Role**: Service/Handler
**Design Patterns**: Strategy (implicitly, as it implements `IStreamResourcePageMessageHandler`), Dependency Injection
**Key Responsibilities**:
- Retrieves a page of data from the source Ed-Fi API using offset/limit pagination.
- Implements retry logic for transient API failures.
- Integrates with rate limiting mechanisms if configured.
- Transforms the raw API response into a list of `TProcessDataMessage` objects.
- Handles JSON parsing errors and reports them via an error handling block.

## TECHNICAL DETAILS

### Dependencies

This handler relies on several key components to function:

*   **`ISourceEdFiApiClientProvider`**: To obtain an authenticated `EdFiApiClient` instance for interacting with the source API.
*   **`IRateLimiting<HttpResponseMessage>`**: An optional dependency for applying rate limiting policies to API requests.
*   **`ApiRequestHelper`**: Provides utility methods for constructing API request URIs, specifically for adding change window parameters.
*   **`RequestHelpers`**: Contains methods for sending HTTP requests to the Ed-Fi API, including retry and rate limiting integration.
*   **`Polly` library**: Used for implementing resilience patterns such as `WaitAndRetryAsync` and rate limiting policies.
*   **`Serilog`**: For logging diagnostic and error information.

### Configuration

The behavior of this handler can be influenced by the `Options` object passed to its `HandleStreamResourcePageAsync` method, specifically:

*   `Options.RetryStartingDelayMilliseconds`: Configures the initial delay for exponential backoff retries.
*   `Options.MaxRetryAttempts`: Sets the maximum number of retries for transient API failures.
*   `Options.EnableRateLimit`: A boolean flag to enable or disable rate limiting.
*   `Options.UseReversePaging`: A boolean flag to indicate if reverse paging is being used (though this handler primarily supports forward paging with offset/limit).

### Error Handling

The handler employs a robust error handling strategy:

*   **Transient Failures**: API requests that return potentially transient HTTP status codes (e.g., 5xx) are retried using an exponential backoff strategy.
*   **Rate Limiting**: If rate limiting is enabled and a `RateLimitRejectedException` is encountered, a fatal error is logged, and processing for that page stops.
*   **JSON Parsing Errors**: If the response content cannot be parsed as JSON, an `ErrorItemMessage` is posted to the `errorHandlingBlock`, and processing for that page stops.
*   **General Exceptions**: Any other unhandled exceptions during the process are caught, logged as errors, and an `ErrorItemMessage` is posted to the `errorHandlingBlock`.
*   **Non-Success Status Codes**: If an API request returns a non-success status code (other than a transient failure handled by retry), an `ErrorItemMessage` is posted, and processing for that page stops.

### Performance Considerations

*   The handler processes data page by page, which is generally efficient for large datasets.
*   The use of `ConfigureAwait(false)` on `ReadAsStringAsync` helps to avoid potential deadlocks in asynchronous operations.
*   The `Polly` library's retry and rate limiting policies are designed to be performant.

### Thread Safety

The `EdFiApiStreamResourcePageMessageHandler` is designed to be thread-safe. Its dependencies (`ISourceEdFiApiClientProvider`, `IRateLimiting`) are expected to be thread-safe, and the handler itself does not maintain mutable state across calls to `HandleStreamResourcePageAsync` that would introduce thread safety issues.

## API REFERENCE

### Method Summary

| Method Signature | Description |
|---|---|
| `Task<IEnumerable<TProcessDataMessage>> HandleStreamResourcePageAsync<TProcessDataMessage>(StreamResourcePageMessage<TProcessDataMessage> message, Options options, ITargetBlock<ErrorItemMessage> errorHandlingBlock)` | Handles a single page of resource data from the source Ed-Fi API, processing it into a collection of messages for further processing. |

## METHOD DOCUMENTATION

### `Task<IEnumerable<TProcessDataMessage>> HandleStreamResourcePageAsync<TProcessDataMessage>(StreamResourcePageMessage<TProcessDataMessage> message, Options options, ITargetBlock<ErrorItemMessage> errorHandlingBlock)`
<!-- METHOD: HandleStreamResourcePageAsync -->

**Purpose**: Handles a single page of resource data from the source Ed-Fi API, processing it into a collection of messages for further processing. This method orchestrates the retrieval of a page of data, applies resilience policies (retries and rate limiting), transforms the response into domain-specific messages, and handles potential errors.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `message` | `StreamResourcePageMessage<TProcessDataMessage>` | The message containing details about the resource page to retrieve, including the resource URL, offset, limit, and change window. |
| `options` | `Options` | The overall API publisher options, which include retry settings, rate limiting configuration, and paging preferences. |
| `errorHandlingBlock` | `ITargetBlock<ErrorItemMessage>` | A dataflow block to which any errors encountered during processing will be posted. |

**Returns**: `Task<IEnumerable<TProcessDataMessage>>` - An enumerable collection of `TProcessDataMessage` objects representing the processed items from the page, or an empty enumerable if an error occurred or cancellation was requested.

**Throws**:
- `NullReferenceException`: If `message.Offset` or `message.Limit` is null, as these are expected for Ed-Fi ODS API paging.

**Example**:
```csharp
// Assuming you have a populated StreamResourcePageMessage, Options, and an errorHandlingBlock
var handler = new EdFiApiStreamResourcePageMessageHandler(sourceApiClientProvider, rateLimiter);
var processedItems = await handler.HandleStreamResourcePageAsync<MyProcessDataMessage>(
    resourcePageMessage,
    publisherOptions,
    errorHandlingBlock);

// processedItems now contains the transformed messages for the page.
```

**Notes**:
- This method implements a `do-while(true)` loop that continues fetching pages until an explicit `break` statement is encountered, typically due to an error, successful completion of the final page, or cancellation.
- The `changeWindowQueryStringParameters` are generated using `ApiRequestHelper.GetChangeWindowQueryStringParameters` to filter data based on a specified time window.
- The `Polly` library is used to define a `retryPolicy` for transient HTTP failures and to wrap it with an optional rate limiting policy.
- The core API call is made using `RequestHelpers.SendGetRequestAsync`, which abstracts the actual HTTP request and integrates with the defined policies.
- The response content is read as a string and then processed by `message.CreateProcessDataMessages` to transform the raw JSON into the desired `TProcessDataMessage` objects.
- A check is performed to see if the final page was full, which, if `!options.UseReversePaging`, indicates that more data might exist and the `offset` is incremented to fetch the next page.
- Cancellation is checked at the beginning of each loop iteration to allow for graceful termination.

<!-- END_METHOD: HandleStreamResourcePageAsync -->

## USAGE EXAMPLES

### Basic Page Retrieval and Processing

This example demonstrates how to instantiate and use the `EdFiApiStreamResourcePageMessageHandler` to fetch and process a single page of resources.

```csharp
// Assume these are already initialized:
// ISourceEdFiApiClientProvider sourceApiClientProvider;
// IRateLimiting<HttpResponseMessage> rateLimiter; // Can be null if not using rate limiting
// Options publisherOptions;
// ITargetBlock<ErrorItemMessage> errorHandlingBlock;

// Create an instance of the handler
var pageMessageHandler = new EdFiApiStreamResourcePageMessageHandler(sourceApiClientProvider, rateLimiter);

// Prepare the message for the page to be processed
var resourcePageMessage = new StreamResourcePageMessage<SomeProcessDataType>
{
    ResourceUrl = "/students",
    Offset = 0,
    Limit = 100,
    ChangeWindow = null, // Or a specific ChangeWindow object
    CancellationSource = new CancellationTokenSource()
};

// Process the page
IEnumerable<SomeProcessDataType> processedData = await pageMessageHandler.HandleStreamResourcePageAsync(
    resourcePageMessage,
    publisherOptions,
    errorHandlingBlock);

// 'processedData' now contains the items from the first page, transformed into SomeProcessDataType.
// Any errors would have been posted to 'errorHandlingBlock'.
```

### Handling Errors During Page Processing

This example illustrates how errors encountered during page processing are captured and handled.

```csharp
// Assume the same setup as the basic example, including an initialized errorHandlingBlock

// Configure the errorHandlingBlock to process errors (e.g., log them)
var errorProcessingOptions = new DataflowLinkOptions { PropagateCompletion = true };
var errorLoggerBlock = new ActionBlock<ErrorItemMessage>(async error =>
{
    // Log the error details
    Log.Error("API Publisher Error: Method={Method}, ResourceUrl={ResourceUrl}, Status={ResponseStatus}, Exception={Exception}",
        error.Method, error.ResourceUrl, error.ResponseStatus, error.Exception?.Message);

    if (!string.IsNullOrEmpty(error.ResponseContent))
    {
        Log.Error("Response Content: {ResponseContent}", error.ResponseContent);
    }
});
errorHandlingBlock.LinkTo(errorLoggerBlock, errorProcessingOptions);


// ... (instantiate pageMessageHandler and prepare resourcePageMessage as before)

// Process the page
IEnumerable<SomeProcessDataType> processedData = await pageMessageHandler.HandleStreamResourcePageAsync(
    resourcePageMessage,
    publisherOptions,
    errorHandlingBlock);

// After this call, if any errors occurred (e.g., API returned 500, JSON parsing failed),
// they would have been sent to the errorHandlingBlock and processed by the errorLoggerBlock.
```

## RELATIONSHIPS

### Depends On

*   `[EdFiApiStreamResourcePageMessageHandler](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Source\MessageHandlers\EdFiApiStreamResourcePageMessageHandler.cs)`: The class being documented.
*   `[ApiRequestHelper](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\ApiRequestHelper.cs)`: Used for constructing query string parameters for change windows.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.cs)`: Represents an error item to be posted to the error handling block.
*   `[IStreamResourcePageMessageHandler](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageHandler.cs)`: The interface implemented by this class.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.cs)`: Contains configuration settings for the API publisher, including retry and rate limiting options.
*   `[RequestHelpers](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Helpers\RequestHelpers.cs)`: Provides utility methods for sending HTTP requests.
*   `[StreamResourcePageMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.cs)`: The input message containing details about the resource page.
*   `[ISourceEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ISourceEdFiApiClientProvider.cs)`: Provides access to the source Ed-Fi API client.
*   `[IRateLimiting](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\IRateLimiting.cs)`: Interface for rate limiting strategies.
*   `[Polly.Retry.AsyncRetryPolicy](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageHandler.cs)`: Used for implementing retry logic.
*   `[Polly.RateLimit.AsyncRateLimitPolicy](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageHandler.cs)`: Used for implementing rate limiting.
*   `[System.Threading.Tasks.Dataflow.ITargetBlock](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageHandler.cs)`: Represents a target for dataflow operations, used for error handling.
*   `[Newtonsoft.Json.Linq.JArray](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageHandler.cs)`: Used for parsing JSON responses.
*   `[Serilog.ILogger](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageHandler.cs)`: Used for logging.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.cs)`: Likely uses this handler to process pages of streamed resources.

### See Also

*   `[IStreamResourcePageMessageHandler](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageHandler.cs)`: The interface defining the contract for stream resource page handlers.
*   `[StreamResourcePageMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\StreamResourcePageMessage.cs)`: The message structure used to pass page information.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.cs)`: The message structure used for reporting errors.
*   `[ApiRequestHelper](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\ApiRequestHelper.cs)`: Related helper for API request construction.
*   `[RequestHelpers](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Helpers\RequestHelpers.cs)`: Related helper for sending HTTP requests.