# IRateLimiting<TResult> Interface

**Purpose**: Defines a contract for implementing rate limiting strategies for asynchronous operations.
**Architectural Role**: Configuration / Service Abstraction
**Design Patterns**: Strategy (for defining different rate limiting policies)
**Key Responsibilities**:
*   Provides a mechanism to retrieve a rate limiting policy.
*   Offers a method to execute an action under the defined rate limiting policy.

## TECHNICAL DETAILS

### Dependencies
This interface relies on the `Polly` library for its rate limiting capabilities. Specifically, it uses `Polly.RateLimit` and `Polly.IAsyncPolicy`.

### Thread Safety
The thread safety of the implementation of this interface will depend on the concrete class that implements it. Consumers should consult the documentation of the specific implementation.

## API REFERENCE

### Method Summary

| Method Signature | Description |
|---|---|
| `IAsyncPolicy<TResult> GetRateLimitingPolicy()` | Retrieves the asynchronous rate limiting policy. |
| `Task<TResult> ExecuteAsync(Func<Task<TResult>> action)` | Executes a given asynchronous action, applying the configured rate limiting policy. |

## METHOD DOCUMENTATION

### `IAsyncPolicy<TResult> GetRateLimitingPolicy()`
<!-- METHOD: GetRateLimitingPolicy -->

**Purpose**: Retrieves the asynchronous rate limiting policy configured for this instance.

**Parameters**:
None

**Returns**: `IAsyncPolicy<TResult>` - The Polly asynchronous policy that enforces rate limiting.

**Example**:
```csharp
// Assuming 'rateLimiter' is an instance of a class implementing IRateLimiting<HttpResponseMessage>
IAsyncPolicy<HttpResponseMessage> policy = rateLimiter.GetRateLimitingPolicy();
```

**Notes**:
- This method is intended to be called by the `ExecuteAsync` method internally or by consumers who need direct access to the policy for advanced scenarios.

<!-- END_METHOD: GetRateLimitingPolicy -->

### `Task<TResult> ExecuteAsync(Func<Task<TResult>> action)`
<!-- METHOD: ExecuteAsync -->

**Purpose**: Executes a given asynchronous action, ensuring that it adheres to the configured rate limiting policy.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| action | `Func<Task<TResult>>` | An asynchronous function that represents the operation to be executed. |

**Returns**: `Task<TResult>` - A task that represents the asynchronous operation, returning the result of the executed action.

**Throws**:
- `Exception`: Any exception thrown by the `action` delegate that is not handled by the rate limiting policy.

**Example**:
```csharp
// Assuming 'rateLimiter' is an instance of a class implementing IRateLimiting<HttpResponseMessage>
// and 'apiCallAction' is a Func<Task<HttpResponseMessage>> representing an API call.
HttpResponseMessage response = await rateLimiter.ExecuteAsync(apiCallAction);
```

**Notes**:
- This method is the primary way to execute operations that require rate limiting.
- The underlying implementation will wrap the provided `action` with the rate limiting policy.

<!-- END_METHOD: ExecuteAsync -->

## USAGE EXAMPLES

### Basic Rate Limited Execution
This example demonstrates how to use an implementation of `IRateLimiting` to execute an API call with rate limiting.

```csharp
// Assume 'apiClient' is an HttpClient and 'rateLimiter' is an instance of a class
// implementing IRateLimiting<HttpResponseMessage> configured for a specific rate.

Func<Task<HttpResponseMessage>> apiCall = async () =>
{
    Console.WriteLine($"Making API call at {DateTime.UtcNow}");
    return await apiClient.GetAsync("https://api.example.com/resource");
};

try
{
    HttpResponseMessage response = await rateLimiter.ExecuteAsync(apiCall);
    response.EnsureSuccessStatusCode();
    Console.WriteLine("API call successful.");
}
catch (Exception ex)
{
    Console.WriteLine($"API call failed: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On
*   `Polly.IAsyncPolicy<TResult>`: Used to define and apply asynchronous resilience policies, including rate limiting.
*   `Polly.RateLimit.RateLimitPolicy`: The underlying Polly policy type often used for rate limiting.
*   `System.Func<Task<TResult>>`: Represents the asynchronous action to be executed.

### Used By
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses `IRateLimiting` to control the rate of API calls during resource processing.

### See Also
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: (Contextual dependency, not directly related to IRateLimiting's core function but might be used in conjunction with it).