# PollyRateLimiter Class

## Class Overview

**Purpose**: Implements rate limiting and retry logic for asynchronous operations using Polly policies.
**Architectural Role**: Configuration/Utility
**Design Patterns**: Strategy (for defining retry and rate limiting strategies), Decorator (implicitly, by wrapping actions with policies)
**Key Responsibilities**:
*   Configures and applies rate limiting to asynchronous operations.
*   Implements a retry mechanism for rate limit exceeded exceptions.
*   Provides a policy that can be applied to execution flows.

## Technical Details

### Dependencies

*   **Polly**: A .NET resilience and transient-fault-handling library that allows developers to express resilience strategies like retries, timeouts, circuit breakers, bulkheads, and rate limiting in a fluent and reusable way.
*   **Serilog**: A popular logging library for .NET, used here for recording rate limiting events and errors.

### Configuration

The `PollyRateLimiter` is configured via an `Options` object (presumably an instance of `ApiPublisherSettings.Options` or a similar configuration class) which should provide the following parameters:
*   `RateLimitNumberExecutions`: The number of executions allowed within the specified time window.
*   `RateLimitTimeSeconds`: The duration of the time window in seconds for rate limiting.
*   `RateLimitMaxRetries`: The maximum number of retries to attempt when a `RateLimitRejectedException` occurs.

### Error Handling

The class handles `RateLimitRejectedException` by logging a fatal error and re-throwing it, indicating that the rate limit has been permanently exceeded for the current attempt. Other exceptions encountered during execution are also logged as fatal and re-thrown. The retry policy specifically targets `RateLimitRejectedException`.

### Thread Safety

The `PollyRateLimiter` is designed to be thread-safe. The Polly policies are immutable once created, and the internal logger is thread-safe. The `ExecuteAsync` method operates on a provided `Func<Task<TResult>>` which is expected to be thread-safe if called concurrently.

## API Reference

### Method Summary

| Method Name      | Description                                                                                             |
|------------------|---------------------------------------------------------------------------------------------------------|
| `ExecuteAsync`   | Executes an asynchronous action with the configured rate limiting and retry policies applied.           |
| `GetRateLimitingPolicy` | Returns the combined Polly policy that includes both rate limiting and retry logic.                    |

### Property Summary

This class does not have any public properties.

## Method Documentation

### `ExecuteAsync`
<!-- METHOD: ExecuteAsync -->

**Purpose**: Executes an asynchronous action, applying the configured rate limiting and retry policies.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| action | `Func<Task<TResult>>` | The asynchronous operation to execute. |

**Returns**: `Task<TResult>` - A task that represents the asynchronous operation, returning the result of the executed action.

**Throws**:
- `RateLimitRejectedException`: If the rate limit is exceeded and retries are exhausted.
- `Exception`: For any other unhandled exceptions during the execution of the action.

**Example**:
```csharp
// Assuming 'rateLimiter' is an instance of PollyRateLimiter<HttpResponseMessage>
var apiCallAction = async () => await httpClient.GetAsync("https://api.example.com/data");
HttpResponseMessage response = await rateLimiter.ExecuteAsync(apiCallAction);
```

**Notes**:
- This method first attempts to execute the action directly via the `_rateLimiter` policy.
- If a `RateLimitRejectedException` is caught by the `ExecuteAsync` method itself (meaning the `_retryPolicyForRateLimit` did not catch it, which is unlikely given the policy wrapping), it logs a fatal error.
- Any other exceptions are also logged as fatal.

<!-- END_METHOD: ExecuteAsync -->

### `GetRateLimitingPolicy`
<!-- METHOD: GetRateLimitingPolicy -->

**Purpose**: Returns the combined Polly asynchronous policy that enforces rate limiting and retries.

**Parameters**:
None

**Returns**: `IAsyncPolicy<TResult>` - The Polly asynchronous policy object.

**Throws**:
None

