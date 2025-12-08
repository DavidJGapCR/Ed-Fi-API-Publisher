# ResourceDependencyProvider

**Purpose**: Provides a mechanism to retrieve resource dependencies based on GraphML metadata, allowing for filtering of descriptor resources.
**Architectural Role**: Service
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
*   Retrieves dependency metadata from an external source.
*   Parses GraphML to construct a resource dependency map.
*   Supports filtering of descriptor resources from the dependency map.

## TECHNICAL DETAILS

### Dependencies

*   `IGraphMLDependencyMetadataProvider`: This interface is injected to abstract the retrieval of GraphML dependency metadata. The `ResourceDependencyProvider` relies on this dependency to obtain the raw dependency information in GraphML format.

### Error Handling

*   The class throws a generic `Exception` if the expected "graph" element is not found within the GraphML response. This indicates a fundamental issue with the provided metadata.

## API REFERENCE

### `GetDependenciesByResourcePathAsync`

`public async Task<IDictionary<string, string[]>> GetDependenciesByResourcePathAsync(bool includeDescriptors)`

**Purpose**: Asynchronously retrieves a dictionary mapping resource paths to their dependent resource paths, with an option to include or exclude descriptor resources.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| includeDescriptors | `bool` | A flag indicating whether to include descriptor resources in the dependency map. If `false`, descriptor resources and their dependencies will be excluded. |

**Returns**: `Task<IDictionary<string, string[]>>` - A dictionary where keys are resource paths and values are arrays of their dependent resource paths.

**Throws**:
*   `Exception`: If the "graph" element cannot be found in the GraphML dependency metadata.

**Example**:
```csharp
// Assuming 'dependencyProvider' is an instance of ResourceDependencyProvider
var dependencies = await dependencyProvider.GetDependenciesByResourcePathAsync(includeDescriptors: false);

// 'dependencies' will now contain a map of resources to their non-descriptor dependencies.
```

**Notes**:
*   The method first fetches dependency metadata using `_graphMLDependencyMetadataProvider.GetDependencyMetadataAsync()`.
*   It then parses the GraphML, specifically looking for "edge" elements to identify dependencies.
*   If `includeDescriptors` is `false`, it filters out edges and nodes that are identified as descriptors based on a naming convention (ending with "Descriptors").
*   Independent nodes (those with no outgoing dependencies) are also identified and added to the dictionary with an empty array of dependencies.

## USAGE EXAMPLES

### Basic Dependency Retrieval

This example demonstrates how to instantiate `ResourceDependencyProvider` and retrieve all resource dependencies, excluding descriptors.

```csharp
// Assume IGraphMLDependencyMetadataProvider is implemented and configured
var graphMlProvider = new MockGraphMLDependencyMetadataProvider(); // Replace with actual implementation
var dependencyProvider = new ResourceDependencyProvider(graphMlProvider);

// Get dependencies, excluding descriptors
var resourceDependencies = await dependencyProvider.GetDependenciesByResourcePathAsync(includeDescriptors: false);

// resourceDependencies is now an IDictionary<string, string[]>
// Example: {"students": ["educationOrganizations"], "educationOrganizations": []}
```

### Including Descriptor Dependencies

This example shows how to retrieve dependencies including those related to descriptor resources.

```csharp
// Assume IGraphMLDependencyMetadataProvider is implemented and configured
var graphMlProvider = new MockGraphMLDependencyMetadataProvider(); // Replace with actual implementation
var dependencyProvider = new ResourceDependencyProvider(graphMlProvider);

// Get dependencies, including descriptors
var resourceDependenciesWithDescriptors = await dependencyProvider.GetDependenciesByResourcePathAsync(includeDescriptors: true);

// resourceDependenciesWithDescriptors will include entries for descriptor resources if they exist in the metadata.
```

## RELATIONSHIPS

**Depends On**:
*   `IGraphMLDependencyMetadataProvider`: Used to obtain the raw GraphML dependency metadata.
*   `Serilog.ILogger`: Used for logging within the class.

**Used By**:
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`

**See Also**:
*   `[IResourceDependencyProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Dependencies\IResourceDependencyProvider.md)`: The interface implemented by this class.