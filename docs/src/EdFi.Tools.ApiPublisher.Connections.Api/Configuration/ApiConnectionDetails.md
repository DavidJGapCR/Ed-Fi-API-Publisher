# ApiConnectionDetails Class

**Purpose**: Represents the connection details required to interact with an Ed-Fi API endpoint, serving as both a source and target for data synchronization.

**Architectural Role**: Configuration Model

**Design Patterns**: None explicitly, but follows the principle of a data transfer object (DTO) for configuration.

**Key Responsibilities**:
*   Stores API endpoint URL, authentication credentials, and other connection-specific parameters.
*   Provides methods to validate the completeness of connection details.
*   Indicates whether the connection details require further resolution (e.g., fetching tokens).

## TECHNICAL DETAILS

### Dependencies

This class inherits from `SourceConnectionDetailsBase` and implements `ISourceConnectionDetails` and `ITargetConnectionDetails`, indicating its role in both providing data to and receiving data from an API.

### Configuration

The properties of this class are intended to be populated from configuration sources (e.g., configuration files, environment variables) to define how the API Publisher connects to an Ed-Fi API.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `IsFullyDefined()` | Checks if all essential connection details (URL, Key, Secret) are provided. |
| `MissingConfigurationValues()` | Returns an enumerable of strings representing the names of any missing essential configuration values. |
| `NeedsResolution()` | Determines if the connection details require further processing or resolution, typically when not fully defined but a name is present. |
| `IsOdsAuthService` | Property that indicates whether the connection uses the ODS authentication service (i.e., `AuthUrl` is not specified). |

### Property Summary

| Property | Type | Description |
|---|---|---|
| `Url` | `string` | The base URL of the Ed-Fi API endpoint. |
| `AuthUrl` | `string` | The URL for the OAuth authentication endpoint. If null or empty, it implies the ODS authentication service is used. |
| `Key` | `string` | The API key for authentication. |
| `Secret` | `string` | The API secret for authentication. |
| `Scope` | `string` | The OAuth scope required for the API request. |
| `SchoolYear` | `int?` | The specific school year to target for the API connection. Optional. |
| `TreatForbiddenPostAsWarning` | `bool?` | A flag to determine if HTTP 403 Forbidden responses during POST operations should be treated as warnings instead of errors. Optional. |
| `ProfileName` | `string` | The name of the Ed-Fi API profile to use. |

## METHOD DOCUMENTATION

### `IsFullyDefined()`
<!-- METHOD: IsFullyDefined -->

**Purpose**: Checks if the essential connection parameters required to establish a basic API connection are present.

**Parameters**:
None

**Returns**: `bool` - `true` if `Url`, `Key`, and `Secret` are all non-null; otherwise, `false`.

**Example**:
```csharp
var connectionDetails = new ApiConnectionDetails
{
    Url = "https://api.example.com",
    Key = "my-key",
    Secret = "my-secret"
};

bool isDefined = connectionDetails.IsFullyDefined(); // isDefined will be true
```

**Notes**:
This method is crucial for determining if a connection can be immediately used or if it requires further configuration or resolution.

<!-- END_METHOD: IsFullyDefined -->

### `MissingConfigurationValues()`
<!-- METHOD: MissingConfigurationValues -->

**Purpose**: Identifies and lists the names of any essential configuration values that are not provided.

**Parameters**:
None

**Returns**: `IEnumerable<string>` - An enumerable collection of strings, where each string is the name of a missing required configuration value (e.g., "Url", "Key", "Secret").

**Example**:
```csharp
var connectionDetails = new ApiConnectionDetails
{
    Url = "https://api.example.com",
    // Key and Secret are missing
};

IEnumerable<string> missing = connectionDetails.MissingConfigurationValues();
// missing will contain "Key" and "Secret"
```

**Notes**:
This method is useful for providing specific feedback to users about what configuration is incomplete.

<!-- END_METHOD: MissingConfigurationValues -->

### `NeedsResolution()`
<!-- METHOD: NeedsResolution -->

**Purpose**: Determines if the connection details require further processing or resolution, typically when a connection name is provided but essential details are missing.

**Parameters**:
None

**Returns**: `bool` - `true` if the connection is not fully defined but has a `Name` property set, indicating it might be resolvable from other sources; otherwise, `false`.

