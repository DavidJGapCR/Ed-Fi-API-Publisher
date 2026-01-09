## File: GuidConverter.cs

### 1. OVERVIEW
- **Purpose**: A custom JSON converter for serializing GUIDs to a specific string format.
- **Architectural Role**: Serialization Helper
- **Key Responsibilities**:
    - Serializes `Guid` objects to their "N" format string representation.
    - Prevents deserialization by throwing `NotImplementedException`.
- **Design Patterns**: Custom `JsonConverter`

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Newtonsoft.Json`, `System`
- **Error Handling**: Explicitly throws `NotImplementedException` for `ReadJson` as deserialization is not supported.
- **Performance**: Serialization is efficient, converting GUID to a standard string format.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `CanRead` | Gets a value indicating whether this converter can deserialize JSON. |
| `WriteJson` | Serializes a GUID to a string. |
| `ReadJson` | Throws `NotImplementedException` as deserialization is not supported. |
| `CanConvert` | Determines if this converter can handle the specified type. |

### 4. MAIN METHODS
- **Signature**: `void WriteJson(JsonWriter writer, object value, JsonSerializer serializer)`
- **Purpose**: Writes the JSON representation of the object.
- **Key Parameters**:
    - `writer`: The `JsonWriter` to write to.
    - `value`: The object to serialize.
    - `serializer`: The `JsonSerializer` for this serialization.
- **Returns**: `void`

- **Signature**: `bool CanConvert(Type objectType)`
- **Purpose**: Determines if this converter can convert an object of the given type.
- **Key Parameters**:
    - `objectType`: The type to convert.
- **Returns**: `bool` indicating if the type is `Guid`.

### 5. RELATIONSHIPS
- **Depends On**: `Newtonsoft.Json`, `System`
- **Used By**: Unknown

## File: Iso8601UtcDateOnlyConverter.cs

### 1. OVERVIEW
- **Purpose**: A custom JSON converter for handling ISO8601 UTC date-only values, ensuring correct parsing and formatting.
- **Architectural Role**: Serialization Helper
- **Key Responsibilities**:
    - Parses date-only strings from JSON, rejecting values with time components.
    - Formats date-only values to ISO8601 UTC format during JSON serialization.
    - Enforces specific parsing behavior by requiring `DateParseHandling.None`.
- **Design Patterns**: Custom Converter

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Newtonsoft.Json`, `Newtonsoft.Json.Converters`, `System`, `System.Text.RegularExpressions`
- **Error Handling**: Throws `ApplicationException` if `DateParseHandling` is not `None`. Throws `FormatException` for invalid date strings or if a time portion is detected.
- **Performance**: Uses `RegexOptions.Compiled` for efficient regex matching.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `ReadJson` | Reads and deserializes a JSON value into a `DateTime` object, validating it's a date-only string. |
| `WriteJson` | Writes a `DateTime` object to JSON as a date-only string in ISO8601 UTC format. |

### 4. MAIN METHODS
- **Signature**: `object ReadJson(JsonReader reader, Type objectType, object existingValue, JsonSerializer serializer)`
- **Purpose**: Deserializes a JSON string into a date-only object, validating its format.
- **Key Parameters**:
    - `reader`: The `JsonReader` to read from.
    - `objectType`: The type of the object to deserialize to.
- **Returns**: The deserialized date-only object.

- **Signature**: `void WriteJson(JsonWriter writer, object value, JsonSerializer serializer)`
- **Purpose**: Serializes a date-only object into a JSON string with ISO8601 UTC format.
- **Key Parameters**:
    - `writer`: The `JsonWriter` to write to.
    - `value`: The object to serialize.
- **Returns**: None.

### 5. RELATIONSHIPS
- **Depends On**: `IsoDateTimeConverter`
- **Used By**: Unknown