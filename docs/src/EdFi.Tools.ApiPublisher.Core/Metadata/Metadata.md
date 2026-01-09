## File: CurrentChangeVersionCollector.cs

### 1. OVERVIEW
- **Purpose**: Collects the current change version from a source and records it in publishing operation metadata.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Retrieves the current change version from an underlying provider.
    - Stores the retrieved change version using a metadata collector.
- **Design Patterns**: Decorator (wraps `ISourceCurrentChangeVersionProvider`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IPublishingOperationMetadataCollector`, `ISourceCurrentChangeVersionProvider`
- **Error Handling**: No explicit error handling patterns are evident in this snippet.
- **Performance**: Performance is dependent on the underlying `ISourceCurrentChangeVersionProvider`.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `GetCurrentChangeVersionAsync` | Retrieves and records the current change version. |

### 4. MAIN METHODS
- **`GetCurrentChangeVersionAsync()`**
    - **Purpose**: Retrieves the current change version from the source and registers it with the metadata collector.
    - **Key Parameters**: None
    - **Returns**: `Task<long?>` - The current change version number, or null if not available.

### 5. RELATIONSHIPS
- **Depends On**: [`IPublishingOperationMetadataCollector`](IPublishingOperationMetadataCollector.md), [`ISourceCurrentChangeVersionProvider`](../Versioning/ISourceCurrentChangeVersionProvider.md)
- **Used By**: Unknown

## File: IPublishingOperationMetadataCollector.cs

### 1. OVERVIEW
- **Purpose**: Collects and aggregates metadata related to a publishing operation.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Stores versioning information for source and target APIs.
    - Manages change tracking parameters like change version and change window.
    - Tracks resource item counts for processing.
- **Design Patterns**: Builder (implied, for constructing `PublishingOperationMetadata`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ChangeWindow`, `Newtonsoft.Json.Linq.JObject`
- **Error Handling**: Not explicitly defined in the interface.
- **Performance**: No specific performance considerations are highlighted.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `SetCurrentChangeVersion` | Sets the current change version for the operation. |
| `SetSourceVersionMetadata` | Sets metadata related to the source API version. |
| `SetTargetVersionMetadata` | Sets metadata related to the target API version. |
| `SetChangeWindow` | Sets the change window for the operation. |
| `SetResourceItemCount` | Sets the count of items for a specific resource. |
| `GetMetadata` | Retrieves the aggregated publishing operation metadata. |

### 4. MAIN METHODS
- **`GetMetadata()`**
    - **Purpose**: Retrieves the collected publishing operation metadata.
    - **Returns**: `PublishingOperationMetadata` - An object containing all collected metadata.

### 5. RELATIONSHIPS
- **Depends On**: [`ChangeWindow`](../Processing/ChangeWindow.md)
- **Used By**: [`StreamingResourceProcessor`](../Processing/StreamingResourceProcessor.md)

## File: PublishingOperationMetadataCollector.cs

### 1. OVERVIEW
- **Purpose**: Collects and aggregates metadata related to a publishing operation.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Stores source and target API version metadata.
    - Tracks the current change version and change window.
    - Aggregates item counts for processed resources.
- **Design Patterns**: None explicitly apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Newtonsoft.Json.Linq`, `System.Collections.Concurrent`, `EdFi.Tools.ApiPublisher.Core.Processing.ChangeWindow`, `EdFi.Tools.ApiPublisher.Core.Metadata.IPublishingOperationMetadataCollector`.
- **Error Handling**: No explicit error handling patterns are evident in the provided code.
- **Performance**: Uses `ConcurrentDictionary` for thread-safe updates to resource item counts, which is suitable for concurrent operations.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `SetCurrentChangeVersion` | Sets the current change version for the operation. |
| `SetSourceVersionMetadata` | Sets the metadata for the source API version. |
| `SetTargetVersionMetadata` | Sets the metadata for the target API version. |
| `SetChangeWindow` | Sets the change window for the operation. |
| `SetResourceItemCount` | Sets the item count for a specific resource path. |
| `GetMetadata` | Retrieves the aggregated publishing operation metadata. |

### 4. MAIN METHODS
- **Signature**: `PublishingOperationMetadata GetMetadata()`
- **Purpose**: Returns a consolidated `PublishingOperationMetadata` object containing all collected information.
- **Key Parameters**: None
- **Returns**: `PublishingOperationMetadata` containing change version, version metadata, change window, and resource item counts.

- **Signature**: `void SetResourceItemCount(string resourcePath, long count)`
- **Purpose**: Records the number of items processed for a given resource path.
- **Key Parameters**:
    - `resourcePath`: The path of the resource.
    - `count`: The number of items processed.
- **Returns**: None

### 5. RELATIONSHIPS
- **Depends On**: [`ChangeWindow`](../Processing/ChangeWindow.md), [`IPublishingOperationMetadataCollector`](IPublishingOperationMetadataCollector.md)
- **Used By**: None explicitly shown in the provided context.

## File: PublishingOperationMetadata.cs

### 1. OVERVIEW
- **Purpose**: Stores metadata related to a publishing operation, including version information, change windows, and resource counts.
- **Architectural Role**: Model
- **Key Responsibilities**:
    - Track the current change version of the source system.
    - Store metadata related to source and target API versions.
    - Define the change window for data synchronization.
    - Maintain counts of resources processed per path.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Newtonsoft.Json.Linq.JObject`, `EdFi.Tools.ApiPublisher.Core.Processing.ChangeWindow`
- **Error Handling**: Not explicitly defined in the provided code.
- **Performance**: No specific performance considerations are evident from the code.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| (Constructor) | Initializes a new instance of the `PublishingOperationMetadata` record. |

### 4. MAIN METHODS
(No public methods beyond the implicit constructor for this record type.)

### 5. RELATIONSHIPS
- **Depends On**: `ChangeWindow`
- **Used By**: `StreamingResourceProcessor`

## File: TargetEdFiVersionMetadataCollector.cs

### 1. OVERVIEW
- **Purpose**: Collects version metadata from a target Ed-Fi API and stores it for use in publishing operations.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Retrieves version metadata from the target API.
    - Intercepts and stores the retrieved metadata.
- **Design Patterns**: Decorator (wraps `ITargetEdFiApiVersionMetadataProvider` to add functionality)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IPublishingOperationMetadataCollector`, `ITargetEdFiApiVersionMetadataProvider`
- **Error Handling**: Relies on the underlying `ITargetEdFiApiVersionMetadataProvider` for error handling.
- **Performance**: No specific performance considerations beyond the underlying provider.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `GetVersionMetadata` | Retrieves and stores the target Ed-Fi API version metadata. |

### 4. MAIN METHODS
- **Signature**: `Task<JObject> GetVersionMetadata()`
- **Purpose**: Retrieves the version metadata from the configured target Ed-Fi API and ensures it is captured by the metadata collector.
- **Key Parameters**: None
- **Returns**: A `JObject` containing the version metadata.

### 5. RELATIONSHIPS
- **Depends On**: [`IPublishingOperationMetadataCollector`](IPublishingOperationMetadataCollector.md), [`ITargetEdFiApiVersionMetadataProvider`](../Versioning/ITargetEdFiApiVersionMetadataProvider.md)
- **Used By**: None

## File: ResourceItemCountCollector.cs

### 1. OVERVIEW
- **Purpose**: Collects resource item counts and associated metadata during the publishing operation.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Delegates actual count retrieval to an underlying `ISourceTotalCountProvider`.
    - Records the retrieved resource item count with the `IPublishingOperationMetadataCollector`.
    - Records the change window used for the operation.
- **Design Patterns**: Decorator (wraps `ISourceTotalCountProvider` to add metadata collection).

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ISourceTotalCountProvider`, `IPublishingOperationMetadataCollector`, `Options`, `ChangeWindow`, `ErrorItemMessage`.
- **Error Handling**: Relies on the injected `errorHandlingBlock` for reporting errors from the underlying count provider.
- **Performance**: No specific performance considerations are highlighted in this class's implementation.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `TryGetTotalCountAsync` | Attempts to retrieve the total count for a given resource URL and records metadata. |

### 4. MAIN METHODS
- **`TryGetTotalCountAsync`**
    - **Signature**: `async Task<(bool, long)> TryGetTotalCountAsync(string resourceUrl, Options options, ChangeWindow changeWindow, ITargetBlock<ErrorItemMessage> errorHandlingBlock, CancellationToken cancellationToken)`
    - **Purpose**: Retrieves the total count for a resource, logs it, and records the change window.
    - **Key Parameters**:
        - `resourceUrl`: The URL of the resource to count.
        - `options`: Configuration options for the publishing operation.
        - `changeWindow`: The time window for changes.
        - `errorHandlingBlock`: A dataflow block for handling errors.
        - `cancellationToken`: Token for cancellation.
    - **Returns**: A tuple indicating success and the total count.

### 5. RELATIONSHIPS
- **Depends On**: [`ChangeWindow`](../Processing/ChangeWindow.md), [`ISourceTotalCountProvider`](../Counting/ISourceTotalCountProvider.md), [`IPublishingOperationMetadataCollector`](IPublishingOperationMetadataCollector.md), [`Options`](../Configuration/ApiPublisherSettings.md), [`ErrorItemMessage`](../Processing/Messages/ErrorItemMessage.md)
- **Used By**: Unknown

## File: SourceEdFiVersionMetadataCollector.cs

### 1. OVERVIEW
- **Purpose**: Collects Ed-Fi API version metadata from a source and makes it available for publishing operations.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Retrieves version metadata from an underlying provider.
    - Stores the retrieved metadata for use by other publishing components.
- **Design Patterns**: Decorator (wraps `ISourceEdFiApiVersionMetadataProvider` to add functionality)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IPublishingOperationMetadataCollector`, `ISourceEdFiApiVersionMetadataProvider`
- **Error Handling**: Relies on the underlying `ISourceEdFiApiVersionMetadataProvider` for error handling during metadata retrieval.
- **Performance**: No specific performance considerations are highlighted beyond the performance of the wrapped provider.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `GetVersionMetadata` | Retrieves and stores the Ed-Fi API version metadata. |

### 4. MAIN METHODS
- **Signature**: `Task<JObject> GetVersionMetadata()`
- **Purpose**: Retrieves version metadata from the source and registers it with the metadata collector.
- **Key Parameters**: None
- **Returns**: `Task<JObject>` - The retrieved version metadata as a JObject.

### 5. RELATIONSHIPS
- **Depends On**: [`IPublishingOperationMetadataCollector`](IPublishingOperationMetadataCollector.md), [`ISourceEdFiApiVersionMetadataProvider`](../Versioning/ISourceEdFiApiVersionMetadataProvider.md)
- **Used By**: Unknown