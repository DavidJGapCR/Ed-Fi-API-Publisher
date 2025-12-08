# ConnectionConfiguration

## CLASS OVERVIEW

**Purpose**: Defines the structure for configuring source and target API connection details.
**Architectural Role**: Configuration Model
**Design Patterns**: None explicitly identifiable.
**Key Responsibilities**:
*   Represents the top-level configuration for API connections.
*   Aggregates source and target connection configurations.
*   Provides a structured way to define API endpoints, keys, and secrets.

## TECHNICAL DETAILS

### Configuration

This class is designed to be deserialized from a configuration source, likely a JSON or XML file, to define the connection parameters for the Ed-Fi API Publisher.

### Dependencies

This class depends on `NamedConnectionDetailsBase` and `NamedConnectionDetailsConfiguration` to define the specific details of each connection.

## API REFERENCE

### Property Summary

| Property Name | Type | Description |
|---|---|---|
| `Connections` | `Connections` | Contains the source and target connection configurations. |

## CLASS DOCUMENTATION

### `ConnectionConfiguration`
<!-- CLASS: ConnectionConfiguration -->

This class serves as the root configuration object for defining API connection parameters. It encapsulates the `Connections` object, which in turn holds the details for both the source and target API endpoints.

**Example**:

```csharp
var connectionConfig = new ConnectionConfiguration
{
    Connections = new Connections
    {
        Source = new NamedConnectionDetailsConfiguration
        {
            Url = "https://source.edfi.org/api/v5",
            Key = "source-api-key",
            Secret = "source-api-secret"
        },
        Target = new NamedConnectionDetailsConfiguration
        {
            Url = "https://target.edfi.org/api/v5",
            Key = "target-api-key",
            Secret = "target-api-secret"
        }
    }
};
```

<!-- END_CLASS: ConnectionConfiguration -->

### `Connections`
<!-- CLASS: Connections -->

This class groups the connection details for both the source and target APIs. It acts as a container for two `NamedConnectionDetailsConfiguration` objects.

**Example**:

```csharp
var connections = new Connections
{
    Source = new NamedConnectionDetailsConfiguration
    {
        Url = "https://source.edfi.org/api/v5",
        Key = "source-api-key",
        Secret = "source-api-secret"
    },
    Target = new NamedConnectionDetailsConfiguration
    {
        Url = "https://target.edfi.org/api/v5",
        Key = "target-api-key",
        Secret = "target-api-secret"
    }
};
```

<!-- END_CLASS: Connections -->

### `NamedConnectionDetailsConfiguration`
<!-- CLASS: NamedConnectionDetailsConfiguration -->

Represents the configuration details for a single named API connection, including its URL, API key, and secret. This class inherits from `NamedConnectionDetailsBase` and overrides the `IsFullyDefined` method to ensure all required properties are present.

**Key Responsibilities**:
*   Stores the URL of the API endpoint.
*   Stores the API Key for authentication.
*   Stores the API Secret for authentication.
*   Provides a method to check if all necessary connection details are provided.

**Example**:

```csharp
var sourceConnection = new NamedConnectionDetailsConfiguration
{
    Url = "https://source.edfi.org/api/v5",
    Key = "source-api-key",
    Secret = "source-api-secret"
};

if (sourceConnection.IsFullyDefined())
{
    Console.WriteLine("Source connection is fully configured.");
}
```

#### `IsFullyDefined()`
<!-- METHOD: IsFullyDefined -->

**Purpose**: Checks if all required connection properties (Url, Key, Secret) have been set.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| None | | This method does not take any parameters. |

**Returns**: `bool` - `true` if Url, Key, and Secret are all non-null; otherwise, `false`.

**Throws**:
- None

**Example**:

```csharp
var connection = new NamedConnectionDetailsConfiguration
{
    Url = "https://example.com/api",
    Key = "mykey",
    Secret = "mysecret"
};

bool isComplete = connection.IsFullyDefined(); // isComplete will be true

var incompleteConnection = new NamedConnectionDetailsConfiguration
{
    Url = "https://example.com/api"
};

bool isIncomplete = incompleteConnection.IsFullyDefined(); // isIncomplete will be false
```

**Notes**:
*   This method is crucial for validating that a connection can be successfully established before attempting to use it.

<!-- END_METHOD: IsFullyDefined -->

## USAGE EXAMPLES

### Basic Configuration Loading

This example demonstrates how `ConnectionConfiguration` might be populated from a configuration file (e.g., `appsettings.json`) and then accessed.

```csharp
// Assume this configuration is loaded from a JSON file
var jsonConfig = @"{
  'Connections': {
    'Source': {
      'Url': 'https://source.edfi.org/api/v5',
      'Key': 'source-api-key',
      'Secret': 'source-api-secret'
    },
    'Target': {
      'Url': 'https://target.edfi.org/api/v5',
      'Key': 'target-api-key',
      'Secret': 'target-api-secret'
    }
  }
}";

// In a real application, you would use a configuration provider like System.Text.Json or Newtonsoft.Json
// For demonstration purposes, we'll manually create the object:
var connectionConfiguration = new ConnectionConfiguration
{
    Connections = new Connections
    {
        Source = new NamedConnectionDetailsConfiguration
        {
            Url = "https://source.edfi.org/api/v5",
            Key = "source-api-key",
            Secret = "source-api-secret"
        },
        Target = new NamedConnectionDetailsConfiguration
        {
            Url = "https://target.edfi.org/api/v5",
            Key = "target-api-key",
            Secret = "target-api-secret"
        }
    }
};

if (connectionConfiguration.Connections != null)
{
    if (connectionConfiguration.Connections.Source.IsFullyDefined())
    {
        Console.WriteLine($"Source API configured at: {connectionConfiguration.Connections.Source.Url}");
    }
    else
    {
        Console.WriteLine("Source API connection is not fully configured.");
    }

    if (connectionConfiguration.Connections.Target.IsFullyDefined())
    {
        Console.WriteLine($"Target API configured at: {connectionConfiguration.Connections.Target.Url}");
    }
    else
    {
        Console.WriteLine("Target API connection is not fully configured.");
    }
}
```

## RELATIONSHIPS

### Depends On

*   [`NamedConnectionDetailsBase`](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\NamedConnectionDetailsBase.md): Base class providing common properties and abstract methods for connection details.
*   [`NamedConnectionDetailsConfiguration`](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\NamedConnectionDetailsConfiguration.md): Concrete implementation of connection details, inheriting from `NamedConnectionDetailsBase`.

### Used By

*   (This information is not available from the provided code snippet. It would typically be found by analyzing other classes that instantiate or reference `ConnectionConfiguration`.)

### See Also

*   [`NamedConnectionDetailsBase`](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\NamedConnectionDetailsBase.md): For understanding the base structure of connection configurations.