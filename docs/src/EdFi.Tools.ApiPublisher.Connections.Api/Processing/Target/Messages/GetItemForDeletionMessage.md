# GetItemForDeletionMessage

## CLASS OVERVIEW

**Purpose**: Represents a message containing information required to retrieve a resource for deletion.
**Architectural Role**: Data Transfer Object (DTO) / Message Payload
**Design Patterns**: None explicitly recognizable. This class serves as a simple data carrier.
**Key Responsibilities**:
*   Hold the relative URL of the resource to be deleted.
*   Store the natural key values used to identify the resource on the target system.
*   Optionally store the source API's identifier for the deleted resource.
*   Provide a mechanism for cancellation of the deletion process.

## TECHNICAL DETAILS

### Dependencies

This class has a dependency on `CancellationToken` for asynchronous operations and `JToken` from Newtonsoft.Json for flexible representation of key values.

### Thread Safety

The class itself is not inherently thread-safe. It is a plain data object. Thread safety must be managed by the consumers of this message when it is being processed concurrently.

## API REFERENCE

### Property Summary

| Property Name | Type | Description |
|---|---|---|
| `ResourceUrl` | `string` | Gets or sets the relative URL for the resource to be deleted. |
| `KeyValues` | `JToken` | Gets or sets the natural key values for the resource to be deleted on the target. |
| `Id` | `string` | Gets or sets the source API's resource identifier for the resource that was deleted. |
| `CancellationToken` | `CancellationToken` | Gets or sets the cancellation token indicating whether delete processing should proceed. |

## METHOD DOCUMENTATION

There are no public methods defined in this class. All members are public properties.

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to create and populate a `GetItemForDeletionMessage`.

```csharp
using System.Threading;
using EdFi.Tools.ApiPublisher.Connections.Api.Processing.Target.Messages;
using Newtonsoft.Json.Linq;

// ...

var deletionMessage = new GetItemForDeletionMessage
{
    ResourceUrl = "/api/v3/ed-fi/students",
    KeyValues = JObject.Parse("{ \"studentUniqueId\": \"123456\", \"educationOrganizationId\": 123456 }"),
    Id = "a1b2c3d4-e5f6-7890-1234-567890abcdef",
    CancellationToken = CancellationToken.None // Or a specific CancellationToken
};

// This message would typically be passed to a processing component.
// For example:
// await deletionProcessor.ProcessMessageAsync(deletionMessage);
```

## RELATIONSHIPS

### Depends On

*   `CancellationToken`: Used to signal cancellation requests for asynchronous operations.
*   `JToken`: Represents a JSON token, used here to flexibly store natural key values which can be complex JSON objects.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this message to process deletions from a source API.

### See Also

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`
*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`