**Example**:
```csharp
// Get the policy and use it to execute an action
var rateLimiter = new PollyRateLimiter<HttpResponseMessage>(options);
var policy = rateLimiter.GetRateLimitingPolicy();

var apiCallAction = async () => await httpClient.GetAsync("https://api.example.com/data");
HttpResponseMessage response = await policy.ExecuteAsync(apiCallAction);
```

**Notes**:
- This method returns a policy that first applies the retry logic (`_retryPolicyForRateLimit`) and then the rate limiting logic (`_rateLimiter`). This ensures that if a rate limit is hit, Polly will attempt to retry before giving up.

<!-- END_METHOD: GetRateLimitingPolicy -->

## Usage Examples

### Basic Instantiation and Usage

This example demonstrates how to create an instance of `PollyRateLimiter` and use its `ExecuteAsync` method to perform a rate-limited operation.

```csharp
// Assume 'options' is a configured instance of ApiPublisherSettings.Options
// For example:
var options = new ApiPublisherSettings.Options
{
    RateLimitNumberExecutions = 10,
    RateLimitTimeSeconds = 60,
    RateLimitMaxRetries = 3
};

var rateLimiter = new PollyRateLimiter<HttpResponseMessage>(options);

// Define the asynchronous action to be executed
Func<Task<HttpResponseMessage>> apiCall = async () =>
{
    using (var httpClient = new HttpClient())
    {
        // Replace with your actual API endpoint
        return await httpClient.GetAsync("https://your.api.endpoint/resource");
    }
};

try
{
    // Execute the action with rate limiting and retries
    HttpResponseMessage response = await rateLimiter.ExecuteAsync(apiCall);
    Console.WriteLine($"API call successful. Status Code: {response.StatusCode}");
}
catch (RateLimitRejectedException)
{
    Console.WriteLine("Rate limit exceeded. Please try again later.");
}
catch (Exception ex)
{
    Console.WriteLine($"An error occurred: {ex.Message}");
}
```

### Using the Policy Directly

This example shows how to obtain the combined rate limiting and retry policy and apply it manually to an asynchronous operation.

```csharp
// Assume 'options' is a configured instance of ApiPublisherSettings.Options
var options = new ApiPublisherSettings.Options
{
    RateLimitNumberExecutions = 5,
    RateLimitTimeSeconds = 30,
    RateLimitMaxRetries = 5
};

var rateLimiter = new PollyRateLimiter<string>(options);
var rateLimitingPolicy = rateLimiter.GetRateLimitingPolicy();

// Define the asynchronous action
Func<Task<string>> fetchData = async () =>
{
    // Simulate an API call that might be rate-limited
    await Task.Delay(100); // Simulate network latency
    // In a real scenario, this would be an HTTP call or similar
    return "Data fetched successfully";
};

try
{
    // Execute the action using the obtained policy
    string result = await rateLimitingPolicy.ExecuteAsync(fetchData);
    Console.WriteLine($"Operation result: {result}");
}
catch (RateLimitRejectedException)
{
    Console.WriteLine("Operation failed due to rate limiting after multiple retries.");
}
catch (Exception ex)
{
    Console.WriteLine($"An unexpected error occurred: {ex.Message}");
}
```

## Relationships

### Depends On

*   `[IRateLimiting](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\IRateLimiting.md)`: This class implements the `IRateLimiting` interface, defining a contract for rate limiting capabilities.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: The constructor of `PollyRateLimiter` depends on an `Options` object to configure the rate limiting and retry parameters.
*   `Polly.RateLimit.AsyncRateLimitPolicy<TResult>`: The core Polly policy for rate limiting.
*   `Polly.Retry.AsyncRetryPolicy<TResult>`: The core Polly policy for retrying operations.
*   `System.Threading.RateLimiting.RateLimitRejectedException`: The exception type thrown by Polly when rate limits are exceeded.
*   `Serilog.ILogger`: Used for logging events and errors.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This class likely uses `PollyRateLimiter` to manage the rate at which it processes and publishes streaming resources.

### See Also

*   `[IRateLimiting](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\IRateLimiting.md)`: Interface defining rate limiting contracts.
*   `[ApiPublisherSettings](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Contains the `Options` class used for configuring the rate limiter.