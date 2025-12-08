# Iso8601UtcDateOnlyConverter

**Purpose**: A custom JSON converter for Newtonsoft.Json that handles ISO8601 date-only strings, ensuring they are parsed and serialized correctly without time components.

**Architectural Role**: Serialization Helper

**Design Patterns**: Custom Converter (inherits from `IsoDateTimeConverter`)

**Key Responsibilities**:
*   Ensures that date-only strings in ISO8601 format are correctly deserialized.
*   Prevents deserialization of strings containing time components, treating them as invalid dates.
*   Serializes `DateTime` objects to a consistent "yyyy-MM-dd" format.

## TECHNICAL DETAILS

### Dependencies

This class relies on the `Newtonsoft.Json` library for its JSON serialization and deserialization capabilities. Specifically, it inherits from `IsoDateTimeConverter` and utilizes `JsonReader`, `JsonSerializer`, and `JsonWriter`.

### Configuration

This converter is designed to be used within the `JsonSerializerSettings` of Newtonsoft.Json. It requires `DateParseHandling` to be set to `DateParseHandling.None` to function correctly.

### Error Handling

The converter explicitly checks for the presence of time components (':' or AM/PM indicators) in the input string. If found, it throws a `FormatException`. It also catches `FormatException` during the base class deserialization and re-throws it with a more specific message indicating a "date" parsing error rather than a "DateTime" parsing error.

### Performance Considerations

The `_timePortionRegex` is compiled using `RegexOptions.Compiled` for improved performance on repeated use.

## API REFERENCE

### `ReadJson`
<!-- METHOD: ReadJson -->

**Purpose**: Deserializes a JSON value into an object, specifically handling ISO8601 date-only strings.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| reader | `JsonReader` | The `JsonReader` to read from. |
| objectType | `Type` | The `Type` of the object to deserialize. |
| existingValue | `object` | The existing value of the object. |
| serializer | `JsonSerializer` | The `JsonSerializer` to use. |

**Returns**: `object` - The deserialized date-only object.

**Throws**:
- `ApplicationException`: If `reader.DateParseHandling` is not `DateParseHandling.None`.
- `FormatException`: If the input string contains a time portion or cannot be parsed as a date.

**Example**:
```csharp
// Assuming this converter is registered in JsonSerializerSettings
var json = "\"2023-10-27\"";
var date = JsonConvert.DeserializeObject<DateTime>(json, settings);
```

**Notes**:
- This method enforces that `DateParseHandling` must be `DateParseHandling.None` to prevent conflicts with Newtonsoft.Json's default date parsing.
- It validates that the input string does not contain any time components.

<!-- END_METHOD: ReadJson -->

### `WriteJson`
<!-- METHOD: WriteJson -->

**Purpose**: Serializes an object into JSON format, ensuring date-only values are formatted as "yyyy-MM-dd".

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| writer | `JsonWriter` | The `JsonWriter` to write to. |
| value | `object` | The object to serialize. |
| serializer | `JsonSerializer` | The `JsonSerializer` to use. |

**Returns**: `void`

**Throws**:
- None explicitly documented for this method.

**Example**:
```csharp
// Assuming this converter is registered in JsonSerializerSettings
var date = new DateTime(2023, 10, 27);
var json = JsonConvert.SerializeObject(date, settings); // Output: "\"2023-10-27\""
```

**Notes**:
- Temporarily sets the `DateTimeFormat` to "yyyy-MM-dd" before calling the base `WriteJson` method and then restores the original format. This ensures consistent output without affecting input parsing logic.

<!-- END_METHOD: WriteJson -->

## USAGE EXAMPLES

### Basic Deserialization

To use `Iso8601UtcDateOnlyConverter` for deserializing date-only strings, you need to configure your `JsonSerializerSettings`:

```csharp
using Newtonsoft.Json;
using EdFi.Tools.ApiPublisher.Tests.Serialization; // Assuming this is the namespace

var settings = new JsonSerializerSettings
{
    DateParseHandling = DateParseHandling.None, // Crucial for this converter
    Converters = { new Iso8601UtcDateOnlyConverter() }
};

// Example JSON with a date-only string
var jsonString = "\"2023-10-27\"";
var dateOnly = JsonConvert.DeserializeObject<DateTime>(jsonString, settings);

Console.WriteLine(dateOnly); // Output: 10/27/2023 12:00:00 AM (depending on culture, but represents the date)
```

### Handling Invalid Date Formats

If the JSON contains a string with a time component, it will be rejected:

```csharp
using Newtonsoft.Json;
using EdFi.Tools.ApiPublisher.Tests.Serialization;

var settings = new JsonSerializerSettings
{
    DateParseHandling = DateParseHandling.None,
    Converters = { new Iso8601UtcDateOnlyConverter() }
};

// Example JSON with a time component
var invalidJsonString = "\"2023-10-27T10:30:00Z\"";

try
{
    JsonConvert.DeserializeObject<DateTime>(invalidJsonString, settings);
}
catch (FormatException ex)
{
    Console.WriteLine($"Caught expected exception: {ex.Message}");
    // Expected output: Caught expected exception: String was not recognized as a valid date.
}
```

### Basic Serialization

When serializing `DateTime` objects, the converter ensures the output is in the "yyyy-MM-dd" format:

```csharp
using Newtonsoft.Json;
using EdFi.Tools.ApiPublisher.Tests.Serialization;

var settings = new JsonSerializerSettings
{
    Converters = { new Iso8601UtcDateOnlyConverter() }
};

var dateToSerialize = new DateTime(2023, 10, 27, 15, 30, 0); // Time component will be ignored in output format
var jsonOutput = JsonConvert.SerializeObject(dateToSerialize, settings);

Console.WriteLine(jsonOutput); // Output: "2023-10-27"
```

## RELATIONSHIPS

**Depends On**:
- `[IsoDateTimeConverter](docs\src\EdFi.Tools.ApiPublisher.Tests\Serialization\Iso8601UtcDateOnlyConverter.cs)`: Base class providing core date time conversion logic.
- `[Newtonsoft.Json.JsonReader](docs\src\EdFi.Tools.ApiPublisher.Tests\Serialization\Iso8601UtcDateOnlyConverter.cs)`: Used for reading JSON values.
- `[Newtonsoft.Json.JsonSerializer](docs\src\EdFi.Tools.ApiPublisher.Tests\Serialization\Iso8601UtcDateOnlyConverter.cs)`: Used for serialization and deserialization context.
- `[Newtonsoft.Json.JsonWriter](docs\src\EdFi.Tools.ApiPublisher.Tests\Serialization\Iso8601UtcDateOnlyConverter.cs)`: Used for writing JSON values.
- `[System.Text.RegularExpressions.Regex](docs\src\EdFi.Tools.ApiPublisher.Tests\Serialization\Iso8601UtcDateOnlyConverter.cs)`: Used for pattern matching to detect time components.

**Used By**:
- This converter is typically registered in `JsonSerializerSettings` and used implicitly by `JsonConvert.DeserializeObject` and `JsonConvert.SerializeObject` when those settings are applied.

**See Also**:
- `[IsoDateTimeConverter](docs\src\EdFi.Tools.ApiPublisher.Tests\Serialization\Iso8601UtcDateOnlyConverter.cs)`: The base class for date time conversion.