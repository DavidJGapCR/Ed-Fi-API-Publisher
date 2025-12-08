# GetItemForKeyChangeMessage

**Purpose**: Represents a message used to request the retrieval of a resource on the target API based on its key values, specifically when a key change is detected.
**Architectural Role**: Model/Message
**Design Patterns**: None explicitly recognizable.
**Key Responsibilities**:
*   Carries information about a resource whose key needs to be updated on the target system.
*   Specifies the resource's relative URL and its existing and new natural key values.
*   Includes a source identifier and a cancellation token for controlling the processing flow.

## TECHNICAL DETAILS

### Dependencies

This class has a dependency on `Newtonsoft.Json.Linq.JToken` for representing key values in a flexible, JSON-based format, and `System.Threading.CancellationToken` for asynchronous operation control.

### Thread Safety

The class itself is a simple data carrier and is not inherently thread-safe. Its thread safety depends on how instances are managed and accessed by the calling code. If multiple threads access and modify the same `GetItemForKeyChangeMessage` instance concurrently, synchronization mechanisms will be required.

## API REFERENCE

### Property Summary

| Property Name     | Type        | Description                                                                                              |
|-------------------|-------------|----------------------------------------------------------------------------------------------------------|
| `ResourceUrl`     | `string`    | The relative URL for the resource whose key is to be changed.                                            |
| `ExistingKeyValues` | `JToken`    | The existing natural key values for the resource on the target whose key is to be changed.               |
| `NewKeyValues`    | `JToken`    | The new natural key values for the resource on the target whose key is to be changed.                    |
| `SourceId`        | `string`    | The source API's resource identifier for the resource whose key was changed. Captured for informational purposes. |
| `CancellationToken` | `CancellationToken` | Indicates whether key change processing should proceed.                                                  |

## METHOD DOCUMENTATION

There are no public methods defined in this class; it serves as a data container.

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to create and populate a `GetItemForKeyChangeMessage` instance.

```csharp
using EdFi.Tools.ApiPublisher.Connections.Api.Processing.Target.Messages;
using Newtonsoft.Json.Linq;
using System.Threading;

// ...

var existingKeys = JObject.Parse(@"{ ""educationOrganizationId"": 123 }");
var newKeys = JObject.Parse(@"{ ""educationOrganizationId"": 456 }");
var cancellationToken = new CancellationTokenSource().Token;

var message = new GetItemForKeyChangeMessage
{
    ResourceUrl = "/api/v3/ed-fi/educationOrganizations",
    ExistingKeyValues = existingKeys,
    NewKeyValues = newKeys,
    SourceId = "source-resource-id-12345",
    CancellationToken = cancellationToken
};

// This message would typically be sent to a processing queue or handler.
// For demonstration, we'll just log its contents.
Console.WriteLine($"Resource URL: {message.ResourceUrl}");
Console.WriteLine($"Existing Keys: {message.ExistingKeyValues}");
Console.WriteLine($"New Keys: {message.NewKeyValues}");
Console.WriteLine($"Source ID: {message.SourceId}");
Console.WriteLine($"Cancellation Requested: {message.CancellationToken.IsCancellationRequested}");
```

## RELATIONSHIPS

### Depends On

*   `Newtonsoft.Json.Linq.JToken`: Used to represent flexible natural key values in a JSON format.
*   `System.Threading.CancellationToken`: Used to signal cancellation requests for asynchronous operations.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely consumes this message to process key changes.

### See Also

*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`: Related to API connection configurations.
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Potentially related to versioning aspects of API resources.