**Example**:
```csharp
var connectionDetails = new ApiConnectionDetails
{
    Name = "MyApiConnection", // Name is present
    // Url, Key, Secret are missing
};

bool requiresResolution = connectionDetails.NeedsResolution(); // requiresResolution will be true
```

**Notes**:
This method is often used in scenarios where connection details might be partially defined and need to be looked up or dynamically generated.

<!-- END_METHOD: NeedsResolution -->

### `IsOdsAuthService`
<!-- PROPERTY: IsOdsAuthService -->

**Purpose**: Indicates whether the connection is configured to use the Ed-Fi ODS authentication service.

**Returns**: `bool` - `true` if the `AuthUrl` property is null, empty, or whitespace, signifying the use of the default ODS authentication endpoint; otherwise, `false`.

**Example**:
```csharp
var connectionDetailsWithOdsAuth = new ApiConnectionDetails
{
    Url = "https://api.example.com",
    Key = "my-key",
    Secret = "my-secret",
    // AuthUrl is not set, implying ODS auth
};

bool usesOdsAuth = connectionDetailsWithOdsAuth.IsOdsAuthService; // usesOdsAuth will be true

var connectionDetailsWithCustomAuth = new ApiConnectionDetails
{
    Url = "https://api.example.com",
    AuthUrl = "https://auth.example.com/oauth/token", // Custom auth URL
    Key = "my-key",
    Secret = "my-secret"
};

bool usesCustomAuth = connectionDetailsWithCustomAuth.IsOdsAuthService; // usesCustomAuth will be false
```

**Notes**:
This property simplifies logic for handling different authentication flows.

## USAGE EXAMPLES

### Basic API Connection Configuration

This example shows how to instantiate and populate `ApiConnectionDetails` for a typical Ed-Fi API connection.

```csharp
var apiConnection = new ApiConnectionDetails
{
    Name = "EdFiProductionAPI",
    Url = "https://api.my-district.org/v3",
    AuthUrl = "https://auth.my-district.org/oauth/token", // Explicitly set AuthUrl
    Key = "your-api-key",
    Secret = "your-api-secret",
    Scope = "EdFi.ReadWrite.All",
    SchoolYear = 2023,
    TreatForbiddenPostAsWarning = true,
    ProfileName = "Minimal"
};

if (apiConnection.IsFullyDefined())
{
    Console.WriteLine($"API connection '{apiConnection.Name}' is fully defined.");
    // Proceed with using the connection details
}
else
{
    Console.WriteLine($"API connection '{apiConnection.Name}' is missing configuration: {string.Join(", ", apiConnection.MissingConfigurationValues())}");
}
```

### Configuring for ODS Authentication

This example demonstrates configuring `ApiConnectionDetails` where the `AuthUrl` is not explicitly provided, implying the use of the default ODS authentication endpoint.

```csharp
var odsApiConnection = new ApiConnectionDetails
{
    Name = "EdFiODS",
    Url = "https://ods.my-district.org/data/v3",
    // AuthUrl is intentionally omitted, assuming ODS default
    Key = "ods-api-key",
    Secret = "ods-api-secret",
    Scope = "openid",
    ProfileName = "Standard"
};

if (odsApiConnection.IsOdsAuthService)
{
    Console.WriteLine($"Connection '{odsApiConnection.Name}' is configured to use ODS authentication.");
}

if (odsApiConnection.IsFullyDefined())
{
    Console.WriteLine($"API connection '{odsApiConnection.Name}' is fully defined.");
}
else
{
    Console.WriteLine($"API connection '{odsApiConnection.Name}' is missing configuration: {string.Join(", ", odsApiConnection.MissingConfigurationValues())}");
}
```

## RELATIONSHIPS

### Depends On

*   `SourceConnectionDetailsBase`: Provides base functionality for source connection details.
*   `ISourceConnectionDetails`: Interface defining common properties and methods for source connection details.
*   `ITargetConnectionDetails`: Interface defining common properties and methods for target connection details.

### Used By

*   `[ConnectionConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Likely uses `ApiConnectionDetails` to manage a collection of API connection configurations.

### See Also

*   `[ISourceConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ISourceConnectionDetails.md)`
*   `[ITargetConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ITargetConnectionDetails.md)`
*   `[SourceConnectionDetailsBase](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\SourceConnectionDetailsBase.md)`