# GuidConverter

**Purpose**: A custom JSON converter for serializing `Guid` values to a specific string format.
**Architectural Role**: Serialization Helper
**Design Patterns**: Custom `JsonConverter`
**Key Responsibilities**:
*   Serializes `Guid` objects into a compact string representation.
*   Configures Newtonsoft.Json to use this custom serialization logic.

## TECHNICAL DETAILS

### Dependencies

This class relies on the `Newtonsoft.Json` library for its core functionality as a `JsonConverter`.

## API REFERENCE

### Method Summary

| Method | Description |
|---|---|
| `CanConvert(Type objectType)` | Determines whether this converter can convert the given type. |
| `ReadJson(JsonReader reader, Type objectType, object existingValue, JsonSerializer serializer)` | Reads a JSON token and converts it into a .NET object. (Not implemented) |
| `WriteJson(JsonWriter writer, object value, JsonSerializer serializer)` | Writes the JSON representation of a .NET object. |

### Property Summary

| Property | Type | Description |
|---|---|---|
| `CanRead` | `bool` | Gets a value indicating whether this converter can read JSON. |

## METHOD DOCUMENTATION

### `CanConvert(Type objectType)`
<!-- METHOD: CanConvert -->

**Purpose**: Determines if this converter can handle the specified object type.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `objectType` | `Type` | The type of the object to check for conversion capability. |

**Returns**: `bool` - `true` if the converter can handle `Guid` types, `false` otherwise.

**Example**:
```csharp
var converter = new GuidConverter();
bool canConvertGuid = converter.CanConvert(typeof(Guid)); // true
bool canConvertString = converter.CanConvert(typeof(string)); // false
```

**Notes**:
- This method specifically checks if the `objectType` is `System.Guid`.

<!-- END_METHOD: CanConvert -->

### `ReadJson(JsonReader reader, Type objectType, object existingValue, JsonSerializer serializer)`
<!-- METHOD: ReadJson -->

**Purpose**: Reads a JSON token and converts it into a .NET object. This method is intentionally not implemented.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `reader` | `JsonReader` | The `JsonReader` to read from. |
| `objectType` | `Type` | The type of the object to convert to. |
| `existingValue` | `object` | The existing value to reuse. |
| `serializer` | `JsonSerializer` | The `JsonSerializer` to use. |

**Returns**: `object` - The deserialized object.

**Throws**:
- `NotImplementedException`: This exception is always thrown as the method is not intended for use.

**Example**:
```csharp
// This method should not be called due to CanRead being false.
try
{
    // Attempting to read JSON would result in an exception.
    // var guid = converter.ReadJson(reader, typeof(Guid), null, serializer);
}
catch (NotImplementedException ex)
{
    Console.WriteLine($"Caught expected exception: {ex.Message}");
}
```

**Notes**:
- The `CanRead` property is set to `false`, which prevents Newtonsoft.Json from ever calling this method.
- The `NotImplementedException` serves as a safeguard and explicit indicator that deserialization is not supported by this converter.

<!-- END_METHOD: ReadJson -->

### `WriteJson(JsonWriter writer, object value, JsonSerializer serializer)`
<!-- METHOD: WriteJson -->

**Purpose**: Serializes a `Guid` object into a JSON string using the "N" format (32 hexadecimal digits without hyphens).

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `writer` | `JsonWriter` | The `JsonWriter` to write the JSON string to. |
| `value` | `object` | The `Guid` object to serialize. |
| `serializer` | `JsonSerializer` | The `JsonSerializer` instance. |

**Returns**: `void`

**Throws**:
- `InvalidCastException`: If the provided `value` is not a `Guid`.

**Example**:
```csharp
var guid = Guid.NewGuid();
var stringBuilder = new System.Text.StringBuilder();
using (var stringWriter = new System.IO.StringWriter(stringBuilder))
using (var jsonWriter = new JsonWriter(stringWriter))
{
    var serializer = new JsonSerializer();
    var converter = new GuidConverter();
    converter.WriteJson(jsonWriter, guid, serializer);
}
Console.WriteLine($"Serialized Guid: {stringBuilder.ToString()}");
// Example Output: Serialized Guid: "a1b2c3d4e5f678901234567890abcdef"
```

**Notes**:
- The `Guid` is converted to its string representation using the "N" format specifier, which results in a 32-character hexadecimal string without hyphens.
- This format is often used for compact storage or transmission of GUIDs.

<!-- END_METHOD: WriteJson -->

### `CanRead`
**Purpose**: Gets a value indicating whether this converter can read JSON.
**Type**: `bool`
**Description**: Returns `false`, indicating that this converter is designed solely for writing (serializing) `Guid` values and does not support reading (deserializing) them.

## USAGE EXAMPLES

To use `GuidConverter`, you typically register it with a `JsonSerializerSettings` object.

```csharp
using Newtonsoft.Json;
using System;
using EdFi.Tools.ApiPublisher.Tests.Serialization; // Assuming GuidConverter is in this namespace

// Create a Guid object
var myGuid = Guid.NewGuid();

// Configure JsonSerializerSettings to use the custom converter
var settings = new JsonSerializerSettings
{
    Converters = { new GuidConverter() },
    Formatting = Formatting.Indented // For pretty printing the output
};

// Serialize an object containing a Guid
var dataObject = new { Id = myGuid, Name = "Example Item" };
var jsonOutput = JsonConvert.SerializeObject(dataObject, settings);

Console.WriteLine("Serialized JSON:");
Console.WriteLine(jsonOutput);

// Example Output:
// Serialized JSON:
// {
//   "Id": "a1b2c3d4e5f678901234567890abcdef", // The Guid is serialized in "N" format
//   "Name": "Example Item"
// }
```

## RELATIONSHIPS

### Depends On
- `Newtonsoft.Json.JsonConverter`: Base class for custom JSON converters.
- `Newtonsoft.Json.JsonWriter`: Used for writing JSON tokens during serialization.
- `Newtonsoft.Json.JsonSerializer`: Used to manage the serialization process.
- `System.Guid`: The type being converted.
- `System.Type`: Used in the `CanConvert` method.
- `System.NotImplementedException`: Used to indicate unsupported functionality.

### Used By
- This converter is typically used by registering it with `Newtonsoft.Json.JsonSerializerSettings` when serializing objects that contain `Guid` properties.

### See Also
- `[JsonConverter](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_JsonConverter.htm)` (Newtonsoft.Json Documentation)