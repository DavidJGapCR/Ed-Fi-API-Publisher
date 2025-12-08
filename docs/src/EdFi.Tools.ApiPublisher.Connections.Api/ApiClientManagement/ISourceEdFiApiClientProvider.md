# ISourceEdFiApiClientProvider Interface

## CLASS OVERVIEW

**Purpose**: Represents a provider for Ed-Fi API clients specifically for source systems.
**Architectural Role**: Service/Provider
**Design Patterns**: None explicitly recognizable in this minimal interface. It serves as a marker interface.
**Key Responsibilities**:
*   Defines a contract for obtaining Ed-Fi API clients for source systems.
*   Inherits all responsibilities from `IEdFiApiClientProvider`.

## TECHNICAL DETAILS

### Dependencies

This interface inherits from `IEdFiApiClientProvider`, meaning any implementation of `ISourceEdFiApiClientProvider` must also fulfill the contract of `IEdFiApiClientProvider`. The specific dependencies of `IEdFiApiClientProvider` are detailed in its own documentation.

## API REFERENCE

This interface does not introduce any new methods or properties beyond those inherited from `IEdFiApiClientProvider`.

## METHOD DOCUMENTATION

This interface inherits all methods from `IEdFiApiClientProvider`. Please refer to the documentation for `IEdFiApiClientProvider` for details on its methods.

## USAGE EXAMPLES

As `ISourceEdFiApiClientProvider` is an interface, it is not directly instantiated. Its usage is demonstrated through concrete implementations that would be injected via dependency injection.

```csharp
// Assuming a concrete implementation like DefaultSourceEdFiApiClientProvider exists
// and is registered in the DI container.

// Example of injecting and using the provider
public class MyService
{
    private readonly ISourceEdFiApiClientProvider _apiClientProvider;

    public MyService(ISourceEdFiApiClientProvider apiClientProvider)
    {
        _apiClientProvider = apiClientProvider;
    }

    public async Task GetDataFromSourceAsync()
    {
        // Obtain an API client for the source system
        var apiClient = await _apiClientProvider.GetApiClientAsync();

        // Use the apiClient to make requests to the source Ed-Fi API
        // var response = await apiClient.GetAsync("someResource");
        // ... process response ...
    }
}
```

## RELATIONSHIPS

**Depends On**:
*   `[IEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\IEdFiApiClientProvider.md)`: This interface inherits its contract from `IEdFiApiClientProvider`.
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Implied dependency through `IEdFiApiClientProvider` for version management.
*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Implied dependency through `IEdFiApiClientProvider` for connection details.

**Used By**:
*   Classes that require an API client specifically for interacting with a source Ed-Fi API. These would typically be services or components responsible for data ingestion or synchronization from a source.

**See Also**:
*   `[IEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\IEdFiApiClientProvider.md)`: The base interface providing core API client functionality.
*   `[ISourceEdFiApiClientProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\ApiClientManagement\ISourceEdFiApiClientProvider.md)`: The interface for obtaining API clients for source systems.