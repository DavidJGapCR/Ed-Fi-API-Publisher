# IEdFiVersionsChecker Interface

## CLASS OVERVIEW

**Purpose**: Defines a contract for checking the compatibility of Ed-Fi API and Standard versions.
**Architectural Role**: Service Interface. This interface likely represents a service responsible for validating version compatibility.
**Design Patterns**: Not directly apparent from the interface definition, but implementations would likely employ Dependency Injection.
**Key Responsibilities**:
*   Initiate the version checking process.
*   Validate Ed-Fi API and Standard versions against expected compatibility rules.
*   Provide feedback on version compatibility.

## TECHNICAL DETAILS

### Dependencies

The `IEdFiVersionsChecker` interface itself has no direct runtime dependencies beyond the .NET framework's `System.Threading.Tasks`. Implementations of this interface will have dependencies on `ChangeProcessorConfiguration` and potentially other services for fetching API and Standard versions.

### Configuration

Implementations of this interface will utilize the `ChangeProcessorConfiguration` object to obtain necessary information for version checking, such as API endpoints, credentials, and potentially version-specific settings.

### Error Handling

Implementations should handle potential errors during version retrieval or comparison, such as network issues, invalid API responses, or incompatible version combinations. Specific exception types will depend on the implementation details.

### Performance Considerations

The performance of version checking will depend heavily on the implementation. If it involves network calls to external APIs, caching and efficient data retrieval will be crucial.

### Thread Safety

The interface itself does not dictate thread safety. Implementations must be designed to be thread-safe if they are intended to be used concurrently by multiple threads.

## API REFERENCE

### Method Summary Table

| Method Name         | Description                                           |
| ------------------- | ----------------------------------------------------- |
| CheckApiVersionsAsync | Checks Ed-Fi API and Standard versions for compatibility |

## METHOD DOCUMENTATION

### `Task CheckApiVersionsAsync(ChangeProcessorConfiguration configuration)`
<!-- METHOD: CheckApiVersionsAsync -->

**Purpose**: Asynchronously checks the Ed-Fi API and Standard versions for compatibility based on the provided configuration.

**Parameters**:
| Name | Type | Description |
|---|---|---|
| configuration | `ChangeProcessorConfiguration` | The configuration object containing details necessary for version checking, such as API endpoints and credentials. |

**Returns**: `Task` - An awaitable task representing the asynchronous operation. The method does not return a value, but exceptions may be thrown if compatibility checks fail.

**Throws**:
- `ArgumentNullException`: If the `configuration` parameter is null.
- `EdFiVersionCompatibilityException` (or a similar custom exception): If the Ed-Fi API and Standard versions are found to be incompatible.
- `HttpRequestException` (or similar network exceptions): If there are issues communicating with the Ed-Fi API endpoints.

**Example**:
```csharp
// Assuming 'checker' is an instance of a class implementing IEdFiVersionsChecker
// and 'config' is a valid ChangeProcessorConfiguration object.
await checker.CheckApiVersionsAsync(config);
```

**Notes**:
- This method is designed to be called before proceeding with data processing to ensure that the target Ed-Fi API is compatible with the expected Standard versions.
- Implementations should perform checks against both the Ed-Fi API's reported version and the expected Standard version.

<!-- END_METHOD: CheckApiVersionsAsync -->

## USAGE EXAMPLES

### Basic Version Check

This example demonstrates how to use `IEdFiVersionsChecker` to validate API versions before initiating a change processing operation.

```csharp
// Assume 'apiPublisherService' is an instance of a service that uses IEdFiVersionsChecker
// and 'changeProcessorConfiguration' is a populated ChangeProcessorConfiguration object.

public class ApiPublisherService
{
    private readonly IEdFiVersionsChecker _versionsChecker;
    // ... other dependencies

    public ApiPublisherService(IEdFiVersionsChecker versionsChecker /*, ...*/)
    {
        _versionsChecker = versionsChecker;
        // ...
    }

    public async Task ProcessChangesAsync(ChangeProcessorConfiguration configuration)
    {
        // First, check for version compatibility
        await _versionsChecker.CheckApiVersionsAsync(configuration);

        // If versions are compatible, proceed with processing
        // ... start streaming resource processor, etc.
    }
}
```

## RELATIONSHIPS

**Depends On**:
- `[ChangeProcessorConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ChangeProcessorConfiguration.md)`: Used to pass configuration details required for version checking.
- `[System.Threading.Tasks.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task)`: For asynchronous operation.

**Used By**:
- Classes that orchestrate the Ed-Fi API publishing process and require version validation before proceeding.

**See Also**:
- `[ChangeProcessorConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ChangeProcessorConfiguration.md)`: For understanding the configuration parameters.
- `[IStreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This interface is likely used in conjunction with version checking to ensure compatibility before processing data streams.