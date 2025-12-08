# SourceEdFiVersionMetadataCollector

**Purpose**: This class acts as a decorator, intercepting the retrieval of Ed-Fi API version metadata to also store it for later use by other components.
**Architectural Role**: Service/Decorator
**Design Patterns**: Decorator Pattern, Dependency Injection
**Key Responsibilities**:
*   Retrieves version metadata from an underlying provider.
*   Stores the retrieved version metadata using a separate metadata collector.
*   Returns the version metadata to the caller.

## TECHNICAL DETAILS

### Dependencies

*   `ISourceEdFiApiVersionMetadataProvider`: This interface is delegated to for the actual retrieval of the version metadata.
*   `IPublishingOperationMetadataCollector`: This interface is used to store the retrieved version metadata, making it available to other parts of the publishing operation.

### Thread Safety

The class itself does not manage any shared mutable state that would inherently make it thread-unsafe. However, the thread safety of the underlying `ISourceEdFiApiVersionMetadataProvider` and `IPublishingOperationMetadataCollector` implementations should be considered.

## API REFERENCE

### Method Summary

| Method Name       | Description                                                                |
|-------------------|----------------------------------------------------------------------------|
| `GetVersionMetadata` | Retrieves the Ed-Fi API version metadata and stores it for later use. |

## METHOD DOCUMENTATION

### `Task<JObject> GetVersionMetadata()`
<!-- METHOD: GetVersionMetadata -->

**Purpose**: Retrieves the Ed-Fi API version metadata from the configured source and ensures it is captured by the publishing operation's metadata collector.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| None |  | This method takes no parameters. |

**Returns**: `Task<JObject>` - A task that, when completed, contains the Ed-Fi API version metadata as a `JObject`.

**Throws**:
- `Exception`: Any exception thrown by the underlying `ISourceEdFiApiVersionMetadataProvider` during the metadata retrieval process will be propagated.

**Example**:
```csharp
// Assuming 'sourceEdFiApiVersionMetadataProvider' and 'metadataCollector' are properly initialized
var versionMetadataCollector = new SourceEdFiVersionMetadataCollector(sourceEdFiApiVersionMetadataProvider, metadataCollector);

JObject versionMetadata = await versionMetadataCollector.GetVersionMetadata();

// 'versionMetadata' now holds the API version information, and it has also been stored in 'metadataCollector'.
```

**Notes**:
- This method first calls `GetVersionMetadata` on its injected `ISourceEdFiApiVersionMetadataProvider` to obtain the raw metadata.
- Subsequently, it calls `SetSourceVersionMetadata` on its injected `IPublishingOperationMetadataCollector` to persist this metadata.
- The retrieved metadata is then returned to the caller.

<!-- END_METHOD: GetVersionMetadata -->

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to create an instance of `SourceEdFiVersionMetadataCollector` and retrieve version metadata.

```csharp
// Assume these dependencies are already resolved or created
var actualMetadataProvider = new SomeEdFiApiVersionMetadataProvider(); // Replace with actual implementation
var publishingMetadataCollector = new SomePublishingOperationMetadataCollector(); // Replace with actual implementation

// Instantiate the decorator
var versionMetadataCollector = new SourceEdFiVersionMetadataCollector(
    actualMetadataProvider,
    publishingMetadataCollector);

// Retrieve and process the version metadata
try
{
    JObject apiVersionInfo = await versionMetadataCollector.GetVersionMetadata();
    Console.WriteLine($"Successfully retrieved API version metadata: {apiVersionInfo.ToString()}");
}
catch (Exception ex)
{
    Console.WriteLine($"An error occurred while retrieving API version metadata: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On
*   `ISourceEdFiApiVersionMetadataProvider`: Provides the core functionality for fetching Ed-Fi API version metadata.
*   `IPublishingOperationMetadataCollector`: Used to store the fetched version metadata for the current publishing operation.

### Used By
*   This class is typically used in scenarios where the Ed-Fi API version metadata needs to be both retrieved and centrally stored for the publishing process. Its specific usage would be within the orchestration or service layer of the API publisher.

### See Also
*   `ISourceEdFiApiVersionMetadataProvider`: The interface defining the contract for retrieving version metadata.
*   `IPublishingOperationMetadataCollector`: The interface defining the contract for collecting and storing publishing operation metadata.