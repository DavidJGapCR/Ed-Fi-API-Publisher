## File: FallbackSourceEdFiApiVersionMetadataProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides a fallback mechanism for retrieving Ed-Fi API version metadata, returning null when no specific provider is available.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Implement the `ISourceEdFiApiVersionMetadataProvider` interface.
    - Return a null `JObject` to indicate no metadata is available.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Newtonsoft.Json.Linq.JObject`, `System.Threading.Tasks.Task`
- **Error Handling**: No explicit error handling; relies on the caller to handle a null return value.
- **Performance**: Negligible performance impact as it always returns a pre-defined value.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `GetVersionMetadata` | Returns the version metadata as a `JObject`. |

### 4. MAIN METHODS
- **Signature**: `Task<JObject> GetVersionMetadata()`
- **Purpose**: Returns the version metadata as a `JObject`.
- **Key Parameters**: None
- **Returns**: A `Task` that resolves to a `JObject` representing the API version metadata, or `null` if no metadata is available.

### 5. RELATIONSHIPS
- **Depends On**: `[`ISourceEdFiApiVersionMetadataProvider`](ISourceEdFiApiVersionMetadataProvider.md)`
- **Used By**: `[`StreamingResourceProcessor`](../Processing/StreamingResourceProcessor.md)`

## File: FallbackTargetEdFiApiVersionMetadataProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides a fallback mechanism for retrieving Ed-Fi API version metadata when no specific provider is available.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Implements the `ITargetEdFiApiVersionMetadataProvider` interface.
    - Returns null for version metadata, indicating no specific information is available.
- **Design Patterns**: Fallback Pattern

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ITargetEdFiApiVersionMetadataProvider`
- **Error Handling**: N/A
- **Performance**: N/A

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `GetVersionMetadata` | Returns the version metadata as a JObject. |

### 4. MAIN METHODS
- **`GetVersionMetadata()`**
    - **Purpose**: Returns the version metadata as a JObject.
    - **Key Parameters**: None
    - **Returns**: `Task<JObject>` - A task that completes with a null JObject.

### 5. RELATIONSHIPS
- **Depends On**: [`ITargetEdFiApiVersionMetadataProvider`](ITargetEdFiApiVersionMetadataProvider.md)
- **Used By**: [`StreamingResourceProcessor`](../Processing/StreamingResourceProcessor.md)

## File: IEdFiVersionsChecker.cs

### 1. OVERVIEW
- **Purpose**: Defines an interface for checking the compatibility of Ed-Fi API and Standard versions.
- **Architectural Role**: Unknown
- **Key Responsibilities**:
    - Define a contract for version checking logic.
    - Facilitate asynchronous version verification.
- **Design Patterns**: Interface

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ChangeProcessorConfiguration`
- **Error Handling**: Not explicitly defined in the interface.
- **Performance**: Asynchronous operation is supported via `Task`.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `CheckApiVersionsAsync` | Checks Ed-Fi API and Standard versions for compatibility |

### 4. MAIN METHODS
- **Signature**: `Task CheckApiVersionsAsync(ChangeProcessorConfiguration configuration)`
- **Purpose**: Asynchronously checks Ed-Fi API and Standard versions for compatibility based on the provided configuration.
- **Key Parameters**:
    - `configuration`: The `ChangeProcessorConfiguration` containing settings for the check.
- **Returns**: A `Task` representing the asynchronous operation.

### 5. RELATIONSHIPS
- **Depends On**: [`ChangeProcessorConfiguration`](../Configuration/ChangeProcessorConfiguration.md)
- **Used By**: [`using`](../Processing/StreamingResourceProcessor.md)

## File: EdFiVersionsChecker.cs

### 1. OVERVIEW
- **Purpose**: Checks the compatibility of Ed-Fi API versions between a source and a target system.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Retrieves API version metadata from source and target endpoints.
    - Compares API versions and Ed-Fi standard versions.
    - Updates the `ChangeProcessorConfiguration` with resolved API versions.
- **Design Patterns**: Dependency Injection

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ISourceEdFiApiVersionMetadataProvider`, `ITargetEdFiApiVersionMetadataProvider`, `ChangeProcessorConfiguration`, `Version` helper class.
- **Error Handling**: Logs warnings if version metadata is unavailable or if API versions do not match.
- **Performance**: Asynchronous operations are used for fetching version metadata to avoid blocking.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `CheckApiVersionsAsync(ChangeProcessorConfiguration configuration)` | Asynchronously checks and compares Ed-Fi API versions between source and target. |

