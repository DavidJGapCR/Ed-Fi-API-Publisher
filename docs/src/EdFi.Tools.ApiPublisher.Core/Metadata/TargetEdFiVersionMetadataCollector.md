# TargetEdFiVersionMetadataCollector

**Purpose**: Collects version metadata from the target Ed-Fi API and makes it available to other components.
**Architectural Role**: Service / Decorator
**Design Patterns**: Decorator Pattern
**Key Responsibilities**:
*   Delegates the actual retrieval of version metadata to an underlying provider.
*   Captures and stores the retrieved target version metadata for use by the publishing operation.
*   Provides a unified interface for accessing target Ed-Fi API version metadata.

## TECHNICAL DETAILS

### Dependencies

This class relies on the following external components:

*   `ITargetEdFiApiVersionMetadataProvider`: An interface responsible for fetching the version metadata from the target Ed-Fi API. This class acts as a decorator for this interface.
*   `IPublishingOperationMetadataCollector`: An interface responsible for collecting and storing metadata related to the publishing operation. This class uses it to store the target version metadata.

### Thread Safety

The class itself is not inherently thread-safe if multiple threads call `GetVersionMetadata` concurrently and the `IPublishingOperationMetadataCollector` is not thread-safe. However, the `GetVersionMetadata` method is `async` and performs a single asynchronous operation, making it safe for concurrent calls if the underlying dependencies are thread-safe.

## API REFERENCE

### Method Summary

| Method Name      | Description                                                               |
| ---------------- | ------------------------------------------------------------------------- |
| `GetVersionMetadata` | Retrieves the version metadata from the target Ed-Fi API and stores it. |

## METHOD DOCUMENTATION

### `Task<JObject> GetVersionMetadata()`
<!-- METHOD: GetVersionMetadata -->

**Purpose**: Retrieves the version metadata from the target Ed-Fi API, stores it for the publishing operation, and returns it.

**Parameters**:
None

**Returns**: `Task<JObject>` - A task that represents the asynchronous operation. The result of the task is a `JObject` containing the version metadata of the target Ed-Fi API.

**Throws**:
- Potentially any exception thrown by the underlying `ITargetEdFiApiVersionMetadataProvider.GetVersionMetadata()` or `IPublishingOperationMetadataCollector.SetTargetVersionMetadata()`.

**Example**:
```csharp
// Assuming 'collector' is an instance of TargetEdFiVersionMetadataCollector
JObject versionInfo = await collector.GetVersionMetadata();

// Use versionInfo for further processing
```

**Notes**:
*   This method first calls the `GetVersionMetadata` method on the injected `ITargetEdFiApiVersionMetadataProvider` to obtain the version information.
*   It then calls `SetTargetVersionMetadata` on the injected `IPublishingOperationMetadataCollector` to store this retrieved metadata.
*   Finally, it returns the retrieved version metadata.

<!-- END_METHOD: GetVersionMetadata -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to instantiate `TargetEdFiVersionMetadataCollector` and use its `GetVersionMetadata` method.

```csharp
// Assume you have implementations for the dependencies
ITargetEdFiApiVersionMetadataProvider mockApiVersionProvider = new MockTargetEdFiApiVersionMetadataProvider();
IPublishingOperationMetadataCollector mockMetadataCollector = new MockPublishingOperationMetadataCollector();

// Instantiate the collector
var versionMetadataCollector = new TargetEdFiVersionMetadataCollector(
    mockApiVersionProvider,
    mockMetadataCollector);

// Retrieve and process the version metadata
try
{
    JObject versionMetadata = await versionMetadataCollector.GetVersionMetadata();
    Console.WriteLine($"Target Ed-Fi API Version Metadata: {versionMetadata.ToString()}");
}
catch (Exception ex)
{
    Console.WriteLine($"An error occurred: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On

*   `ITargetEdFiApiVersionMetadataProvider`: Provides the core functionality to fetch version metadata from the target API. This class decorates this provider.
*   `IPublishingOperationMetadataCollector`: Used to store the collected target version metadata, making it accessible to other parts of the publishing process.

### Used By

*   This class is typically used within the core publishing logic, likely as part of a larger orchestration or service that requires knowledge of the target API's version. For example, it might be invoked by a service responsible for initializing the publishing operation.

### See Also

*   [`ITargetEdFiApiVersionMetadataProvider`](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ITargetEdFiApiVersionMetadataProvider.md): Interface for retrieving target API version metadata.
*   [`IPublishingOperationMetadataCollector`](docs\src\EdFi.Tools.ApiPublisher.Core\Metadata\IPublishingOperationMetadataCollector.md): Interface for collecting and managing publishing operation metadata.