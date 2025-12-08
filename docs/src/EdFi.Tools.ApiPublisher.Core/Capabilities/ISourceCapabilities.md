# ISourceCapabilities Interface

## CLASS OVERVIEW

**Purpose**: Defines a contract for determining the capabilities of a data source, specifically regarding its ability to provide key changes, deleted items, and retrieve individual items by their identifier.
**Architectural Role**: Capability Provider / Service Interface
**Design Patterns**: None explicitly, but facilitates a Strategy-like approach where different data sources can implement varying capabilities.
**Key Responsibilities**:
*   Abstracting the detection of specific data source features.
*   Providing a standardized way to query for support of key changes and deletes.
*   Indicating support for direct item retrieval by ID.

## TECHNICAL DETAILS

### Dependencies

This interface itself does not have direct external dependencies beyond the standard `System.Threading.Tasks` namespace. Implementations of this interface will likely depend on specific data source connectors or clients.

### Thread Safety

The interface itself is inherently thread-safe as it defines a contract. The thread safety of implementations will depend on how those specific implementations are designed and used. The `SupportsGetItemById` property is a read-only property, implying it should be thread-safe if its underlying state is managed correctly. The asynchronous methods (`SupportsKeyChangesAsync`, `SupportsDeletesAsync`) should be designed to be thread-safe by their implementers.

## API REFERENCE

### Method Summary

| Method Name           | Description                                                                                                                                                                                          |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SupportsKeyChangesAsync | Indicates whether the data source supports retrieving key changes, using the supplied resource key (if necessary) to probe for determining the capability.                                             |
| SupportsDeletesAsync  | Indicates whether the data source supports retrieving the keys of deleted items, using the supplied resource key (if necessary) to probe for determining the capability.                               |

### Property Summary

| Property Name        | Description                                                      |
| -------------------- | ---------------------------------------------------------------- |
| SupportsGetItemById  | Indicates whether the source connection support retrieving items by id. |

## METHOD DOCUMENTATION

### `Task<bool> SupportsKeyChangesAsync(string probeResourceKey)`
<!-- METHOD: SupportsKeyChangesAsync -->

**Purpose**: Determines if the data source is capable of providing information about key changes for resources. This method may use the provided `probeResourceKey` to perform a targeted check or probe against the data source.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| probeResourceKey | `string` | An optional resource key that can be used by the implementation to probe for the capability. This might be a specific resource type or a sample identifier. |

**Returns**: `Task<bool>` - `true` if the data source supports key changes; otherwise, `false`.

**Example**:
```csharp
// Assuming 'sourceCapabilities' is an instance of a class implementing ISourceCapabilities
bool canSupportKeyChanges = await sourceCapabilities.SupportsKeyChangesAsync("Student");
```

**Notes**:
- Implementations should be efficient in their probing to avoid significant overhead.
- The `probeResourceKey` might be null or empty if the capability can be determined globally for the data source.

<!-- END_METHOD: SupportsKeyChangesAsync -->

### `Task<bool> SupportsDeletesAsync(string probeResourceKey)`
<!-- METHOD: SupportsDeletesAsync -->

**Purpose**: Determines if the data source is capable of providing information about deleted items. This method may use the provided `probeResourceKey` to perform a targeted check or probe against the data source.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| probeResourceKey | `string` | An optional resource key that can be used by the implementation to probe for the capability. This might be a specific resource type or a sample identifier. |

**Returns**: `Task<bool>` - `true` if the data source supports tracking and retrieving deleted items; otherwise, `false`.

**Example**:
```csharp
// Assuming 'sourceCapabilities' is an instance of a class implementing ISourceCapabilities
bool canSupportDeletes = await sourceCapabilities.SupportsDeletesAsync("StudentSectionAssociation");
```

**Notes**:
- Implementations should be efficient in their probing to avoid significant overhead.
- The `probeResourceKey` might be null or empty if the capability can be determined globally for the data source.

<!-- END_METHOD: SupportsDeletesAsync -->

## PROPERTY DOCUMENTATION

### `bool SupportsGetItemById`
<!-- PROPERTY: SupportsGetItemById -->

**Purpose**: Indicates whether the data source connection directly supports retrieving individual resources by their unique identifier.

**Returns**: `bool` - `true` if retrieving items by ID is supported; otherwise, `false`.

**Example**:
```csharp
// Assuming 'sourceCapabilities' is an instance of a class implementing ISourceCapabilities
if (sourceCapabilities.SupportsGetItemById)
{
    // Proceed with fetching items by ID
}
```

**Notes**:
- This is a synchronous property, implying the capability is a static characteristic of the data source connection and does not require an asynchronous operation to determine.

<!-- END_PROPERTY: SupportsGetItemById -->

## USAGE EXAMPLES

### Basic Capability Check

This example demonstrates how to check for all supported capabilities of a data source.

```csharp
// Assume 'sourceCapabilities' is an instance of a class implementing ISourceCapabilities
// and 'resourceType' is the name of a resource (e.g., "Student")

bool supportsKeyChanges = await sourceCapabilities.SupportsKeyChangesAsync(resourceType);
bool supportsDeletes = await sourceCapabilities.SupportsDeletesAsync(resourceType);
bool supportsGetById = sourceCapabilities.SupportsGetItemById;

Console.WriteLine($"Resource '{resourceType}' supports key changes: {supportsKeyChanges}");
Console.WriteLine($"Resource '{resourceType}' supports deletes: {supportsDeletes}");
Console.WriteLine($"Source supports getting items by ID: {supportsGetById}");
```

### Conditional Processing Based on Capabilities

This illustrates how to conditionally execute logic based on the data source's capabilities.

```csharp
// Assume 'sourceCapabilities' is an instance of a class implementing ISourceCapabilities
// and 'resourceType' is the name of a resource (e.g., "Student")

if (await sourceCapabilities.SupportsKeyChangesAsync(resourceType))
{
    // Logic to process key changes for the resource
    Console.WriteLine($"Processing key changes for {resourceType}...");
}

if (sourceCapabilities.SupportsGetItemById)
{
    // Logic to fetch and process individual items by ID
    Console.WriteLine($"Fetching items by ID for {resourceType}...");
}
```

## RELATIONSHIPS

### Depends On

*   `[System.Threading.Tasks.Task](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/taskt-and-asynctawait)`: Used for asynchronous operations.

### Used By

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Likely uses capability information to determine version compatibility or features.
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: The `StreamingResourceProcessor` likely uses `ISourceCapabilities` to adapt its processing logic based on the source's features.

### See Also

*   `[EdFi.Tools.ApiPublisher.Core.Capabilities](docs\src\EdFi.Tools.ApiPublisher.Core\Capabilities\Index.md)`: Other interfaces or classes related to source capabilities.