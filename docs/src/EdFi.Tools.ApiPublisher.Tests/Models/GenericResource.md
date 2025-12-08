# GenericResource<TKey> Class

## CLASS OVERVIEW

**Purpose**: Represents a generic resource structure with a key type, typically used for data serialization and deserialization in API interactions.
**Architectural Role**: Model
**Design Patterns**: None explicitly recognizable.
**Key Responsibilities**:
*   Define a common structure for resources that include an ID, a reference to another entity (of a generic key type), and specific vehicle-related properties.
*   Facilitate data mapping between C# objects and JSON payloads.

## TECHNICAL DETAILS

### Dependencies

This class has no significant external dependencies beyond the `Newtonsoft.Json` library for JSON serialization attributes.

### Configuration

This class is not directly configurable. Its behavior is determined by the generic type `TKey` provided at instantiation.

### Error Handling

No specific error handling is implemented within this class itself. Errors would typically be handled by the calling code or the serialization/deserialization framework.

### Performance Considerations

As a simple data model, performance considerations are minimal. Serialization and deserialization performance will depend on the underlying JSON library and the complexity of the `TKey` type.

### Thread Safety

This class is not inherently thread-safe. As a plain data object (POCO), its instances should be managed by the calling code to ensure thread safety if accessed concurrently.

## API REFERENCE

### Property Summary

| Property Name     | Type | Description                                                                 |
|-------------------|------|-----------------------------------------------------------------------------|
| `Id`              | `string` | Gets or sets the unique identifier for the resource.                        |
| `SomeReference`   | `TKey` | Gets or sets a reference to another entity, parameterized by the key type. |
| `VehicleYear`     | `int`  | Gets or sets the manufacturing year of the vehicle.                         |
| `VehicleManufacturer` | `string` | Gets or sets the manufacturer of the vehicle.                           |

## METHOD DOCUMENTATION

This class has no public methods.

## USAGE EXAMPLES

### Basic Instantiation and Usage

This example demonstrates how to create an instance of `GenericResource` with a specific key type (e.g., `int`) and populate its properties.

```csharp
// Assuming TKey is int for this example
var myResource = new GenericResource<int>
{
    Id = "resource-123",
    SomeReference = 456, // An integer ID for the reference
    VehicleYear = 2023,
    VehicleManufacturer = "ExampleMotors"
};

Console.WriteLine($"Resource ID: {myResource.Id}");
Console.WriteLine($"Reference ID: {myResource.SomeReference}");
Console.WriteLine($"Vehicle: {myResource.VehicleYear} {myResource.VehicleManufacturer}");
```

### JSON Serialization Example

This example shows how `GenericResource` can be serialized into JSON format using `Newtonsoft.Json`.

```csharp
using Newtonsoft.Json;

// Assuming TKey is int for this example
var myResource = new GenericResource<int>
{
    Id = "resource-789",
    SomeReference = 1011,
    VehicleYear = 2024,
    VehicleManufacturer = "InnovateAuto"
};

var jsonOutput = JsonConvert.SerializeObject(myResource, Formatting.Indented);

Console.WriteLine("Serialized JSON:");
Console.WriteLine(jsonOutput);
```

**Expected JSON Output:**

```json
{
  "id": "resource-789",
  "someReference": 1011,
  "vehicleYear": 2024,
  "vehicleManufacturer": "InnovateAuto"
}
```

## RELATIONSHIPS

### Depends On

*   `[Newtonsoft.Json](https://www.newtonsoft.com/json)`: Used for JSON serialization attributes (`[JsonProperty]`).

### Used By

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`

### See Also

*   `[EdFi.Tools.ApiPublisher.Tests.Models.GenericResource<TKey>](docs\src\EdFi.Tools.ApiPublisher.Tests\Models\GenericResource.cs)`