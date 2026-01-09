## File: ISourceCapabilities.cs

### 1. OVERVIEW
- **Purpose**: Defines an interface for querying the capabilities of a data source regarding key changes, deletions, and item retrieval by ID.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Determine if the source supports tracking key changes.
    - Determine if the source supports identifying deleted items.
    - Indicate if the source allows retrieving individual items by their ID.
- **Design Patterns**: Interface

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None explicitly listed in the provided code.
- **Error Handling**: Not explicitly defined in the interface. Implementations would handle specific data source errors.
- **Performance**: Asynchronous methods (`SupportsKeyChangesAsync`, `SupportsDeletesAsync`) suggest potential I/O operations that should be considered for performance.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `SupportsKeyChangesAsync` | Indicates whether the data source supports retrieving key changes. |
| `SupportsDeletesAsync` | Indicates whether the data source supports retrieving the keys of deleted items. |

### 4. MAIN METHODS
- **`SupportsKeyChangesAsync(string probeResourceKey)`**
    - **Purpose**: Checks if the data source can track changes to resource keys.
    - **Key Parameters**: `probeResourceKey` - A resource key used for probing the data source's capability.
    - **Returns**: `Task<bool>` - True if key changes are supported, false otherwise.
- **`SupportsDeletesAsync(string probeResourceKey)`**
    - **Purpose**: Checks if the data source can identify deleted items.
    - **Key Parameters**: `probeResourceKey` - A resource key used for probing the data source's capability.
    - **Returns**: `Task<bool>` - True if deletions are supported, false otherwise.
- **`SupportsGetItemById`**
    - **Purpose**: Indicates if the source connection supports retrieving items by ID.
    - **Returns**: `bool` - True if item retrieval by ID is supported, false otherwise.

### 5. RELATIONSHIPS
- **Depends On**: None explicitly listed in the provided code.
- **Used By**: [`StreamingResourceProcessor`](../Processing/StreamingResourceProcessor.md)