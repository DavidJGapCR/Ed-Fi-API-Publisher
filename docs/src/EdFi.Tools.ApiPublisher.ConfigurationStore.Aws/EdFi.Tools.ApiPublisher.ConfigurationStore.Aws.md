## File: AwsSystemManagerChangeVersionProcessedWriter.cs

### 1. OVERVIEW
- **Purpose**: Writes the last processed change version for a given source and target connection to AWS Systems Manager Parameter Store.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Reads existing processed change versions from AWS Systems Manager.
    - Updates or creates a parameter with the latest processed change version.
    - Handles AWS Systems Manager API interactions.
- **Design Patterns**: None explicitly apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Amazon.SimpleSystemsManagement`, `EdFi.Tools.ApiPublisher.Core.Configuration`, `EdFi.Tools.ApiPublisher.Core.Processing`, `Microsoft.Extensions.Configuration`, `Newtonsoft.Json`, `Serilog`.
- **Error Handling**: Catches `ParameterNotFoundException` to handle non-existent parameters and throws generic `Exception` for other AWS API failures.
- **Performance**: Asynchronous operations (`async`/`await`) are used for AWS API calls.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `SetProcessedChangeVersionAsync` | Asynchronously writes the processed change version to AWS Systems Manager Parameter Store. |

### 4. MAIN METHODS
- **Signature**: `Task SetProcessedChangeVersionAsync(string sourceConnectionName, string targetConnectionName, long changeVersion, IConfigurationSection configurationStoreSection)`
- **Purpose**: Updates the processed change version for a specific API connection pair in AWS Systems Manager.
- **Key Parameters**:
    - `sourceConnectionName`: The name of the source API connection.
    - `targetConnectionName`: The name of the target API connection.
    - `changeVersion`: The change version to record as processed.
    - `configurationStoreSection`: Configuration section containing AWS parameters.
- **Returns**: `Task` representing the asynchronous operation.

### 5. RELATIONSHIPS
- **Depends On**: `IAmazonSimpleSystemsManagement`, `IChangeVersionProcessedWriter`, `ConfigurationStoreHelper`, `AWSOptionsExtensions`
- **Used By**: `StreamingResourceProcessor`

## File: AwsSystemManagerNamedApiConnectionDetailsReader.cs

### 1. OVERVIEW
- **Purpose**: Reads API connection details from AWS Systems Manager for a named API connection.
- **Architectural Role**: Configuration Provider
- **Key Responsibilities**:
    - Retrieves AWS Systems Manager configuration for a specific API connection.
    - Deserializes the configuration into `ApiConnectionDetails`.
    - Assigns the connection name to the loaded details.
- **Design Patterns**: None explicitly apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Microsoft.Extensions.Configuration.SystemsManager`, `EdFi.Tools.ApiPublisher.Connections.Api.Configuration.ApiConnectionDetails`, `EdFi.Tools.ApiPublisher.Core.Configuration.INamedApiConnectionDetailsReader`, `EdFi.Tools.ApiPublisher.Core.Configuration.ConfigurationStoreHelper`.
- **Error Handling**: Relies on the underlying configuration provider for error handling during retrieval and deserialization.
- **Performance**: Performance is dependent on AWS Systems Manager latency and the size of the configuration data.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `GetNamedApiConnectionDetails` | Retrieves and returns API connection details for a given name from AWS Systems Manager. |

### 4. MAIN METHODS
- **Signature**: `ApiConnectionDetails GetNamedApiConnectionDetails(string apiConnectionName, IConfigurationSection configurationStoreSection)`
- **Purpose**: Loads API connection details from AWS Systems Manager based on the provided connection name.
- **Key Parameters**:
    - `apiConnectionName`: The name of the API connection to retrieve.
    - `configurationStoreSection`: The configuration section containing AWS Systems Manager settings.
- **Returns**: An `ApiConnectionDetails` object populated with data from AWS Systems Manager.

### 5. RELATIONSHIPS
- **Depends On**: [`ApiConnectionDetails`](../EdFi.Tools.ApiPublisher.Connections.Api/Configuration/ApiConnectionDetails.md), [`INamedApiConnectionDetailsReader`](../EdFi.Tools.ApiPublisher.Connections.Api/Configuration/INamedApiConnectionDetailsReader.md), [`ConfigurationStoreHelper`](../EdFi.Tools.ApiPublisher.Core/Configuration/ConfigurationStoreHelper.md)
- **Used By**: Not specified in the provided context.

## File: Plugin.cs

### 1. OVERVIEW
- **Purpose**: Implements the `IPlugin` interface to register AWS Parameter Store configuration capabilities for the API Publisher.
- **Architectural Role**: Plugin
- **Key Responsibilities**:
    - Registers AWS Parameter Store as a configuration provider.
    - Conditionally applies module registrations based on configuration selection.
- **Design Patterns**: Plugin Pattern

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: Autofac, EdFi.Tools.ApiPublisher.ConfigurationStore.Aws.Modules, EdFi.Tools.ApiPublisher.Core.Configuration, EdFi.Tools.ApiPublisher.Core.Plugin, Microsoft.Extensions.Configuration.
- **Error Handling**: No explicit error handling patterns are evident in this class.
- **Performance**: No critical performance considerations are apparent.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| ApplyConfiguration | Applies initial configuration settings. |
| PerformConfigurationRegistrations | Performs dependency injection registrations for configuration. |
| PerformFinalRegistrations | Performs final dependency injection registrations. |

### 4. MAIN METHODS
- **Signature**: `PerformConfigurationRegistrations(ContainerBuilder containerBuilder, IConfigurationRoot initialConfigurationRoot)`
- **Purpose**: Registers the `PluginModule` if the AWS Parameter Store configuration provider is selected.
- **Key Parameters**:
    - `containerBuilder`: The Autofac container builder.
    - `initialConfigurationRoot`: The initial configuration root.
- **Returns**: void

### 5. RELATIONSHIPS
- **Depends On**: [`PluginModule`](../EdFi.Tools.ApiPublisher.Connections.Api/Modules/PluginModule.md), [`IPlugin`](../EdFi.Tools.ApiPublisher.Core/Plugin/IPlugin.md)
- **Used By**: None explicitly defined in the provided context.