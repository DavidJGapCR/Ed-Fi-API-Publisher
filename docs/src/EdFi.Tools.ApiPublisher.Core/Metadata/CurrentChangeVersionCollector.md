# `CurrentChangeVersionCollector`

**Purpose**: This class acts as a decorator for an existing `ISourceCurrentChangeVersionProvider`, intercepting the retrieved change version to record it using an `IPublishingOperationMetadataCollector`.

**Architectural Role**: Service / Decorator

**Design Patterns**: Decorator Pattern

**Key Responsibilities**:
* Retrieves the current change version from an underlying provider.
* Records the retrieved change version using a metadata collector.
* Returns the retrieved change version.

## TECHNICAL DETAILS

### Dependencies

* `EdFi.Tools.ApiPublisher.Core.Versioning.ISourceCurrentChangeVersionProvider`: The underlying provider responsible for fetching the actual current change version.
* `EdFi.Tools.ApiPublisher.Core.Metadata.IPublishingOperationMetadataCollector`: The collector used to store metadata about the publishing operation, specifically the current change version.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `GetCurrentChangeVersionAsync()` | Asynchronously retrieves the current change version and records it in the metadata collector. |

## METHOD DOCUMENTATION

### `GetCurrentChangeVersionAsync()`
<!-- METHOD: GetCurrentChangeVersionAsync -->

**Purpose**: Asynchronously retrieves the current change version from the configured source and records it using the `IPublishingOperationMetadataCollector`.

**Parameters**:
None

**Returns**: `Task<long?>` - A task that represents the asynchronous operation. The task result contains the current change version as a nullable long, or `null` if it cannot be determined.

**Throws**:
- None explicitly documented, but underlying `_currentChangeVersionProvider` might throw exceptions.

**Example**:
```csharp
// Assuming you have instances of ISourceCurrentChangeVersionProvider and IPublishingOperationMetadataCollector
var underlyingProvider = new SomeSourceChangeVersionProvider();
var metadataCollector = new SomeMetadataCollector();
var versionCollector = new CurrentChangeVersionCollector(underlyingProvider, metadataCollector);

long? currentVersion = await versionCollector.GetCurrentChangeVersionAsync();

if (currentVersion.HasValue)
{
    Console.WriteLine($"Current change version: {currentVersion.Value}");
}
else
{
    Console.WriteLine("Could not determine current change version.");
}
```

**Notes**:
- This method is part of the Decorator pattern, enhancing the behavior of the `ISourceCurrentChangeVersionProvider` it wraps.
- The `_metadataCollector.SetCurrentChangeVersion(currentChangeVersion)` call ensures that the retrieved version is logged or made available for other parts of the system.

<!-- END_METHOD: GetCurrentChangeVersionAsync -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to instantiate `CurrentChangeVersionCollector` and use its `GetCurrentChangeVersionAsync` method.

```csharp
using EdFi.Tools.ApiPublisher.Core.Metadata;
using EdFi.Tools.ApiPublisher.Core.Versioning;
using System.Threading.Tasks;

// Assume these are concrete implementations for demonstration
public class MockSourceChangeVersionProvider : ISourceCurrentChangeVersionProvider
{
    public Task<long?> GetCurrentChangeVersionAsync()
    {
        // Simulate fetching a version
        return Task.FromResult<long?>(12345);
    }
}

public class MockPublishingOperationMetadataCollector : IPublishingOperationMetadataCollector
{
    public long? CurrentChangeVersion { get; private set; }

    public void SetCurrentChangeVersion(long? changeVersion)
    {
        CurrentChangeVersion = changeVersion;
        Console.WriteLine($"Metadata Collector: Recorded current change version as {changeVersion}");
    }

    // Other methods of IPublishingOperationMetadataCollector would be implemented here
}

public class Program
{
    public static async Task Main(string[] args)
    {
        var mockProvider = new MockSourceChangeVersionProvider();
        var mockCollector = new MockPublishingOperationMetadataCollector();

        var versionCollector = new CurrentChangeVersionCollector(mockProvider, mockCollector);

        long? version = await versionCollector.GetCurrentChangeVersionAsync();

        Console.WriteLine($"Retrieved version: {version}");
        Console.WriteLine($"Recorded version in collector: {mockCollector.CurrentChangeVersion}");
    }
}
```

## RELATIONSHIPS

### Depends On

* `[ISourceCurrentChangeVersionProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceCurrentChangeVersionProvider.md)`: The dependency that provides the actual current change version.
* `[IPublishingOperationMetadataCollector](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\IPublishingOperationMetadataCollector.md)`: The dependency used to record the retrieved change version for operational metadata.

### Used By

* `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This class is likely used within the `StreamingResourceProcessor` to obtain and record the change version before processing streaming resources.

### See Also

* `[IPublishingOperationMetadataCollector](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\IPublishingOperationMetadataCollector.md)`: Interface for collecting metadata during publishing operations.
* `[ISourceCurrentChangeVersionProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceCurrentChangeVersionProvider.md)`: Interface for providing the current change version from a source.