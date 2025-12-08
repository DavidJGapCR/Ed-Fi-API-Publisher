# ExponentialBackOffHelper

**Purpose**: Provides a mechanism for implementing exponential back-off delays in thread execution.
**Architectural Role**: Utility/Helper
**Design Patterns**: None explicitly recognized.
**Key Responsibilities**:
*   Introduce delays into thread execution.
*   Implement an exponential increase in delay duration.
*   Log debug information about the delay.

## TECHNICAL DETAILS

### Dependencies

*   **Serilog**: Used for logging debug information about the delay.

### Thread Safety

This class is designed to be thread-safe as it operates on a static logger and a `ref` parameter for the delay, which is managed by the caller. The `Thread.Sleep` method itself is thread-safe.

## API REFERENCE

### Method Summary Table

| Method        | Description                                         |
|---------------|-----------------------------------------------------|
| `PerformDelay` | Introduces an exponential delay to the current thread. |

## METHOD DOCUMENTATION

### `PerformDelay(ref int delay)`
<!-- METHOD: PerformDelay -->

**Purpose**: Introduces an exponential delay to the current thread, doubling the delay duration for subsequent calls.

**Parameters**:

| Name  | Type | Description                                                                                             |
|-------|------|---------------------------------------------------------------------------------------------------------|
| delay | `ref int` | The current delay in milliseconds. This value will be doubled after the delay is performed. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- No explicit exceptions are thrown by this method. `Thread.Sleep` can throw `ThreadInterruptedException` if the thread is interrupted, but this is not explicitly handled here.

**Example**:
```csharp
int currentDelay = 100; // Initial delay of 100ms

// First call
ExponentialBackOffHelper.PerformDelay(ref currentDelay);
// currentDelay is now 200ms, and the thread slept for 100ms.

// Second call
ExponentialBackOffHelper.PerformDelay(ref currentDelay);
// currentDelay is now 400ms, and the thread slept for 200ms.
```

**Notes**:
- The `delay` parameter is passed by reference (`ref`) so that its value is updated and persisted across calls by the caller.
- The delay duration doubles with each invocation, which is a common strategy for handling transient errors or rate limiting.
- Debug logging is performed if the logger's minimum level is set to `Debug`.

<!-- END_METHOD: PerformDelay -->

## USAGE EXAMPLES

### Basic Exponential Back-off in a Retry Loop

This example demonstrates how `ExponentialBackOffHelper` can be used within a loop to retry an operation with increasing delays.

```csharp
using System;
using System.Threading;

// Assume SomeOperationThrowsTransientException() is a method that might fail temporarily.
// Assume MaxRetries and InitialDelay are defined constants.

int currentDelay = InitialDelay;
int retryCount = 0;

while (retryCount < MaxRetries)
{
    try
    {
        SomeOperationThrowsTransientException();
        Console.WriteLine("Operation succeeded.");
        break; // Exit loop on success
    }
    catch (TransientException ex) // Catch specific transient exceptions
    {
        retryCount++;
        Console.WriteLine($"Operation failed with transient error: {ex.Message}. Retrying in {currentDelay}ms (Attempt {retryCount}/{MaxRetries}).");

        ExponentialBackOffHelper.PerformDelay(ref currentDelay);

        if (retryCount >= MaxRetries)
        {
            Console.WriteLine("Maximum retries reached. Operation failed.");
            // Handle final failure
        }
    }
    catch (Exception ex) // Handle other exceptions
    {
        Console.WriteLine($"An unexpected error occurred: {ex.Message}");
        // Handle unexpected error, likely do not retry
        break;
    }
}
```

## RELATIONSHIPS

### Depends On

*   `[ILogger](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\ILogger.md)` - Used for logging debug messages.
*   `[Thread](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Thread.md)` - Used to pause the current thread's execution.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)` - This class likely uses `ExponentialBackOffHelper` to manage delays when processing streaming resources, potentially during API calls that might be rate-limited or experience temporary network issues.

### See Also

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`