## File: SqlServerConfigurationNamedApiConnectionDetailsReader.cs

### 1. OVERVIEW
- **Purpose**: Reads named API connection details from a SQL Server configuration store.
- **Architectural Role**: Configuration Reader
- **Key Responsibilities**:
    - Retrieves SQL Server connection string from the configuration store.
    - Dynamically builds a configuration source to read API connection details from SQL Server.
    - Deserializes SQL Server configuration into `ApiConnectionDetails`.
- **Design Patterns**: None explicitly apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Microsoft.Extensions.Configuration`, `EdFi.Tools.ApiPublisher.Connections.Api.Configuration`, `EdFi.Tools.ApiPublisher.Core.Configuration`.
- **Error Handling**: Implicit error handling through `IConfiguration`'s `Get` method, which may throw exceptions if deserialization fails or the configuration is missing.
- **Performance**: Performance is dependent on the underlying SQL Server query execution and configuration loading mechanisms.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `GetNamedApiConnectionDetails` | Retrieves API connection details for a given named connection from the SQL Server configuration store. |

### 4. MAIN METHODS
- **Signature**: `ApiConnectionDetails GetNamedApiConnectionDetails(string apiConnectionName, IConfigurationSection configurationStoreSection)`
- **Purpose**: Retrieves API connection details for a given named connection from the SQL Server configuration store.
- **Key Parameters**:
    - `apiConnectionName`: The name of the API connection to retrieve.
    - `configurationStoreSection`: The `IConfigurationSection` representing the SQL Server configuration store.
- **Returns**: An `ApiConnectionDetails` object populated with the retrieved connection information.

### 5. RELATIONSHIPS
- **Depends On**: [`ApiConnectionDetails`](../EdFi.Tools.ApiPublisher.Connections.Api/Configuration/ApiConnectionDetails.md), [`SqlServerConfigurationStore`](SqlServerConfiguration.md), [`INamedApiConnectionDetailsReader`](../EdFi.Tools.ApiPublisher.Connections.Api/Configuration/INamedApiConnectionDetailsReader.md), [`ConfigurationStoreHelper`](../EdFi.Tools.ApiPublisher.Core/Configuration/ConfigurationStoreHelper.md)
- **Used By**: Unknown

## File: SqlServerConfiguration.cs

### 1. OVERVIEW
- **Purpose**: Defines the structure for storing SQL Server connection details for the configuration store.
- **Architectural Role**: Model
- **Key Responsibilities**:
    - Represents the top-level configuration for a SQL Server configuration store.
    - Holds the specific SQL Server connection string.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None explicitly defined within this file.
- **Error Handling**: N/A
- **Performance**: N/A

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| N/A | No public methods defined. |

### 4. MAIN METHODS
N/A

### 5. RELATIONSHIPS
- **Depends On**: [`Version`](../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md)
- **Used By**:
    - `SqlServerConfigurationStore`
    - `SqlServerConfiguration`

## File: SqlServerConfigurationChangeVersionProcessedWriter.cs

### 1. OVERVIEW
- **Purpose**: Persists the last processed change version for a given source and target API connection to a SQL Server database.
- **Architectural Role**: Repository/Data Access
- **Key Responsibilities**:
    - Retrieves existing processed change versions from SQL Server.
    - Updates the processed change version for a specific target connection.
    - Stores the updated change versions back to SQL Server.
- **Design Patterns**: None explicitly apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Microsoft.Data.SqlClient`, `Microsoft.Extensions.Configuration`, `Newtonsoft.Json`.
- **Error Handling**: Catches generic `Exception` and re-throws with a more descriptive message indicating the failure to write the change version.
- **Performance**: Uses asynchronous operations (`async`/`await`) for database interactions.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `SetProcessedChangeVersionAsync` | Asynchronously updates the last processed change version for a given source and target connection in SQL Server. |

### 4. MAIN METHODS
- **`SetProcessedChangeVersionAsync`**
    - **Signature**: `Task SetProcessedChangeVersionAsync(string sourceConnectionName, string targetConnectionName, long changeVersion, IConfigurationSection configurationStoreSection)`
    - **Purpose**: Updates the last processed change version for a specific target connection in SQL Server.
    - **Key Parameters**:
        - `sourceConnectionName`: The name of the source API connection.
        - `targetConnectionName`: The name of the target API connection.
        - `changeVersion`: The new change version to record as processed.
        - `configurationStoreSection`: Configuration section containing SQL Server connection details.
    - **Returns**: `Task` representing the asynchronous operation.

### 5. RELATIONSHIPS
- **Depends On**: `SqlServerConfigurationStore`, `ConfigurationStoreHelper`, `IChangeVersionProcessedWriter`
- **Used By**: `StreamingResourceProcessor`

## File: SqlServerConfigurationSource.cs

### 1. OVERVIEW
- **Purpose**: Defines a configuration source for retrieving settings from a SQL Server database.
- **Architectural Role**: Configuration Provider
- **Key Responsibilities**:
    - Stores connection string and configuration key for SQL Server.
    - Builds an `SqlServerConfigurationProvider` to read configuration values.
