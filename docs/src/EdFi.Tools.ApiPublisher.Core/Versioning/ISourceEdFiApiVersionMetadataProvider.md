# ISourceEdFiApiVersionMetadataProvider Interface

## CLASS OVERVIEW

**Purpose**: Represents a provider for retrieving metadata related to the Ed-Fi API version from a source system.
**Architectural Role**: Service/Provider
**Design Patterns**: None explicitly recognizable. Inherits from `IEdFiApiVersionMetadataProvider`.
**Key Responsibilities**:
*   Provide access to Ed-Fi API version metadata specific to a source system.

## TECHNICAL DETAILS

### Dependencies

This interface depends on `IEdFiApiVersionMetadataProvider`.

## API REFERENCE

### Method Summary Table

| Method Name | Description |
|---|---|
| (Inherited from `IEdFiApiVersionMetadataProvider`) | Provides methods for retrieving Ed-Fi API version metadata. |

## METHOD DOCUMENTATION

This interface inherits all its methods from `IEdFiApiVersionMetadataProvider`. Please refer to the documentation for `[IEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\IEdFiApiVersionMetadataProvider.md)` for detailed method information.

## USAGE EXAMPLES

This interface is intended to be implemented by concrete classes that provide the actual logic for fetching Ed-Fi API version metadata from a specific source.

```csharp
// Example of a concrete implementation (not provided here)
public class SourceEdFiApiVersionMetadataProvider : ISourceEdFiApiVersionMetadataProvider
{
    // Implementation of methods from IEdFiApiVersionMetadataProvider
}

// Usage within another service
public class ApiPublisherService
{
    private readonly ISourceEdFiApiVersionMetadataProvider _versionMetadataProvider;

    public ApiPublisherService(ISourceEdFiApiVersionMetadataProvider versionMetadataProvider)
    {
        _versionMetadataProvider = versionMetadataProvider;
    }

    public void PublishApiData()
    {
        // Use the provider to get version metadata
        var versionInfo = _versionMetadataProvider.GetApiVersion();
        // ... further publishing logic using versionInfo
    }
}
```

## RELATIONSHIPS

**Depends On**:
*   `[IEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\IEdFiApiVersionMetadataProvider.md)`: This interface inherits from `IEdFiApiVersionMetadataProvider`, meaning it gains all the contracts defined by that interface.

**Used By**:
*   Classes that require a provider specifically for source Ed-Fi API version metadata.

**See Also**:
*   `[IEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\IEdFiApiVersionMetadataProvider.md)`: The base interface providing core API version metadata retrieval capabilities.