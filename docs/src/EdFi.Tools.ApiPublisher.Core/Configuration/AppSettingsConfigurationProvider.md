# AppSettingsConfigurationProvider

**Purpose**: Provides access to application settings loaded from `appSettings.json` and environment-specific `appSettings.{environment}.json` files.
**Architectural Role**: Configuration Provider
**Design Patterns**: Lazy Initialization
**Key Responsibilities**:
*   Loads configuration from `appSettings.json`.
*   Loads environment-specific configuration from `appSettings.{environment}.json`.
*   Provides a unified `IConfiguration` interface for accessing settings.

## TECHNICAL DETAILS

### Dependencies

This class depends on the following external libraries:
*   `Microsoft.Extensions.Configuration`: For building and managing application configuration.
*   `Microsoft.Extensions.Configuration.Json`: For loading configuration from JSON files.

### Configuration

The provider loads configuration from the following files, in order:
1.  `appSettings.json` (optional, reloads on change)
2.  `appSettings.{environmentName}.json` (optional), where `{environmentName}` is determined by the `ASPNETCORE_ENVIRONMENT` environment variable.

### Thread Safety

The `Lazy<IConfiguration>` ensures that the configuration is built only once and is thread-safe. Subsequent calls to `GetConfiguration()` will return the same, already initialized `IConfiguration` instance.

## API REFERENCE

### Method Summary

| Method Name      | Description                                           |
|------------------|-------------------------------------------------------|
| `GetConfiguration` | Retrieves the loaded `IConfiguration` instance.       |

### Property Summary

None.

## METHOD DOCUMENTATION

### `GetConfiguration`
<!-- METHOD: GetConfiguration -->

**Purpose**: Retrieves the loaded `IConfiguration` instance, which provides access to application settings.

**Parameters**:
None.

**Returns**: `IConfiguration` - The `IConfiguration` object containing application settings.

**Throws**:
None.

**Example**:
```csharp
var configurationProvider = new AppSettingsConfigurationProvider();
IConfiguration configuration = configurationProvider.GetConfiguration();

string apiEndpoint = configuration["ApiSettings:Endpoint"];
Console.WriteLine($"API Endpoint: {apiEndpoint}");
```

**Notes**:
*   The `IConfiguration` object is lazily initialized upon the first call to this method.
*   The configuration is built by combining `appSettings.json` and the environment-specific `appSettings.{environment}.json` file.

<!-- END_METHOD: GetConfiguration -->

## USAGE EXAMPLES

### Basic Usage

This example demonstrates how to instantiate the provider and retrieve configuration values.

```csharp
using EdFi.Tools.ApiPublisher.Core.Configuration;

// ...

var configurationProvider = new AppSettingsConfigurationProvider();
IConfiguration configuration = configurationProvider.GetConfiguration();

// Accessing a setting from appSettings.json
string connectionString = configuration.GetConnectionString("DefaultConnection");

// Accessing a setting from an environment-specific file (e.g., appSettings.Development.json)
string logLevel = configuration["Logging:LogLevel:Default"];

Console.WriteLine($"Connection String: {connectionString}");
Console.WriteLine($"Log Level: {logLevel}");
```

## RELATIONSHIPS

### Depends On

*   `[IConfiguration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfiguration)`: The interface representing application configuration settings.
*   `[ConfigurationBuilder](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationbuilder)`: Used to construct the configuration object by adding sources.
*   `[Lazy<T>](https://docs.microsoft.com/en-us/dotnet/api/system.lazy-1)`: Used for lazy initialization of the `IConfiguration` instance, ensuring it's built only when needed.
*   `[Environment](https://docs.microsoft.com/en-us/dotnet/api/system.environment)`: Used to retrieve the current environment name from `ASPNETCORE_ENVIRONMENT`.
*   `[IAppSettingsConfigurationProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\IAppSettingsConfigurationProvider.md)`: The interface implemented by this class.

### Used By

*   This information is not directly available from the provided context. However, any component requiring access to application settings via `IAppSettingsConfigurationProvider` would likely use this class.

### See Also

*   `[IAppSettingsConfigurationProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\IAppSettingsConfigurationProvider.md)`: The interface defining the contract for configuration providers.