### 4. MAIN METHODS
- **Signature**: `async Task CheckApiVersionsAsync(ChangeProcessorConfiguration configuration)`
- **Purpose**: Orchestrates the retrieval and comparison of API version information from source and target systems.
- **Key Parameters**:
    - `configuration`: The `ChangeProcessorConfiguration` object to update with version information.
- **Returns**: `Task` representing the asynchronous operation.

### 5. RELATIONSHIPS
- **Depends On**: [`IEdFiVersionsChecker`](IEdFiVersionsChecker.md), [`ISourceEdFiApiVersionMetadataProvider`](ISourceEdFiApiVersionMetadataProvider.md), [`ChangeProcessorConfiguration`](../Configuration/ChangeProcessorConfiguration.md), [`ITargetEdFiApiVersionMetadataProvider`](ITargetEdFiApiVersionMetadataProvider.md), [`Version`](../Helpers/Version.md)
- **Used By**: [`StreamingResourceProcessor`](../Processing/StreamingResourceProcessor.md)

## File: ISourceEdFiApiVersionMetadataProvider.cs

### 1. OVERVIEW
- **Purpose**: Defines an interface for retrieving Ed-Fi API version metadata from a source.
- **Architectural Role**: Service/Provider
- **Key Responsibilities**:
    - Provide a contract for obtaining API version information.
    - Inherit functionality from a base version metadata provider.
- **Design Patterns**: Interface Segregation Principle (by inheriting from a base interface)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: [`IEdFiApiVersionMetadataProvider`](IEdFiApiVersionMetadataProvider.md)
- **Error Handling**: Not explicitly defined in this interface.
- **Performance**: Not applicable to interface definition.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|

### 4. MAIN METHODS
N/A - This is an empty interface inheriting from another.

### 5. RELATIONSHIPS
- **Depends On**: [`IEdFiApiVersionMetadataProvider`](IEdFiApiVersionMetadataProvider.md)
- **Used By**: Unknown

## File: ISourceCurrentChangeVersionProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides a mechanism to retrieve the current change version from a source system.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Define an interface for obtaining the latest change version.
    - Support asynchronous retrieval of the change version.
- **Design Patterns**: Interface

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None explicitly listed in the provided code.
- **Error Handling**: No specific error handling patterns are evident in the interface definition.
- **Performance**: Asynchronous operation suggests potential for non-blocking I/O, but specific performance characteristics depend on the implementation.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `GetCurrentChangeVersionAsync` | Asynchronously retrieves the current change version from the source. |

### 4. MAIN METHODS
- **`GetCurrentChangeVersionAsync`**
    - **Signature**: `Task<long?> GetCurrentChangeVersionAsync()`
    - **Purpose**: Asynchronously retrieves the current change version from the source.
    - **Key Parameters**: None
    - **Returns**: A `Task` representing the asynchronous operation, which resolves to a nullable `long` representing the current change version, or `null` if it cannot be determined.

### 5. RELATIONSHIPS
- **Depends On**: [`Version`](../Helpers/Version.md), [`using`](../Processing/StreamingResourceProcessor.md)
- **Used By**: None explicitly listed in the provided code.

## File: IEdFiApiVersionMetadataProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides metadata about the Ed-Fi API version.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Retrieve API version information.
    - Expose API version metadata.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: Newtonsoft.Json.Linq, System.Threading.Tasks
- **Error Handling**: Not explicitly defined in the interface.
- **Performance**: Not explicitly defined in the interface.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| GetVersionMetadata | Asynchronously retrieves the API version metadata. |

### 4. MAIN METHODS
- **Signature**: `Task<JObject> GetVersionMetadata()`
- **Purpose**: Asynchronously retrieves the API version metadata.
- **Key Parameters**: None
- **Returns**: A `Task` that, when completed, contains a `JObject` representing the API version metadata.

### 5. RELATIONSHIPS
- **Depends On**: None
- **Used By**: [`Version`](../Helpers/Version.md), [`using`](../Processing/StreamingResourceProcessor.md)

## File: ITargetEdFiApiVersionMetadataProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides metadata for the target Ed-Fi API version.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Retrieve version information for the target Ed-Fi API.
    - Expose methods for accessing API version details.
- **Design Patterns**: None apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IEdFiApiVersionMetadataProvider`
- **Error Handling**: Not specified.
- **Performance**: Not specified.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| (Inherited from `IEdFiApiVersionMetadataProvider`) |  |

### 4. MAIN METHODS
N/A: This interface inherits all its functionality from `IEdFiApiVersionMetadataProvider` and does not introduce new methods.

### 5. RELATIONSHIPS
- **Depends On**: [`IEdFiApiVersionMetadataProvider`](IEdFiApiVersionMetadataProvider.md)
- **Used By**: Unknown