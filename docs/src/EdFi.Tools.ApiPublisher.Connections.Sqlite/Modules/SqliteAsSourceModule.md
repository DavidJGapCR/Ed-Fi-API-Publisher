# SqliteAsSourceModule

**Purpose**: This module configures Autofac's dependency injection container to register components necessary for using a SQLite database as a data source for the API Publisher.
**Architectural Role**: Dependency Injection Module / Configuration
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
* Registers concrete implementations for core interfaces related to data source capabilities, versioning, counting, and message production/handling when SQLite is the source.
* Configures the `SqliteConnection` instance based on provided configuration.
* Manages the lifecycle and registration of SQLite-specific data source components.

## TECHNICAL DETAILS

### Dependencies

This module relies on several external configurations and services to function correctly. The `IConfigurationRoot` is injected to retrieve connection details. It then uses these details to configure the `SqliteConnection` and register various providers and handlers that interact with the SQLite data source.

### Configuration

The module reads connection details from the `IConfigurationRoot` object, specifically from the `Connections:Source` section. It expects to find a `SqliteConnectionDetails` object within this section, which should contain at least a `File` property specifying the path to the SQLite database.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `Load(ContainerBuilder builder)` | Overrides the base `Module.Load` method to register SQLite-specific components with the Autofac container. |

## METHOD DOCUMENTATION

### `Load(ContainerBuilder builder)`
<!-- METHOD: Load -->

**Purpose**: Configures the Autofac dependency injection container by registering components required for SQLite as a data source.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | `ContainerBuilder` | The Autofac container builder to which components will be registered. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- No specific exceptions are documented as being thrown by this method. However, underlying configuration or dependency resolution could lead to exceptions.

**Example**:
```csharp
// This method is called internally by Autofac during container building.
// Example of how it's used in a broader context:
var builder = new ContainerBuilder();
builder.RegisterModule(new SqliteAsSourceModule(configurationRoot));
var container = builder.Build();
```

**Notes**:
- This method is the core of the module's functionality, defining how SQLite-specific services are made available through dependency injection.
- It registers singletons for components that are intended to be shared across the application's lifetime.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

This module is typically registered with an Autofac `ContainerBuilder` as part of the application's startup process.

```csharp
// Assuming 'configurationRoot' is an IConfigurationRoot instance populated with settings
var builder = new ContainerBuilder();

// Register the SqliteAsSourceModule if SQLite is configured as the source
builder.RegisterModule(new SqliteAsSourceModule(configurationRoot));

// ... other module registrations ...

var container = builder.Build();

// Now, components registered by SqliteAsSourceModule can be resolved
var sqliteSourceCapabilities = container.Resolve<ISourceCapabilities>();
var sqliteStreamProducer = container.Resolve<IStreamResourcePageMessageProducer>();
```

## RELATIONSHIPS

### Depends On
- `[Autofac.Module](https://autofac.org/en/stable/api/Autofac.Module.html)`: Base class for Autofac modules.
- `[EdFi.Tools.ApiPublisher.Connections.Sqlite.Configuration.SqliteConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Configuration\SqliteConnectionDetails.md)`: Represents the configuration details for a SQLite connection.
- `[EdFi.Tools.ApiPublisher.Core.Capabilities.ISourceCapabilities](docs\src\EdFi.Tools.ApiPublisher.Core\Capabilities\ISourceCapabilities.md)`: Interface for determining data source capabilities.
- `[EdFi.Tools.ApiPublisher.Core.Configuration.ISourceConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ISourceConnectionDetails.md)`: Interface for source connection details.
- `[EdFi.Tools.ApiPublisher.Core.Counting.ISourceTotalCountProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Counting\ISourceTotalCountProvider.md)`: Interface for providing the total count of resources in the source.
- `[EdFi.Tools.ApiPublisher.Core.Processing.Handlers.IStreamResourcePageMessageHandler](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageHandler.md)`: Interface for handling messages related to streaming resource pages.
- `[EdFi.Tools.ApiPublisher.Core.Processing.Handlers.IStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Handlers\IStreamResourcePageMessageProducer.md)`: Interface for producing messages for streaming resource pages.
- `[EdFi.Tools.ApiPublisher.Core.Versioning.ISourceCurrentChangeVersionProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceCurrentChangeVersionProvider.md)`: Interface for providing the current change version from the source.
- `[EdFi.Tools.ApiPublisher.Core.Versioning.ISourceEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceEdFiApiVersionMetadataProvider.md)`: Interface for providing metadata about the Ed-Fi API version of the source.
- `[Microsoft.Data.Sqlite.SqliteConnection](https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqliteconnection)`: Represents a connection to a SQLite database.
- `[Microsoft.Extensions.Configuration.IConfigurationRoot](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationroot)`: Represents an application's configuration.
- `[EdFi.Tools.ApiPublisher.Connections.Sqlite.Metadata.Versioning.SqliteSourceEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Metadata\Versioning\SourceSqliteVersionMetadataProvider.md)`: Provides Ed-Fi API version metadata from a SQLite source.
- `[EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Source.Capabilities.SqliteSourceCapabilities](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Source\Capabilities\SqliteSourceCapabilities.md)`: Implements `ISourceCapabilities` for a SQLite source.
- `[EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Source.Counting.SqliteSourceTotalCountProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Source\Counting\SqliteSourceTotalCountProvider.md)`: Provides total resource counts from a SQLite source.
- `[EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Source.MessageHandlers.SqliteStreamResourcePageMessageHandler](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Source\MessageHandlers\SqliteStreamResourcePageMessageHandler.md)`: Handles messages for streaming resources from a SQLite source.
- `[EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Source.MessageProducers.SqliteStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Source\MessageProducers\SqliteStreamResourcePageMessageProducer.md)`: Produces messages for streaming resources from a SQLite source.
- `[EdFi.Tools.ApiPublisher.Connections.Sqlite.Processing.Source.Versioning.SqliteSourceCurrentChangeVersionProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Source\Versioning\SqliteSourceCurrentChangeVersionProvider.md)`: Provides the current change version from a SQLite source.

### Used By
- This module is used by the application's main dependency injection setup, typically during the bootstrapping phase.

### See Also
- `[SqliteConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Configuration\SqliteConnectionDetails.md)`
- `[SqliteSourceCapabilities](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Source\Capabilities\SqliteSourceCapabilities.md)`
- `[SqliteSourceCurrentChangeVersionProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Source\Versioning\SqliteSourceCurrentChangeVersionProvider.md)`
- `[SqliteSourceEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Metadata\Versioning\SourceSqliteVersionMetadataProvider.md)`
- `[SqliteSourceTotalCountProvider](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Source\Counting\SqliteSourceTotalCountProvider.md)`
- `[SqliteStreamResourcePageMessageProducer](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Source\MessageProducers\SqliteStreamResourcePageMessageProducer.md)`
- `[SqliteStreamResourcePageMessageHandler](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Source\MessageHandlers\SqliteStreamResourcePageMessageHandler.md)`