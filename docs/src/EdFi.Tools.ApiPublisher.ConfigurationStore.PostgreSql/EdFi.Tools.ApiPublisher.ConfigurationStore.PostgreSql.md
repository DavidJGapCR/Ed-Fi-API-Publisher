## File: PostgreSqlConfigurationSource.cs

### 1. OVERVIEW
- **Purpose**: Defines a configuration source for retrieving application settings from a PostgreSQL database.
- **Architectural Role**: Configuration Source
- **Key Responsibilities**:
    - Holds connection details and encryption password for accessing PostgreSQL configuration.
    - Provides a mechanism to build a `PostgreSqlConfigurationProvider`.
- **Design Patterns**: Builder Pattern (implicitly, as it's part of `IConfigurationBuilder`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Microsoft.Extensions.Configuration.IConfigurationSource`, `PostgreSqlConfigurationProvider`
- **Error Handling**: Not explicitly detailed in the provided code.
- **Performance**: Not explicitly detailed in the provided code.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `Build` | Builds the `IConfigurationProvider` for this source. |

### 4. MAIN METHODS
- **Signature**: `Build(IConfigurationBuilder builder)`
- **Purpose**: Creates and returns a `PostgreSqlConfigurationProvider` instance.
- **Key Parameters**: `builder` - The configuration builder.
- **Returns**: `IConfigurationProvider` - The built configuration provider.

### 5. RELATIONSHIPS
- **Depends On**: [`PostgreSqlConfigurationProvider`](PostgreSqlConfigurationProvider.md)
- **Used By**: Unknown

## File: Plugin.cs

### 1. OVERVIEW
- **Purpose**: Implements the `IPlugin` interface to register PostgreSQL-specific configuration and dependency injection modules for the Ed-Fi API Publisher.
- **Architectural Role**: Plugin
- **Key Responsibilities**:
    - Conditionally registers the `PluginModule` based on configuration.
    - Provides extension points for configuration and dependency injection.
- **Design Patterns**: Plugin Pattern

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Autofac`, `EdFi.Tools.ApiPublisher.ConfigurationStore.PostgreSql.Modules.PluginModule`, `EdFi.Tools.ApiPublisher.Core.Configuration.IConfigurationRoot`, `EdFi.Tools.ApiPublisher.Core.Plugin.IPlugin`
- **Error Handling**: No explicit error handling patterns are evident in this class.
- **Performance**: No critical performance considerations are highlighted.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `ApplyConfiguration` | Applies initial configuration settings. |
| `PerformConfigurationRegistrations` | Performs dependency injection registrations based on initial configuration. |
| `PerformFinalRegistrations` | Performs final dependency injection registrations. |

### 4. MAIN METHODS
- **Signature**: `PerformConfigurationRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot initialConfigurationRoot)`
- **Purpose**: Registers the PostgreSQL-specific Autofac module if the PostgreSQL configuration provider is selected.
- **Key Parameters**:
    - `containerBuilder`: The Autofac container builder.
    - `initialConfigurationRoot`: The initial configuration root.
- **Returns**: `void`

### 5. RELATIONSHIPS
- **Depends On**: [`PluginModule`](../EdFi.Tools.ApiPublisher.Connections.Api/Modules/PluginModule.md), [`IPlugin`](../EdFi.Tools.ApiPublisher.Core/Plugin/IPlugin.md)
- **Used By**: Unknown

## File: PostgreSqlConfigurationProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides configuration values from a PostgreSQL database for the API publisher.
- **Architectural Role**: Configuration Provider
- **Key Responsibilities**: Loads configuration settings from PostgreSQL, retrieves encrypted values, and applies a configuration key prefix.
- **Design Patterns**: N/A

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Microsoft.Extensions.Configuration`, `PostgreSqlConfigurationSource`, `PostgreSqlConfigurationValuesProvider`.
- **Error Handling**: Not explicitly detailed in the provided code.
- **Performance**: Not explicitly detailed in the provided code.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `Load()` | Loads configuration data from the PostgreSQL source. |

