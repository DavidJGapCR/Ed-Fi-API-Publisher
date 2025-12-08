# ChangeKeyMessage

**Purpose**: Represents a message containing information necessary to change the key of a resource in the target API.
**Architectural Role**: Model/Data Transfer Object (DTO)
**Design Patterns**: None explicitly recognized. This class serves as a simple data carrier.
**Key Responsibilities**:
*   Hold the relative URL of the resource to be updated.
*   Contain the new identifier (key) for the resource in the target API.
*   Store the complete resource body with the updated key, ready for a PUT operation.
*   Provide the original source API identifier for correlation purposes.

## TECHNICAL DETAILS

### Dependencies
This class does not have any direct external code dependencies. Its purpose is to encapsulate data for inter-component communication.

### Properties

| Property     | Type   | Description                                                                                                                                  |
|--------------|--------|----------------------------------------------------------------------------------------------------------------------------------------------|
| `ResourceUrl`| `string` | Gets or sets the relative URL for the resource whose key is to be changed.                                                                   |
| `Id`         | `string` | Gets or sets the target API's resource identifier for the resource whose key is to be changed.                                               |
| `Body`       | `string` | Gets or sets the target API's existing resource body with the new key values applied -- to be PUT against the target API.                    |
| `SourceId`   | `string` | Gets or sets the source API's resource identifier for the resource whose key was changed (primarily for correlating activity in log messages). |

## USAGE EXAMPLES

### Basic Instantiation and Usage
This example demonstrates how to create and populate a `ChangeKeyMessage` object.

```csharp
var changeKeyMessage = new ChangeKeyMessage
{
    ResourceUrl = "/ed-fi/students",
    Id = "a1b2c3d4-e5f6-7890-1234-567890abcdef",
    Body = @"{
        ""studentUniqueId"": ""99999"",
        ""firstName"": ""Jane"",
        ""lastSurname"": ""Doe""
    }",
    SourceId = "source-student-12345"
};

// The changeKeyMessage object can now be passed to a processing service.
```

## RELATIONSHIPS

### Depends On
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`
*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`

### Used By
This class is likely used by components responsible for processing resource updates and key changes within the Ed-Fi API Publisher. Specific classes are not detailed in the provided code snippet.

### See Also
*   `[ResourceMessage](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\Messages\ResourceMessage.md)`: A related message type for general resource operations.