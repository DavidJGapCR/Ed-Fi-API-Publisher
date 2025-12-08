# PluginModule

**Purpose**: Registers the SQLite connection details within the dependency injection container.
**Architectural Role**: Dependency Injection Module / Configuration
**Design Patterns**: Dependency Injection (Autofac Module)
**Key Responsibilities**:
*   Configures Autofac to register specific types for dependency injection.
*   Makes the `SqliteConnectionDetails` available under a named registration for `INamedConnectionDetails`.

## TECHNICAL DETAILS

### Dependencies

*   **Autofac**: This class is an Autofac `Module`, leveraging its dependency injection capabilities.
*   **EdFi.Tools.ApiPublisher.Connections.Sqlite.Configuration.SqliteConnectionDetails**: The concrete type being registered.
*   **EdFi.Tools.ApiPublisher.Core.Configuration.INamedConnectionDetails**: The interface under which `SqliteConnectionDetails` is registered.
*   **EdFi.Tools.ApiPublisher.Connections.Sqlite.Plugin**: Provides the constant `SqliteConnectionType` string for named registration.

## API REFERENCE

### `Load`
<!-- METHOD: Load -->

**Purpose**: Overrides the base `Module.Load` method to define Autofac registrations.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | `ContainerBuilder` | The Autofac container builder used to register components. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- No specific exceptions are documented for this method.

**Example**:
```csharp
// This method is called internally by Autofac during container building.
// Direct instantiation and calling is not typical.
```

**Notes**:
- This method is the core of the Autofac module's configuration.
- It registers `SqliteConnectionDetails` as an `INamedConnectionDetails` with the key `Plugin.SqliteConnectionType`.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

This `PluginModule` is designed to be automatically discovered and loaded by Autofac when building the application's dependency injection container. It doesn't require direct instantiation or explicit calling in typical application code.

When the `ApiPublisher` application initializes its Autofac container, it will discover and execute this `PluginModule`, making `SqliteConnectionDetails` available for injection wherever `INamedConnectionDetails` with the name `Plugin.SqliteConnectionType` is requested.

```csharp
// Example of how Autofac might use this module internally:
// var containerBuilder = new ContainerBuilder();
// containerBuilder.RegisterModule<PluginModule>(); // Autofac discovers and loads the module
// var container = containerBuilder.Build();
//
// // Later, when resolving dependencies:
// var sqliteDetails = container.ResolveNamed<INamedConnectionDetails>(Plugin.SqliteConnectionType);
```

## RELATIONSHIPS

### Depends On
*   `[Module](https://autofac.org/apidoc/html/T_Autofac_Module.htm)` - Base class for Autofac modules.
*   `[ContainerBuilder](https://autofac.org/apidoc/html/T_Autofac_ContainerBuilder.htm)` - Used to register dependencies.
*   `[SqliteConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Configuration\SqliteConnectionDetails.md)` - The concrete type being registered.
*   `[INamedConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\INamedConnectionDetails.md)` - The interface under which `SqliteConnectionDetails` is registered.
*   `[Plugin](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Aws\Plugin.md)` - Provides the `SqliteConnectionType` constant.

### Used By
*   Autofac's container building process (implicitly).

### See Also
*   `[SqliteConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Sqlite\Configuration\SqliteConnectionDetails.md)` - For details on the connection configuration itself.
*   `[INamedConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\INamedConnectionDetails.md)` - For understanding the interface used for named connection registrations.