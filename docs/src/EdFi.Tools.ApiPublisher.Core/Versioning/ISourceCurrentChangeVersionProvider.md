# ISourceCurrentChangeVersionProvider Interface

## CLASS OVERVIEW

**Purpose**: Defines a contract for retrieving the current change version from a source system.
**Architectural Role**: Service/Provider Interface. This interface abstracts the mechanism for obtaining the latest change version, allowing different implementations to be plugged in.
**Design Patterns**: Strategy Pattern (by defining an interface for different version retrieval strategies).
**Key Responsibilities**:
*   Provide a mechanism to asynchronously fetch the current change version.
*   Abstract the source of the change version, allowing for diverse implementations (e.g., API, database, file).

## TECHNICAL DETAILS

### Dependencies

This interface has no direct external dependencies beyond the .NET `System.Threading.Tasks` namespace. Implementations of this interface will have their own specific dependencies.

### Configuration

This interface itself is not configurable. Configuration would be handled by the concrete implementations that adhere to this interface.

### Error Handling

Implementations of this interface are expected to handle potential errors during the retrieval of the change version. This might include network issues, authentication failures, or data parsing errors. The return type `long?` allows for indicating that a version could not be retrieved (by returning `null`).

### Performance Considerations

The performance of retrieving the change version is entirely dependent on the implementation. Implementations that fetch data from remote APIs or databases should consider caching and efficient data retrieval strategies.

### Thread Safety

The interface itself is thread-safe as it only defines a method signature. The thread safety of any concrete implementation will depend on its internal design and how it manages shared resources.

## API REFERENCE

### Method Summary

| Method Name | Description |
|---|---|
| `GetCurrentChangeVersionAsync` | Asynchronously retrieves the current change version from the source. |

## METHOD DOCUMENTATION

### `Task<long?> GetCurrentChangeVersionAsync()`
<!-- METHOD: GetCurrentChangeVersionAsync -->

**Purpose**: Asynchronously retrieves the current change version from the source system.

**Parameters**:
None

**Returns**: `Task<long?>` - A task that, when completed, contains the current change version as a `long` value, or `null` if the version could not be retrieved.

**Throws**:
*   Implementations may throw exceptions for specific error conditions (e.g., `HttpRequestException`, `InvalidOperationException`) if the version cannot be obtained.

**Example**:
```csharp
// Assuming 'provider' is an instance of a class implementing ISourceCurrentChangeVersionProvider
long? currentVersion = await provider.GetCurrentChangeVersionAsync();

if (currentVersion.HasValue)
{
    Console.WriteLine($"Current change version: {currentVersion.Value}");
}
else
{
    Console.WriteLine("Could not retrieve the current change version.");
}
```

**Notes**:
- This method is designed to be non-blocking, allowing other operations to proceed while the version is being fetched.
- The nullable `long?` return type is crucial for scenarios where the change version might not be available or retrievable.

<!-- END_METHOD: GetCurrentChangeVersionAsync -->

## USAGE EXAMPLES

### Basic Retrieval

This example demonstrates how a consumer might use an implementation of `ISourceCurrentChangeVersionProvider` to get the latest change version.

```csharp
// Assume 'apiPublisherService' is a class that uses ISourceCurrentChangeVersionProvider
public class ApiPublisherService
{
    private readonly ISourceCurrentChangeVersionProvider _versionProvider;

    public ApiPublisherService(ISourceCurrentChangeVersionProvider versionProvider)
    {
        _versionProvider = versionProvider;
    }

    public async Task PublishChangesAsync()
    {
        long? currentVersion = await _versionProvider.GetCurrentChangeVersionAsync();

        if (!currentVersion.HasValue)
        {
            // Handle the case where the version could not be retrieved
            Console.WriteLine("Failed to get current change version. Aborting publish.");
            return;
        }

        Console.WriteLine($"Starting publish process with change version: {currentVersion}");
        // ... proceed with publishing logic using currentVersion
    }
}

// Example of how ApiPublisherService might be instantiated and used:
// var mockVersionProvider = new Mock<ISourceCurrentChangeVersionProvider>();
// mockVersionProvider.Setup(p => p.GetCurrentChangeVersionAsync()).ReturnsAsync(12345L);
// var publisher = new ApiPublisherService(mockVersionProvider.Object);
// await publisher.PublishChangesAsync();
```

## RELATIONSHIPS

**Depends On**:
*   `[System.Threading.Tasks.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task)` - For asynchronous operations.

**Used By**:
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)` - Likely uses this interface to determine the starting point for streaming changes.

**See Also**:
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)` - Potentially related to versioning concepts within the project.