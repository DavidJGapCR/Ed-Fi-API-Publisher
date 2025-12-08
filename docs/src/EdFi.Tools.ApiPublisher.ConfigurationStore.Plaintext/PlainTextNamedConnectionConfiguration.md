# PlainTextNamedConnectionConfiguration

**Purpose**: Represents the structure for storing named API connection configurations in a plain text format.
**Architectural Role**: Configuration Model
**Design Patterns**: None explicitly recognizable.
**Key Responsibilities**:
*   Defines the schema for a collection of named API connections.
*   Serves as a data transfer object for deserializing connection configurations from plain text sources.

## TECHNICAL DETAILS

### Dependencies

This class has no direct external dependencies beyond the .NET framework itself. Its structure is designed to be serialized and deserialized, typically by a configuration loading mechanism.

### Configuration

This class is intended to be serialized from and deserialized to a plain text format (e.g., JSON, YAML). The `Connections` property will hold an array of `ApiConnectionDetails` objects, each representing a distinct API connection configuration.

## API REFERENCE

### Property Summary

| Property Name | Type | Description |
|---|---|---|
| `Connections` | `ApiConnectionDetails[]` | An array of API connection configurations. |

## CLASS DOCUMENTATION

### `PlainTextNamedConnectionConfiguration`
<!-- CLASS: PlainTextNamedConnectionConfiguration -->

This class models the structure for a plain text configuration file that holds multiple named API connection configurations. It is designed to be deserialized from a file format such as JSON or YAML.

#### Properties

##### `Connections`
<!-- PROPERTY: Connections -->
An array of `ApiConnectionDetails` objects. Each object in this array represents a single named API connection that can be used by the API Publisher.

**Type**: `ApiConnectionDetails[]`

**Notes**:
*   This property is expected to be populated by a deserialization process from a configuration source.
*   The order of connections in the array may or may not be significant depending on how it's consumed.

<!-- END_CLASS: PlainTextNamedConnectionConfiguration -->

## USAGE EXAMPLES

A typical use case for `PlainTextNamedConnectionConfiguration` would be during the initialization of the API Publisher, where it reads connection details from a configuration file.

```csharp
// Assume 'configurationJson' is a string containing JSON like:
// {
//   "Connections": [
//     {
//       "Name": "ProductionApi",
//       "Url": "https://api.example.com/v1",
//       "Key": "prod-key",
//       "Secret": "prod-secret"
//     },
//     {
//       "Name": "StagingApi",
//       "Url": "https://staging-api.example.com/v1",
//       "Key": "staging-key",
//       "Secret": "staging-secret"
//     }
//   ]
// }

// Using a JSON deserializer (e.g., from System.Text.Json or Newtonsoft.Json)
var configuration = System.Text.Json.JsonSerializer.Deserialize<PlainTextNamedConnectionConfiguration>(configurationJson);

if (configuration?.Connections != null)
{
    foreach (var connection in configuration.Connections)
    {
        Console.WriteLine($"Loaded connection: {connection.Name} to {connection.Url}");
        // Further processing to use these connections
    }
}
```

## RELATIONSHIPS

### Depends On

*   `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: This class uses `ApiConnectionDetails` to define the structure of individual API connection configurations within the array.

### Used By

*   `[ConnectionConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Likely used by `ConnectionConfiguration` to load and manage named connections from a plain text source.

### See Also

*   `[ApiConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Configuration\ApiConnectionDetails.md)`: Provides the detailed configuration for a single API connection.