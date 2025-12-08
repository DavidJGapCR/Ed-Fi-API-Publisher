# ResourceJsonMessage

## CLASS OVERVIEW

**Purpose**: Represents a base message structure for JSON data associated with an API resource, intended for storage or processing.
**Architectural Role**: Model
**Design Patterns**: None explicitly, but serves as a base class for specific message types.
**Key Responsibilities**:
*   Define a common structure for resource-related JSON messages.
*   Hold the relative URL of the resource.
*   Store the JSON payload for the resource.

## TECHNICAL DETAILS

### Dependencies

This class does not have direct external dependencies beyond the .NET base class library.

## API REFERENCE

### Property Summary

| Property     | Type   | Description                                           |
|--------------|--------|-------------------------------------------------------|
| `ResourceUrl`| `string` | Gets or sets the relative URL for the resource.       |
| `Json`       | `string` | Gets or sets the JSON to be stored in the database. |

## METHOD DOCUMENTATION

### `ResourceJsonMessage` Constructor
<!-- METHOD: ResourceJsonMessage -->

**Purpose**: Initializes a new instance of the `ResourceJsonMessage` class.

**Parameters**:
None

**Returns**: `void` - This is a constructor.

**Example**:
```csharp
var message = new UpsertsJsonMessage();
```

**Notes**:
This is an abstract class, so direct instantiation is not possible. Derived classes will implicitly call this constructor.

<!-- END_METHOD: ResourceJsonMessage -->

### `KeyChangesJsonMessage` Constructor
<!-- METHOD: KeyChangesJsonMessage -->

**Purpose**: Initializes a new instance of the `KeyChangesJsonMessage` class.

**Parameters**:
None

**Returns**: `void` - This is a constructor.

**Example**:
```csharp
var message = new KeyChangesJsonMessage();
```

**Notes**:
Inherits from `ResourceJsonMessage`.

<!-- END_METHOD: KeyChangesJsonMessage -->

### `UpsertsJsonMessage` Constructor
<!-- METHOD: UpsertsJsonMessage -->

**Purpose**: Initializes a new instance of the `UpsertsJsonMessage` class.

**Parameters**:
None

**Returns**: `void` - This is a constructor.

**Example**:
```csharp
var message = new UpsertsJsonMessage();
```

**Notes**:
Inherits from `ResourceJsonMessage`.

<!-- END_METHOD: UpsertsJsonMessage -->

### `DeletesJsonMessage` Constructor
<!-- METHOD: DeletesJsonMessage -->

**Purpose**: Initializes a new instance of the `DeletesJsonMessage` class.

**Parameters**:
None

**Returns**: `void` - This is a constructor.

**Example**:
```csharp
var message = new DeletesJsonMessage();
```

**Notes**:
Inherits from `ResourceJsonMessage`.

<!-- END_METHOD: DeletesJsonMessage -->

## USAGE EXAMPLES

### Basic Message Creation

This example demonstrates how to create and populate instances of the derived message classes.

```csharp
// Create a message for key changes
var keyChangesMessage = new KeyChangesJsonMessage
{
    ResourceUrl = "/students",
    Json = "[{\"id\": \"123\", \"changeType\": \"Added\"}]"
};

// Create a message for upserts
var upsertsMessage = new UpsertsJsonMessage
{
    ResourceUrl = "/schools",
    Json = "[{\"id\": \"456\", \"name\": \"Central High\"}]"
};

// Create a message for deletes
var deletesMessage = new DeletesJsonMessage
{
    ResourceUrl = "/courses",
    Json = "[\"ABC-101\", \"XYZ-202\"]"
};

// Accessing properties
Console.WriteLine($"Key Changes URL: {keyChangesMessage.ResourceUrl}");
Console.WriteLine($"Upserts JSON: {upsertsMessage.Json}");
```

## RELATIONSHIPS

### Depends On
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)` - Used for versioning information within the API publisher.
*   `[Connections](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConnectionConfiguration.md)` - Represents connection configurations for various endpoints.

### Used By
*   This class is intended to be used by components that process or store API data, such as database writers or message queues. Specific classes are not detailed in the provided context.

### See Also
*   `ResourceJsonMessage` serves as a base for specific message types like `KeyChangesJsonMessage`, `UpsertsJsonMessage`, and `DeletesJsonMessage`, indicating a common data structure for different types of resource operations.