### 4. MAIN METHODS
- **Signature**: `Load()`
- **Purpose**: Overrides the base `ConfigurationProvider.Load` to fetch settings from PostgreSQL.
- **Key Parameters**: N/A
- **Returns**: `void`. Populates the `Data` property of the `ConfigurationProvider`.

### 5. RELATIONSHIPS
- **Depends On**: [`PostgreSqlConfigurationSource`](PostgreSqlConfigurationSource.md), [`PostgreSqlConfigurationValuesProvider`](PostgreSqlConfigurationValuesProvider.md)
- **Used By**: N/A

## File: PostgreSqlConfigurationChangeVersionProcessedWriter.cs

### 1. OVERVIEW
- **Purpose**: Persists the last processed change version for a given API source and target connection to a PostgreSQL database.
- **Architectural Role**: Repository/Data Access
- **Key Responsibilities**:
    - Retrieves PostgreSQL configuration details.
    - Reads and updates the `lastChangeVersionsProcessed` JSON object in the `configuration_value` table.
    - Handles upsert logic for storing processed change versions.
- **Design Patterns**: None explicitly apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `EdFi.Tools.ApiPublisher.Core.Configuration`, `EdFi.Tools.ApiPublisher.Core.Processing`, `Microsoft.Extensions.Configuration`, `Newtonsoft.Json`, `Npgsql`
- **Error Handling**: Catches general exceptions during database operations and re-throws them with a more descriptive message.
- **Performance**: Database operations are asynchronous.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `SetProcessedChangeVersionAsync` | Asynchronously updates the processed change version for a given source and target connection in the PostgreSQL configuration store. |

### 4. MAIN METHODS
- **`SetProcessedChangeVersionAsync`**
    - **Signature**: `Task SetProcessedChangeVersionAsync(string sourceConnectionName, string targetConnectionName, long changeVersion, IConfigurationSection configurationStoreSection)`
    - **Purpose**: Updates the last processed change version for a specific API source and target connection in PostgreSQL.
    - **Key Parameters**:
        - `sourceConnectionName`: The name of the source API connection.
        - `targetConnectionName`: The name of the target API connection.
        - `changeVersion`: The change version to record as processed.
        - `configurationStoreSection`: Configuration section containing PostgreSQL store details.
    - **Returns**: `Task`

### 5. RELATIONSHIPS
- **Depends On**: `ConfigurationStoreHelper`, `IChangeVersionProcessedWriter`, `PostgresConfigurationStore`, `PostgreSqlConfigurationValuesProvider`
- **Used By**: `StreamingResourceProcessor`

## File: ConfigurationBuilderExtensions.cs

### 1. OVERVIEW
- **Purpose**: Extends `IConfigurationBuilder` to enable adding a PostgreSQL-based configuration source.
- **Architectural Role**: Extension/Utility
- **Key Responsibilities**: Provides a fluent API for integrating PostgreSQL configuration into the application's configuration system.
- **Design Patterns**: Extension Method

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `PostgreSqlConfigurationSource`
- **Error Handling**: Relies on `PostgreSqlConfigurationSource` for specific error handling.
- **Performance**: Performance is dependent on the underlying PostgreSQL database and network latency.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `AddConfigurationStoreForPostgreSql` | Adds a PostgreSQL configuration source to the `IConfigurationBuilder`. |

### 4. MAIN METHODS
- **Signature**: `AddConfigurationStoreForPostgreSql(this IConfigurationBuilder builder, string configurationKeyPath, string connectionString, string encryptionPassword)`
- **Purpose**: Configures and adds a `PostgreSqlConfigurationSource` to the builder.
- **Key Parameters**:
    - `configurationKeyPath`: The path within the configuration store where settings are located.
    - `connectionString`: The connection string for the PostgreSQL database.
    - `encryptionPassword`: The password used for encrypting/decrypting configuration values.
- **Returns**: `IConfigurationBuilder` - The modified configuration builder.

### 5. RELATIONSHIPS
- **Depends On**: [`PostgreSqlConfigurationSource`](PostgreSqlConfigurationSource.md)
- **Used By**: Unknown

## File: PostgresConfiguration.cs

