# SqliteSourceCapabilities

**Purpose**: Defines the capabilities of a SQLite data source for the Ed-Fi API Publisher.
**Architectural Role**: Capability Provider / Service
**Design Patterns**: None explicitly recognizable.
**Key Responsibilities**:
*   Indicates whether the SQLite source supports key changes.
*   Indicates whether the SQLite source supports deletes.
*   Defines whether the SQLite source supports retrieving items by ID.

## TECHNICAL DETAILS

### Dependencies

*   `ISourceCapabilities`: This interface is implemented by `SqliteSourceCapabilities`, defining the contract for source capabilities.

### Thread Safety

The class is designed to be thread-safe as its methods return pre-determined, immutable results.

## API REFERENCE

### Method Summary

| Method Name              | Description                                                               |
| ------------------------ | ------------------------------------------------------------------------- |
| SupportsKeyChangesAsync  | Determines if the source supports key changes for a given resource.       |
| SupportsDeletesAsync     | Determines if the source supports delete operations for a given resource. |

### Property Summary

| Property Name    | Description                                                                |
| ---------------- | -------------------------------------------------------------------------- |
| SupportsGetItemById | Indicates whether the source supports retrieving individual items by their ID. |

## METHOD DOCUMENTATION

### `SupportsKeyChangesAsync(string probeResourceKey)`
<!-- METHOD: SupportsKeyChangesAsync -->

**Purpose**: Determines if the SQLite source supports key changes for a given resource.

**Parameters**:
| Name              | Type   | Description                                     |
|-------------------|--------|-------------------------------------------------|
| probeResourceKey  | string | The key of the resource to probe for capability. |

**Returns**: `Task<bool>` - Always returns `true`, indicating that SQLite sources are assumed to support key changes.

**Notes**:
- This method is part of the `ISourceCapabilities` interface.
- The implementation currently assumes that all SQLite sources support key changes, regardless of the `probeResourceKey`.

<!-- END_METHOD: SupportsKeyChangesAsync -->

### `SupportsDeletesAsync(string probeResourceKey)`
<!-- METHOD: SupportsDeletesAsync -->

**Purpose**: Determines if the SQLite source supports delete operations for a given resource.

**Parameters**:
| Name              | Type   | Description                                     |
|-------------------|--------|-------------------------------------------------|
| probeResourceKey  | string | The key of the resource to probe for capability. |

**Returns**: `Task<bool>` - Always returns `true`, indicating that SQLite sources are assumed to support deletes.

**Notes**:
- This method is part of the `ISourceCapabilities` interface.
- The implementation currently assumes that all SQLite sources support delete operations, regardless of the `probeResourceKey`.

<!-- END_METHOD: SupportsDeletesAsync -->

## USAGE EXAMPLES

The `SqliteSourceCapabilities` class is typically instantiated and used by the Ed-Fi API Publisher to determine how to interact with a SQLite data source.

```csharp
// Assuming you have an instance of SqliteSourceCapabilities
var sqliteCapabilities = new SqliteSourceCapabilities();

// Check if key changes are supported
bool supportsKeyChanges = await sqliteCapabilities.SupportsKeyChangesAsync("students");
Console.WriteLine($"Key changes supported: {supportsKeyChanges}"); // Output: Key changes supported: True

// Check if deletes are supported
bool supportsDeletes = await sqliteCapabilities.SupportsDeletesAsync("students");
Console.WriteLine($"Deletes supported: {supportsDeletes}"); // Output: Deletes supported: True

// Check if getting items by ID is supported
bool supportsGetById = sqliteCapabilities.SupportsGetItemById;
Console.WriteLine($"Get item by ID supported: {supportsGetById}"); // Output: Get item by ID supported: False
```

## RELATIONSHIPS

### Depends On

*   `ISourceCapabilities`: Implemented by this class to define the contract for source capabilities.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this class to determine how to process resources from a SQLite source.
*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: May be involved in configuring connections that utilize SQLite sources and their capabilities.

### See Also

*   `[ISourceCapabilities](docs\src\EdFi.Tools.ApiPublisher.Core\Capabilities\ISourceCapabilities.md)`: The interface defining the contract for source capabilities.