# DeleteItemMessage

**Purpose**: Represents a message containing information required to delete a resource from a target API.
**Architectural Role**: Model
**Design Patterns**: None recognized.
**Key Responsibilities**:
*   Holds the necessary identifiers and URL for a resource deletion operation.
*   Facilitates the communication of deletion requests between different components of the API publisher.

## TECHNICAL DETAILS

### Dependencies

This class is a simple data carrier and has no external runtime dependencies.

## API REFERENCE

### Property Summary

| Property    | Type   | Description                                                                                                   |
|-------------|--------|---------------------------------------------------------------------------------------------------------------|
| `ResourceUrl` | `string` | Gets or sets the relative URL for the resource to be deleted.                                                 |
| `Id`        | `string` | Gets or sets the target API's resource identifier for the resource to be deleted.                             |
| `SourceId`  | `string` | Gets or sets the source API's resource identifier for the resource that was deleted (primarily for correlating activity in log messages). |

## METHOD DOCUMENTATION

There are no public methods on this class. All functionality is accessed via its public properties.

## USAGE EXAMPLES

### Creating a DeleteItemMessage

```csharp
var deleteMessage = new DeleteItemMessage
{
    ResourceUrl = "/ed-fi/students",
    Id = "a1b2c3d4-e5f6-7890-1234-567890abcdef",
    SourceId = "source-student-id-98765"
};
```

### Using DeleteItemMessage in a Processing Pipeline

A message queue or processing service might consume `DeleteItemMessage` instances:

```csharp
// Assume 'messageQueue' is an instance of a message queue producer/consumer
// Assume 'apiPublisherService' is a service responsible for interacting with the target API

public void ProcessDeletion(DeleteItemMessage message)
{
    // Log the intent to delete
    _logger.LogInformation($"Attempting to delete resource at {message.ResourceUrl} with Target ID: {message.Id} (Source ID: {message.SourceId})");

    try
    {
        apiPublisherService.DeleteResource(message.ResourceUrl, message.Id);
        _logger.LogInformation($"Successfully deleted resource with Target ID: {message.Id}");
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, $"Failed to delete resource with Target ID: {message.Id}. Error: {ex.Message}");
        // Potentially re-queue the message or handle the error appropriately
    }
}
```

## RELATIONSHIPS

### Depends On

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`
*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`

### Used By

*   This class is typically used by components responsible for orchestrating API operations, such as message queue consumers or API synchronization services.

### See Also

*   `[DeleteItemMessageProcessor](docs\src\EdFi.Tools.ApiPublisher.Connections.Api\Processing\Target\DeleteItemMessageProcessor.md)` (Hypothetical processor that would consume this message)