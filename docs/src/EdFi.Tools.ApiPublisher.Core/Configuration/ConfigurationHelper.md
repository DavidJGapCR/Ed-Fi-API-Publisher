# ConfigurationHelper Class

## Overview

**Purpose**: Provides utility methods for retrieving configuration values related to connection types and configuration store providers.
**Architectural Role**: Configuration Helper
**Design Patterns**: None explicitly recognized.
**Key Responsibilities**:
*   Retrieves the name of the configuration store provider from the application's configuration.
*   Determines the connection type for the source system.
*   Determines the connection type for the target system.

## Technical Details

### Dependencies

This class relies on the `Microsoft.Extensions.Configuration` namespace for accessing configuration settings.

### Configuration

The `ConfigurationHelper` class reads configuration values from an `IConfigurationRoot` object. The following configuration sections and keys are expected:

*   `configurationStore`:
    *   `provider`: Specifies the name of the configuration store provider.
*   `Connections`:
    *   `Source`:
        *   `Type`: Specifies the connection type for the source system (defaults to "api" if not found).
    *   `Target`:
        *   `Type`: Specifies the connection type for the target system (defaults to "api" if not found).

## API Reference

| Method Name                     | Description                                                               |
|---------------------------------|---------------------------------------------------------------------------|
| `GetConfigurationStoreProviderName` | Retrieves the name of the configured configuration store provider.        |
| `GetSourceConnectionType`       | Retrieves the configured connection type for the source system.           |
| `GetTargetConnectionType`       | Retrieves the configured connection type for the target system.           |

## Method Documentation

### `GetConfigurationStoreProviderName`
<!-- METHOD: GetConfigurationStoreProviderName -->

**Purpose**: Retrieves the name of the configured configuration store provider from the application's configuration.

**Parameters**:
| Name            | Type            | Description                               |
|-----------------|-----------------|-------------------------------------------|
| `configurationRoot` | `IConfigurationRoot` | The root configuration object to read from. |

**Returns**: `string` - The name of the configuration store provider. Returns `null` if the provider is not configured.

**Throws**:
- None explicitly documented. Potential `System.NullReferenceException` if `configurationRoot` is null.

**Example**:
```csharp
// Assuming configurationRoot is an IConfigurationRoot instance
string providerName = ConfigurationHelper.GetConfigurationStoreProviderName(configurationRoot);
Console.WriteLine($"Configuration store provider: {providerName}");
```

**Notes**:
- This method specifically looks for a section named "configurationStore" and a key named "provider" within it.

<!-- END_METHOD: GetConfigurationStoreProviderName -->

### `GetSourceConnectionType`
<!-- METHOD: GetSourceConnectionType -->

**Purpose**: Retrieves the configured connection type for the source system. Defaults to "api" if not explicitly set.

**Parameters**:
| Name            | Type            | Description                               |
|-----------------|-----------------|-------------------------------------------|
| `configurationRoot` | `IConfigurationRoot` | The root configuration object to read from. |

**Returns**: `string` - The connection type for the source system. Defaults to "api".

**Throws**:
- None explicitly documented. Potential `System.NullReferenceException` if `configurationRoot` is null.

**Example**:
```csharp
// Assuming configurationRoot is an IConfigurationRoot instance
string sourceType = ConfigurationHelper.GetSourceConnectionType(configurationRoot);
Console.WriteLine($"Source connection type: {sourceType}");
```

**Notes**:
- This method looks for the "Type" key within the "Source" section under "Connections".
- If the "Type" key is not found or is empty, it returns "api".

<!-- END_METHOD: GetSourceConnectionType -->

### `GetTargetConnectionType`
<!-- METHOD: GetTargetConnectionType -->

**Purpose**: Retrieves the configured connection type for the target system. Defaults to "api" if not explicitly set.

**Parameters**:
| Name            | Type            | Description                               |
|-----------------|-----------------|-------------------------------------------|
| `configurationRoot` | `IConfigurationRoot` | The root configuration object to read from. |

**Returns**: `string` - The connection type for the target system. Defaults to "api".

**Throws**:
- None explicitly documented. Potential `System.NullReferenceException` if `configurationRoot` is null.

**Example**:
```csharp
// Assuming configurationRoot is an IConfigurationRoot instance
string targetType = ConfigurationHelper.GetTargetConnectionType(configurationRoot);
Console.WriteLine($"Target connection type: {targetType}");
```

**Notes**:
- This method looks for the "Type" key within the "Target" section under "Connections".
- If the "Type" key is not found or is empty, it returns "api".

<!-- END_METHOD: GetTargetConnectionType -->

## Usage Examples

### Basic Configuration Retrieval

This example demonstrates how to use `ConfigurationHelper` to get the source and target connection types from a provided `IConfigurationRoot`.

```csharp
using Microsoft.Extensions.Configuration;
using EdFi.Tools.ApiPublisher.Core.Configuration;

// Assume configurationRoot is already loaded, for example from appsettings.json
var configurationBuilder = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", optional: true);
IConfigurationRoot configurationRoot = configurationBuilder.Build();

string sourceConnectionType = ConfigurationHelper.GetSourceConnectionType(configurationRoot);
string targetConnectionType = ConfigurationHelper.GetTargetConnectionType(configurationRoot);

Console.WriteLine($"Source connection type: {sourceConnectionType}");
Console.WriteLine($"Target connection type: {targetConnectionType}");

// Example appsettings.json snippet:
// {
//   "Connections": {
//     "Source": {
//       "Type": "rest"
//     },
//     "Target": {
//       "Type": "api"
//     }
//   }
// }
```

### Retrieving Configuration Store Provider

This example shows how to fetch the name of the configuration store provider.

```csharp
using Microsoft.Extensions.Configuration;
using EdFi.Tools.ApiPublisher.Core.Configuration;

// Assume configurationRoot is already loaded
var configurationBuilder = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json", optional: true);
IConfigurationRoot configurationRoot = configurationBuilder.Build();

string providerName = ConfigurationHelper.GetConfigurationStoreProviderName(configurationRoot);

if (!string.IsNullOrEmpty(providerName))
{
    Console.WriteLine($"Using configuration store provider: {providerName}");
}
else
{
    Console.WriteLine("No specific configuration store provider configured.");
}

// Example appsettings.json snippet:
// {
//   "configurationStore": {
//     "provider": "azureKeyVault"
//   }
// }
```

## Relationships

### Depends On

*   `Microsoft.Extensions.Configuration.IConfigurationRoot`: Represents a configuration object that can be read from.
*   `Microsoft.Extensions.Configuration.ConfigurationSection`: Represents a section of configuration values.

### Used By

*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Likely uses these helpers to determine connection types.
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: May use these helpers to configure processing based on connection types.

### See Also

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Another helper class, potentially for version-related configurations.