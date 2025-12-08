# SqliteAsTargetModule

**Purpose**: Configures Autofac dependency injection for SQLite as a target connection within the API Publisher.
**Architectural Role**: Dependency Injection Module / Configuration
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
*   Registers SQLite connection details and the connection itself.
*   Registers factories for processing different types of data messages (key changes, upserts, deletes).
*   Registers initiators for various publishing stages.
*   Registers a finalization activity for saving publishing metadata.

## TECHNICAL DETAILS

### Dependencies

This module relies on several external components for its functionality:

*   **Autofac**: For managing the dependency injection container.
*   **Microsoft.Data.Sqlite**: For establishing SQLite database connections.
*   **Microsoft.Extensions.Configuration**: For reading configuration settings.
*   **EdFi.Tools.ApiPublisher.Core**: Provides core interfaces and abstract classes for publishing operations, including configuration, processing, and finalization.
*   **EdFi.Tools.ApiPublisher.Connections.Sqlite**: Provides specific implementations for SQLite connections and processing.

### Configuration

The module reads connection details from the `IConfigurationRoot` provided during its construction. Specifically, it expects a configuration structure like:

```json
{
  "Connections": {
    "Target": {
      "File": "path/to/your/sqlite.db"
    }
  }
}
```

The `File` property within the `Target` section of the `Connections` configuration is used to establish the SQLite database connection.

## API REFERENCE

### Class Members

| Member Type | Name | Description |
|---|---|---|
| Constructor | `SqliteAsTargetModule(IConfigurationRoot finalConfiguration)` | Initializes a new instance of the `SqliteAsTargetModule` class. |
| Method | `Load(ContainerBuilder builder)` | Loads the module's registrations into the Autofac container. |

## METHOD DOCUMENTATION

### `Load(ContainerBuilder builder)`
<!-- METHOD: Load -->

**Purpose**: Configures the Autofac dependency injection container with registrations specific to using SQLite as a target connection. This includes registering connection details, the SQLite connection object, processing block factories for different message types, publishing stage initiators, and a finalization activity.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | `ContainerBuilder` | The Autofac container builder to which registrations will be added. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- `Microsoft.Extensions.Configuration.ConfigurationException`: If the expected configuration sections (`Connections:Target:File`) are not found.

**Example**:
```csharp
// This method is called internally by Autofac during container building.
// Example of how it might be invoked in a larger application context:
var configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json")
    .Build();

var builder = new ContainerBuilder();
builder.RegisterModule(new SqliteAsTargetModule(configuration));
var container = builder.Build();
```

**Notes**:
- This method is the core of the module's functionality, defining how SQLite-specific components are registered within the DI container.
- It leverages the provided `IConfigurationRoot` to dynamically configure the SQLite connection string based on application settings.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

This module is designed to be registered with an Autofac `ContainerBuilder` as part of the application's dependency injection setup.

```csharp
// Assuming you have your configuration loaded into a IConfigurationRoot object
var configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json")
    .Build();

// Create an Autofac container builder
var builder = new ContainerBuilder();

// Register the SqliteAsTargetModule, passing the configuration
builder.RegisterModule(new SqliteAsTargetModule(configuration));

// Other modules and registrations would go here...

// Build the container
var container = builder.Build();

// Now, components that depend on SQLite-specific services or configurations
// can be resolved from the container. For example:
// var sqliteConnection = container.Resolve<SqliteConnection>();
// var targetConnectionDetails = container.Resolve<ITargetConnectionDetails>();
```

## RELATIONSHIPS

### Depends On
- `[SqliteConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Configuration\SqliteConnectionDetails.md)`: Used to deserialize target connection configuration for SQLite.
- `[ITargetConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ITargetConnectionDetails.md)`: Interface for target connection details, which `SqliteConnectionDetails` implements.
- `[SqliteConnection](https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqliteconnection)`: The actual database connection object for SQLite.
- `[IConfigurationRoot](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationroot)`: Represents the application's configuration.
- `[Module](https://autofac.org/api/Autofac.Module.html)`: Base class for Autofac modules.
- `[ContainerBuilder](https://autofac.org/api/Autofac.ContainerBuilder.html)`: Autofac class for building the dependency injection container.
- `[IProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IProcessingBlocksFactory.md)`: Interface for factories that create processing blocks for different message types.
- `[KeyChangesJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: Represents a message containing key changes.
- `[UpsertsJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: Represents a message containing upsert operations.
- `[DeletesJsonMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Messages\ResourceJsonMessage.md)`: Represents a message containing delete operations.
- `[ChangeResourceKeyProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Blocks\ChangeResourceKeyProcessingBlocksFactory.md)`: Factory for creating processing blocks for key changes.
- `[UpsertProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Blocks\UpsertProcessingBlocksFactory.md)`: Factory for creating processing blocks for upserts.
- `[DeleteResourceProcessingBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Blocks\DeleteResourceProcessingBlocksFactory.md)`: Factory for creating processing blocks for deletes.
- `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`: Interface for initiating publishing stages.
- `[PublishingStage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\PublishingStage.md)`: Enum defining different publishing stages.
- `[KeyChangePublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Initiators\KeyChangePublishingStageInitiator.md)`: Initiator for the key changes publishing stage.
- `[UpsertPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Processing\Target\Initiators\UpsertPublishingStageInitiator.md)`: Initiator for the upserts publishing stage.
- `[DeletePublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Initiators\DeletePublishingStageInitiator.md)`: Initiator for the deletes publishing stage.
- `[IFinalizationActivity](docs\src\EdFi.Tools.ApiPublisher.Core\Finalization\IFinalizationActivity.md)`: Interface for activities to be performed after publishing.
- `[SavePublishingOperationMetadataFinalizationActivity](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Finalization\SavePublishingOperationMetadataFinalizationActivity.md)`: A finalization activity that saves publishing operation metadata.

### Used By
- This module is typically used during the application's startup phase when the Autofac container is being configured. It is not directly "used by" other runtime components in the same way a service is.

### See Also
- `[SqliteConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Configuration\SqliteConnectionDetails.md)`
- `[SqliteConnection](https://learn.microsoft.com/en-us/dotnet/api/microsoft.data.sqlite.sqliteconnection)`
- `[Autofac.Module](https://autofac.org/api/Autofac.Module.html)`