## File: ResourceDependencyProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides a mechanism to retrieve resource dependencies based on GraphML metadata.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Fetches dependency metadata from `IGraphMLDependencyMetadataProvider`.
    - Parses GraphML to construct a dictionary of resource dependencies.
    - Optionally filters out descriptor dependencies.
- **Design Patterns**: None explicitly apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IGraphMLDependencyMetadataProvider` for metadata retrieval.
- **Error Handling**: Throws an `Exception` if the graph element is not found in the metadata.
- **Performance**: Uses LINQ for efficient data manipulation and grouping.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `GetDependenciesByResourcePathAsync(bool includeDescriptors)` | Asynchronously retrieves a dictionary of resource dependencies. |

### 4. MAIN METHODS
- **Signature**: `Task<IDictionary<string, string[]>> GetDependenciesByResourcePathAsync(bool includeDescriptors)`
- **Purpose**: Asynchronously retrieves a dictionary mapping resource paths to their dependent resource paths.
- **Key Parameters**:
    - `includeDescriptors`: A boolean indicating whether to include dependencies related to descriptors.
- **Returns**: An `IDictionary<string, string[]>` where keys are resource paths and values are arrays of their dependent resource paths.

### 5. RELATIONSHIPS
- **Depends On**: [`IResourceDependencyProvider`](IResourceDependencyProvider.md), [`IGraphMLDependencyMetadataProvider`](IGraphMLDependencyMetadataProvider.md)
- **Used By**: [`Version`](../Helpers/Version.md), [`using`](../Processing/StreamingResourceProcessor.md)

## File: IResourceDependencyProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides a mechanism to retrieve resource dependencies for API publishing.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Define an interface for retrieving resource dependencies.
    - Support inclusion or exclusion of descriptor resources.
- **Design Patterns**: Interface

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `System.Collections.Generic`, `System.Threading.Tasks`
- **Error Handling**: Not explicitly defined in the interface.
- **Performance**: Performance considerations are left to the implementing classes.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `GetDependenciesByResourcePathAsync` | Retrieves a dictionary of resource dependencies. |

### 4. MAIN METHODS
- **Signature**: `Task<IDictionary<string, string[]>> GetDependenciesByResourcePathAsync(bool includeDescriptors)`
- **Purpose**: Asynchronously retrieves a dictionary mapping resource paths to their dependent resource paths.
- **Key Parameters**:
    - `includeDescriptors`: A boolean indicating whether to include descriptor resources in the dependency map.
- **Returns**: An asynchronous task that resolves to a dictionary where keys are resource paths and values are arrays of dependent resource paths.

### 5. RELATIONSHIPS
- **Depends On**: [`Version`](../Helpers/Version.md), [`using`](../Processing/StreamingResourceProcessor.md)
- **Used By**: Not specified in the provided context.

## File: FallbackGraphMLDependencyMetadataProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides a fallback mechanism for retrieving GraphML dependency metadata when source metadata is not available or supported.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Handles cases where source dependency metadata cannot be used.
    - Throws `NotImplementedException` when metadata retrieval is not supported.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Options`, `IGraphMLDependencyMetadataProvider`, `System.Xml.Linq.XElement`, `System.Xml.XmlNamespace`
- **Error Handling**: Throws `NotImplementedException` when dependency metadata cannot be provided.
- **Performance**: Not applicable as the class is designed to throw exceptions.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `GetDependencyMetadataAsync` | Attempts to retrieve GraphML dependency metadata. |

### 4. MAIN METHODS
- **Signature**: `Task<(XElement, XNamespace)> GetDependencyMetadataAsync()`
- **Purpose**: Retrieves GraphML dependency metadata, throwing an exception if not supported.
- **Key Parameters**: None
- **Returns**: A tuple containing an `XElement` and `XNamespace` representing the metadata, or throws `NotImplementedException`.

### 5. RELATIONSHIPS
- **Depends On**: [`Options`](../Configuration/ApiPublisherSettings.md), [`IGraphMLDependencyMetadataProvider`](IGraphMLDependencyMetadataProvider.md)
- **Used By**: [`Version`](../Helpers/Version.md), [`using`](../Processing/StreamingResourceProcessor.md)

## File: IGraphMLDependencyMetadataProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides a mechanism to retrieve dependency metadata in GraphML format.
- **Architectural Role**: Unknown
- **Key Responsibilities**:
    - Fetching dependency metadata.
    - Returning metadata as `XElement` and `XNamespace`.
- **Design Patterns**: N/A

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `System.Threading.Tasks`, `System.Xml.Linq`
- **Error Handling**: Not explicitly defined in the interface.
- **Performance**: Asynchronous operation for potential I/O bound retrieval.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `GetDependencyMetadataAsync` | Asynchronously retrieves dependency metadata. |

### 4. MAIN METHODS
- **Signature**: `Task<(XElement, XNamespace)> GetDependencyMetadataAsync()`
- **Purpose**: Asynchronously retrieves dependency metadata from a source.
- **Key Parameters**: None
- **Returns**: A tuple containing the dependency metadata as an `XElement` and its associated `XNamespace`.

### 5. RELATIONSHIPS
- **Depends On**: [`Version`](../Helpers/Version.md), [`using`](../Processing/StreamingResourceProcessor.md)
- **Used By**: Unknown