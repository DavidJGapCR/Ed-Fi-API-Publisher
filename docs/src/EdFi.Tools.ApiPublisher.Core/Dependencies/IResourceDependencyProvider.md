# IResourceDependencyProvider Interface

**Purpose**: Defines a contract for retrieving resource dependencies within the Ed-Fi API Publisher.
**Architectural Role**: Service Interface
**Design Patterns**: Dependency Inversion Principle (as an interface, it promotes inversion of control)
**Key Responsibilities**:
*   Abstracting the mechanism for obtaining resource dependency information.
*   Providing a way to query dependencies, optionally including descriptor resources.

## TECHNICAL DETAILS

### Dependencies

This interface does not have direct runtime dependencies. Implementations of this interface will likely depend on services that can access metadata or configuration related to Ed-Fi resources.

### Thread Safety

The interface itself does not specify thread safety requirements. Implementations must be designed to be thread-safe if they are intended to be used concurrently.

## API REFERENCE

### Method Summary

| Method Name                                     | Description                                                               |
| :---------------------------------------------- | :------------------------------------------------------------------------ |
| `GetDependenciesByResourcePathAsync`            | Retrieves a dictionary mapping resource paths to their dependency arrays. |

## METHOD DOCUMENTATION

### `Task<IDictionary<string, string[]>> GetDependenciesByResourcePathAsync(bool includeDescriptors)`
<!-- METHOD: GetDependenciesByResourcePathAsync -->

**Purpose**: Retrieves a dictionary where keys are Ed-Fi resource paths and values are arrays of resource paths that the key resource depends on.

**Parameters**:

| Name               | Type | Description                                                                                             |
| :----------------- | :--- | :------------------------------------------------------------------------------------------------------ |
| `includeDescriptors` | `bool` | A flag indicating whether to include Ed-Fi descriptor resources in the dependency graph. |

**Returns**: `Task<IDictionary<string, string[]>>` - An asynchronous operation that returns a dictionary representing the resource dependency graph.

**Throws**:
- `Exception`: Potentially any exception thrown by the underlying implementation during data retrieval or processing.

**Example**:

```csharp
// Assuming 'dependencyProvider' is an instance of a class implementing IResourceDependencyProvider
bool includeDescriptors = true;
IDictionary<string, string[]> dependencies = await dependencyProvider.GetDependenciesByResourcePathAsync(includeDescriptors);

foreach (var kvp in dependencies)
{
    Console.WriteLine($"Resource: {kvp.Key}");
    Console.WriteLine($"  Dependencies: {string.Join(", ", kvp.Value)}");
}
```

**Notes**:
- The exact format and content of the resource paths (keys) and their dependencies (values) will depend on the specific implementation of this interface.
- Setting `includeDescriptors` to `true` will enrich the dependency graph with relationships involving descriptor resources (e.g., `codeValue`, `descriptor`).

<!-- END_METHOD: GetDependenciesByResourcePathAsync -->

## USAGE EXAMPLES

### Basic Dependency Retrieval

This example demonstrates how to obtain the resource dependency graph, including descriptor resources.

```csharp
// Assume 'dependencyProvider' is an initialized implementation of IResourceDependencyProvider
bool fetchDescriptors = true;
IDictionary<string, string[]> resourceDependencies = await dependencyProvider.GetDependenciesByResourcePathAsync(fetchDescriptors);

// Process the retrieved dependencies
foreach (var resourceEntry in resourceDependencies)
{
    string resourcePath = resourceEntry.Key;
    string[] dependencies = resourceEntry.Value;

    Console.WriteLine($"'{resourcePath}' depends on: {string.Join(", ", dependencies)}");
}
```

## RELATIONSHIPS

### Depends On

*   `System.Collections.Generic.IDictionary<TKey, TValue>`: Used for returning the dependency mapping.
*   `System.Threading.Tasks.Task`: Used for asynchronous operation.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this interface to understand the order in which resources should be processed.

### See Also

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Related helper class, though not directly dependent on this interface.