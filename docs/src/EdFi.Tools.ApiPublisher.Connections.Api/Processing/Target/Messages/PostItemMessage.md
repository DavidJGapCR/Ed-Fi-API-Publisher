# PostItemMessage

## OVERVIEW

**Purpose**: Represents a message containing an item to be posted to an API endpoint, along with associated metadata for processing.
**Architectural Role**: Data Transfer Object (DTO) / Message Payload
**Design Patterns**: None explicitly recognizable.
**Key Responsibilities**:
*   Encapsulate the target resource URL for the API post operation.
*   Hold the JSON payload of the item to be posted.
*   Provide a mechanism to handle authorization failures during the post operation.

## TECHNICAL DETAILS

### DEPENDENCIES

*   **Newtonsoft.Json.Linq.JObject**: Used to represent the JSON payload of the item being posted. This allows for flexible handling of arbitrary JSON structures.

### ERROR HANDLING

The `PostAuthorizationFailureRetry` property provides a callback mechanism to handle specific error scenarios, particularly authorization failures, allowing for custom retry logic.

## API REFERENCE

### PROPERTY SUMMARY

| Property Name | Type | Description |
|---|---|---|
| `ResourceUrl` | `string` | The URL of the resource to which the item will be posted. |
| `Item` | `JObject` | The JSON representation of the item to be posted. |
| `PostAuthorizationFailureRetry` | `Action<object>` | A delegate that will be invoked if an authorization failure occurs during the post operation. It receives the error object as a parameter. |

## METHOD DOCUMENTATION

There are no public methods defined in this class. All functionality is exposed through its public properties.

## USAGE EXAMPLES

### BASIC INSTANTIATION AND USAGE

This example demonstrates how to create a `PostItemMessage` and populate its properties.

```csharp
using EdFi.Tools.ApiPublisher.Connections.Api.Processing.Target.Messages;
using Newtonsoft.Json.Linq;
using System;

// Create a JObject representing the item to be posted
var itemData = new JObject
{
    { "schoolId", 123456 },
    { "studentUniqueId", "abc-789" },
    { "firstName", "Jane" },
    { "lastName", "Doe" }
};

// Define a callback for authorization failure
Action<object> handleAuthFailure = (error) =>
{
    Console.WriteLine($"Authorization failed: {error}");
    // Implement retry logic here if necessary
};

// Create the PostItemMessage
var postMessage = new PostItemMessage
{
    ResourceUrl = "/api/v3/ed-fi/students",
    Item = itemData,
    PostAuthorizationFailureRetry = handleAuthFailure
};

// In a real scenario, this message would be passed to a processing component.
// For demonstration, we'll just show its contents.
Console.WriteLine($"Resource URL: {postMessage.ResourceUrl}");
Console.WriteLine($"Item Payload: {postMessage.Item.ToString()}");
if (postMessage.PostAuthorizationFailureRetry != null)
{
    Console.WriteLine("Authorization failure handler is set.");
}
```

## RELATIONSHIPS

### DEPENDS ON

*   `Newtonsoft.Json.Linq.JObject`: Used for representing the item payload as a JSON object.

### USED BY

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses `PostItemMessage` to queue items for processing and posting to the target API.

### SEE ALSO

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`
*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)`