## File: EdFiApiSourceCapabilities.cs

### 1. OVERVIEW
- **Purpose**: Determines the capabilities of a source Ed-Fi API, specifically checking for support of key changes and deletes.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Probes the Ed-Fi API to determine if it supports the key changes endpoint.
    - Probes the Ed-Fi API to determine if it supports the deletes endpoint.
    - Reports whether direct item retrieval by ID is supported.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ISourceEdFiApiClientProvider`, `ILogger`, `EdFiApiConstants`
- **Error Handling**: Logs warnings for unsuccessful API probes and returns `false` for unsupported features.
- **Performance**: Probes are performed asynchronously using `HttpClient.GetAsync`.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `SupportsKeyChangesAsync` | Probes the source API to determine if it supports key changes. |
| `SupportsDeletesAsync` | Probes the source API to determine if it supports deletes. |
| `SupportsGetItemById` | Indicates if the source API supports retrieving items by their ID. |

### 4. MAIN METHODS
- **Signature**: `Task<bool> SupportsKeyChangesAsync(string probeResourceKey)`
- **Purpose**: Checks if the source API supports the key changes endpoint for a given resource.
- **Key Parameters**: `probeResourceKey` - The resource name to probe for key changes support.
- **Returns**: `Task<bool>` - True if the API supports key changes, false otherwise.

- **Signature**: `Task<bool> SupportsDeletesAsync(string probeResourceKey)`
- **Purpose**: Checks if the source API supports the deletes endpoint for a given resource.
- **Key Parameters**: `probeResourceKey` - The resource name to probe for deletes support.
- **Returns**: `Task<bool>` - True if the API supports deletes, false otherwise.

### 5. RELATIONSHIPS
- **Depends On**: [`ISourceCapabilities`](../../../../EdFi.Tools.ApiPublisher.Core/Capabilities/ISourceCapabilities.md), [`ISourceEdFiApiClientProvider`](../../../ApiClientManagement/ISourceEdFiApiClientProvider.md), [`EdFiApiConstants`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/EdFiApiConstants.md)
- **Used By**: None