### 1. OVERVIEW
- **Purpose**: Defines configuration structures for connecting to and encrypting data within a PostgreSQL database.
- **Architectural Role**: Model
- **Key Responsibilities**:
    - Holds the overall configuration for the PostgreSQL store.
    - Encapsulates specific connection details and encryption credentials for PostgreSQL.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None directly within this file.
- **Error Handling**: Not explicitly defined in this code.
- **Performance**: Not explicitly defined in this code.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| (None) | No public methods defined. |

### 4. MAIN METHODS
(No public methods to document)

### 5. RELATIONSHIPS
- **Depends On**: [`Version`](../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md)
- **Used By**: None explicitly defined in this code.

## File: PostgreSqlConfigurationValuesProvider.cs

### 1. OVERVIEW
- **Purpose**: Retrieves configuration values from a PostgreSQL database, supporting encrypted and unencrypted values.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Connects to a PostgreSQL database.
    - Executes SQL queries to fetch configuration data.
    - Decrypts encrypted configuration values using a provided password.
- **Design Patterns**: N/A

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: Npgsql (for PostgreSQL interaction), System.Data.
- **Error Handling**: Implicitly relies on Npgsql for database connection and query execution errors.
- **Performance**: Performance is dependent on database query optimization and the volume of configuration data.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| GetConfigurationValues | Retrieves configuration values from PostgreSQL. |

### 4. MAIN METHODS
- **Signature**: `GetConfigurationValues(string connectionString, string encryptionPassword, string configurationKeyPrefix)`
- **Purpose**: Fetches configuration settings from a PostgreSQL database, decrypting encrypted values.
- **Key Parameters**:
    - `connectionString`: The PostgreSQL database connection string.
    - `encryptionPassword`: The password used to decrypt encrypted configuration values.
    - `configurationKeyPrefix`: A prefix to filter configuration keys.
- **Returns**: `IDictionary<string, string>` - A dictionary of configuration keys and their corresponding values.

### 5. RELATIONSHIPS
- **Depends On**: `using`
- **Used By**: N/A

## File: PostgreSqlConfigurationNamedApiConnectionDetailsReader.cs

### 1. OVERVIEW
- **Purpose**: Reads named API connection details from a PostgreSQL configuration store.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Retrieves PostgreSQL connection string and encryption password.
    - Constructs a configuration source to read API connection details from PostgreSQL.
    - Parses and returns `ApiConnectionDetails`.
- **Design Patterns**: None explicitly apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IConfigurationSection`, `PostgresConfigurationStore`, `ApiConnectionDetails`, `INamedApiConnectionDetailsReader`, `ConfigurationBuilder`, `AddConfigurationStoreForPostgreSql`, `ConfigurationStoreHelper`.
- **Error Handling**: Throws an exception if the PostgreSQL encryption password is not provided.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `GetNamedApiConnectionDetails` | Retrieves API connection details for a given name from a PostgreSQL configuration store. |

### 4. MAIN METHODS
- **Signature**: `ApiConnectionDetails GetNamedApiConnectionDetails(string apiConnectionName, IConfigurationSection configurationStoreSection)`
- **Purpose**: Retrieves API connection details for a given name from a PostgreSQL configuration store.
- **Key Parameters**:
    - `apiConnectionName`: The name of the API connection to retrieve.
    - `configurationStoreSection`: The configuration section containing PostgreSQL store details.
- **Returns**: An `ApiConnectionDetails` object populated with the retrieved information.

### 5. RELATIONSHIPS
- **Depends On**: [`ApiConnectionDetails`](../EdFi.Tools.ApiPublisher.Connections.Api/Configuration/ApiConnectionDetails.md), [`INamedApiConnectionDetailsReader`](../EdFi.Tools.ApiPublisher.Connections.Api/Configuration/INamedApiConnectionDetailsReader.md), [`Connections`](../EdFi.Tools.ApiPublisher.Core/Configuration/ConnectionConfiguration.md), [`ConfigurationStoreHelper`](../EdFi.Tools.ApiPublisher.Core/Configuration/ConfigurationStoreHelper.md), [`PostgresConfigurationStore`](PostgresConfiguration.md), [`Version`](../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md), [`using`](../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md)
- **Used By**: Unknown