- **Design Patterns**: Builder Pattern (implicitly, through `IConfigurationBuilder`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Microsoft.Extensions.Configuration`
- **Error Handling**: No explicit error handling patterns are evident in this class.
- **Performance**: Performance is dependent on the underlying SQL Server query execution.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `SqlServerConfigurationSource(string configurationKey, string connectionString)` | Initializes a new instance of the `SqlServerConfigurationSource` class. |
| `Build(IConfigurationBuilder builder)` | Builds the `SqlServerConfigurationProvider` for this source. |

### 4. MAIN METHODS
- **Signature**: `Build(IConfigurationBuilder builder)`
- **Purpose**: Creates and returns the `IConfigurationProvider` responsible for reading configuration from SQL Server.
- **Key Parameters**:
    - `builder`: The `IConfigurationBuilder` to which the provider will be added.
- **Returns**: An `IConfigurationProvider` instance.

### 5. RELATIONSHIPS
- **Depends On**: [`SqlServerConfigurationProvider`](SqlServerConfigurationProvider.md)
- **Used By**: Unknown

## File: SqlServerConfigurationProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides configuration values from a SQL Server database to the .NET configuration system.
- **Architectural Role**: Configuration Provider
- **Key Responsibilities**:
    - Connects to a SQL Server instance.
    - Executes a stored procedure (`dbo.GetConfigurationValues`) to retrieve configuration data.
    - Maps retrieved data into a key-value dictionary for the configuration system.
- **Design Patterns**: Configuration Provider Pattern

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Microsoft.Data.SqlClient`, `Microsoft.Extensions.Configuration`, `System.Data`, `System.Collections.Generic`, `System`
- **Error Handling**: Relies on `SqlConnection` and `SqlCommand` for underlying database error handling.
- **Performance**: Performance is dependent on the efficiency of the `dbo.GetConfigurationValues` stored procedure and the network latency to the SQL Server.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `SqlServerConfigurationProvider(SqlServerConfigurationSource)` | Initializes a new instance of the `SqlServerConfigurationProvider` class. |
| `Load()` | Loads configuration values from the SQL Server data source. |

### 4. MAIN METHODS
- **Signature**: `Load()`
- **Purpose**: Loads configuration values from the SQL Server data source into the `Data` property.
- **Key Parameters**: None
- **Returns**: `void`

### 5. RELATIONSHIPS
- **Depends On**: [`SqlServerConfigurationSource`](SqlServerConfigurationSource.md)
- **Used By**: None

## File: ConfigurationBuilderExtensions.cs

### 1. OVERVIEW
- **Purpose**: Extends `IConfigurationBuilder` to enable adding SQL Server as a configuration source.
- **Architectural Role**: Extension
- **Key Responsibilities**: Provides a fluent API for integrating SQL Server configuration into the .NET configuration system.
- **Design Patterns**: Extension Method

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `SqlServerConfigurationSource`
- **Error Handling**: N/A
- **Performance**: N/A

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `AddConfigurationStoreForSqlServer` | Adds a SQL Server configuration source to the `IConfigurationBuilder`. |

### 4. MAIN METHODS
- **Signature**: `AddConfigurationStoreForSqlServer(this IConfigurationBuilder builder, string configurationKeyPath, string connectionString)`
- **Purpose**: Adds a SQL Server configuration source to the `IConfigurationBuilder`.
- **Key Parameters**:
    - `configurationKeyPath`: The path within the configuration store to retrieve settings from.
    - `connectionString`: The SQL Server connection string.
- **Returns**: `IConfigurationBuilder` - The modified `IConfigurationBuilder` instance.

### 5. RELATIONSHIPS
- **Depends On**: [`SqlServerConfigurationSource`](SqlServerConfigurationSource.md)
- **Used By**: N/A

## File: Plugin.cs

### 1. OVERVIEW
- **Purpose**: Implements the `IPlugin` interface to register SQL Server-specific configuration and dependency injection modules for the API Publisher.
- **Architectural Role**: Plugin
- **Key Responsibilities**:
    - Conditionally registers SQL Server configuration modules based on initial configuration.
    - Provides extension points for API Publisher plugins.
- **Design Patterns**: Plugin Pattern

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: Autofac, EdFi.Tools.ApiPublisher.ConfigurationStore.SqlServer.Modules, EdFi.Tools.ApiPublisher.Core.Configuration, EdFi.Tools.ApiPublisher.Core.Plugin, Microsoft.Extensions.Configuration.
- **Error Handling**: No explicit error handling patterns are evident in this class.
- **Performance**: No critical performance considerations are apparent.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `ApplyConfiguration` | Applies initial configuration settings. |
| `PerformConfigurationRegistrations` | Performs dependency injection registrations based on initial configuration. |
| `PerformFinalRegistrations` | Performs final dependency injection registrations. |

### 4. MAIN METHODS
- **Signature**: `PerformConfigurationRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot initialConfigurationRoot)`
- **Purpose**: Registers the `PluginModule` if the SQL Server configuration provider is selected.
- **Key Parameters**:
    - `containerBuilder`: The Autofac container builder.
    - `initialConfigurationRoot`: The initial configuration root.
- **Returns**: void

### 5. RELATIONSHIPS
- **Depends On**: [`PluginModule`](../EdFi.Tools.ApiPublisher.Connections.Api/Modules/PluginModule.md), [`IPlugin`](../EdFi.Tools.ApiPublisher.Core/Plugin/IPlugin.md)
- **Used By**: None explicitly defined in the provided context.