# StringExtensions Class

**Purpose**: Provides a set of extension methods for manipulating strings, enhancing common string operations with additional functionality.
**Architectural Role**: Utility/Helper
**Design Patterns**: Extension Methods
**Key Responsibilities**:
*   Provides methods for ensuring string suffixes are applied or removed.
*   Offers case-insensitive string comparison and manipulation methods.
*   Includes a utility for converting strings to camel case, with special handling for acronyms.

## TECHNICAL DETAILS

### Dependencies
This class does not have any significant external dependencies beyond the .NET framework's `System` and `System.Linq` namespaces.

### Thread Safety
The extension methods in this class are generally thread-safe as they operate on immutable string objects and do not maintain any shared mutable state.

## API REFERENCE

### Method Summary Table

| Method Name | Description |
|---|---|
| `EnsureSuffixApplied` | Appends a suffix to a string if it does not already end with it. |
| `TryTrimSuffix` | Attempts to remove a specified suffix from the end of a string. |
| `TrimSuffix` | Removes a specified suffix from the end of a string if it exists. |
| `ToCamelCase` | Converts a string to camel case, handling acronyms intelligently. |
| `EqualsIgnoreCase` | Compares two strings for equality, ignoring case. |
| `StartsWithIgnoreCase` | Checks if a string starts with a specified prefix, ignoring case. |
| `EndsWithIgnoreCase` | Checks if a string ends with a specified suffix, ignoring case. |
| `ContainsIgnoreCase` | Checks if a string contains a specified substring, ignoring case. |

## METHOD DOCUMENTATION

### `EnsureSuffixApplied(string text, string suffix)`
<!-- METHOD: EnsureSuffixApplied -->
**Purpose**: Appends a specified suffix to a string if the string does not already end with that suffix. If the input string is null or empty, the suffix is returned.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| text | `string` | The original string to which the suffix might be applied. |
| suffix | `string` | The suffix to append if necessary. |

**Returns**: `string` - The original string with the suffix applied, or just the suffix if the original string was null or empty.

**Example**:
```csharp
string path = "C:\\MyFolder";
string ensuredPath = path.EnsureSuffixApplied("\\"); // "C:\\MyFolder\\"

string anotherPath = "C:\\MyFolder\\";
string ensuredAnotherPath = anotherPath.EnsureSuffixApplied("\\"); // "C:\\MyFolder\\"

string emptyPath = "";
string ensuredEmptyPath = emptyPath.EnsureSuffixApplied("\\"); // "\\"
```

**Notes**:
- This method is useful for ensuring consistent path formatting or URL endings.

<!-- END_METHOD: EnsureSuffixApplied -->

### `TryTrimSuffix(string text, string suffix, out string trimmedText)`
<!-- METHOD: TryTrimSuffix -->
**Purpose**: Attempts to remove a specified suffix from the end of a string. If the suffix is found at the end of the string, it is removed, and the resulting string is returned via the `trimmedText` output parameter.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| text | `string` | The string to trim the suffix from. |
| suffix | `string` | The suffix to remove. |
| trimmedText | `out string` | When this method returns, contains the string with the suffix removed, or `null` if the suffix was not found at the end of the string. |

**Returns**: `bool` - `true` if the suffix was successfully removed; otherwise, `false`.

**Example**:
```csharp
string url = "https://example.com/";
string trimmedUrl;

if (url.TryTrimSuffix("/", out trimmedUrl))
{
    Console.WriteLine($"Trimmed URL: {trimmedUrl}"); // Output: Trimmed URL: https://example.com
}
else
{
    Console.WriteLine("Suffix not found.");
}

string name = "JohnDoe";
string trimmedName;

if (name.TryTrimSuffix("Doe", out trimmedName))
{
    Console.WriteLine($"Trimmed Name: {trimmedName}"); // Output: Trimmed Name: John
}
```

**Notes**:
- This method is useful when you need to conditionally remove a suffix and know whether the operation was successful.

<!-- END_METHOD: TryTrimSuffix -->

### `TrimSuffix(string text, string suffix)`
<!-- METHOD: TrimSuffix -->
**Purpose**: Removes a specified suffix from the end of a string if it exists. If the suffix is not present at the end of the string, the original string is returned unchanged.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| text | `string` | The string to trim the suffix from. |
| suffix | `string` | The suffix to remove. |

**Returns**: `string` - The string with the suffix removed, or the original string if the suffix was not found at the end.

**Example**:
```csharp
string fileName = "report.pdf";
string baseName = fileName.TrimSuffix(".pdf"); // "report"

string anotherFileName = "document";
string anotherBaseName = anotherFileName.TrimSuffix(".pdf"); // "document"
```

**Notes**:
- This method provides a simpler way to remove a suffix compared to `TryTrimSuffix` when you don't need to know if the trim operation occurred.

<!-- END_METHOD: TrimSuffix -->

### `ToCamelCase(string text)`
<!-- METHOD: ToCamelCase -->
**Purpose**: Converts a string to camel case, intelligently handling acronyms by converting them to lowercase when they appear as prefixes or when followed by a single lowercase character.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| text | `string` | The text to be processed. |

**Returns**: `string` - A string that has been converted to camel case.

**Example**:
```csharp
string pascalCase = "MyVariableName";
string camelCase = pascalCase.ToCamelCase(); // "myVariableName"

string acronymPrefix = "APIResponse";
string camelCaseAcronymPrefix = acronymPrefix.ToCamelCase(); // "apiResponse"

string acronymSuffix = "SomeURL";
string camelCaseAcronymSuffix = acronymSuffix.ToCamelCase(); // "someUrl"

string allCaps = "ID";
string camelCaseAllCaps = allCaps.ToCamelCase(); // "id"

string acronymWithS = "URIs";
string camelCaseAcronymWithS = acronymWithS.ToCamelCase(); // "uris"
```

**Notes**:
- Handles empty or whitespace strings by returning them as is.
- Converts single-character strings to lowercase.
- Detects leading uppercase characters and converts them to lowercase, except for the first character of a non-acronym word.
- Special handling for acronyms followed by 's' to ensure they become lowercase (e.g., "URIs" becomes "uris").

<!-- END_METHOD: ToCamelCase -->

### `EqualsIgnoreCase(string text, string compareText)`
<!-- METHOD: EqualsIgnoreCase -->
**Purpose**: Compares two strings for equality, ignoring the case of the characters.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| text | `string` | The first string to compare. |
| compareText | `string` | The second string to compare. |

**Returns**: `bool` - `true` if the strings are equal, ignoring case; otherwise, `false`. Returns `true` if both strings are `null`.

**Example**:
```csharp
string str1 = "Hello";
string str2 = "hello";
bool areEqual = str1.EqualsIgnoreCase(str2); // true

string str3 = "World";
string str4 = "WorLd";
bool areEqual2 = str3.EqualsIgnoreCase(str4); // true

string str5 = "Test";
string str6 = "Testing";
bool areEqual3 = str5.EqualsIgnoreCase(str6); // false
```

**Notes**:
- Uses `StringComparison.InvariantCultureIgnoreCase` for comparison.

<!-- END_METHOD: EqualsIgnoreCase -->

### `StartsWithIgnoreCase(string text, string compareText)`
<!-- METHOD: StartsWithIgnoreCase -->
**Purpose**: Checks if a string begins with a specified prefix, ignoring the case of the characters.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| text | `string` | The string to check. |
| compareText | `string` | The prefix to compare against. |

**Returns**: `bool` - `true` if the string starts with the prefix, ignoring case; otherwise, `false`. Returns `true` if both strings are `null`.

**Example**:
```csharp
string message = "This is a test message.";
bool startsWithThis = message.StartsWithIgnoreCase("this"); // true
bool startsWithThat = message.StartsWithIgnoreCase("that"); // false
```

**Notes**:
- Uses `StringComparison.InvariantCultureIgnoreCase` for comparison.

<!-- END_METHOD: StartsWithIgnoreCase -->

### `EndsWithIgnoreCase(string text, string compareText)`
<!-- METHOD: EndsWithIgnoreCase -->
**Purpose**: Checks if a string ends with a specified suffix, ignoring the case of the characters.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| text | `string` | The string to check. |
| compareText | `string` | The suffix to compare against. |

**Returns**: `bool` - `true` if the string ends with the suffix, ignoring case; otherwise, `false`. Returns `true` if both strings are `null`.

**Example**:
```csharp
string fileName = "MyDocument.PDF";
bool endsWithPdf = fileName.EndsWithIgnoreCase(".pdf"); // true
bool endsWithDoc = fileName.EndsWithIgnoreCase(".doc"); // false
```

**Notes**:
- Uses `StringComparison.InvariantCultureIgnoreCase` for comparison.

<!-- END_METHOD: EndsWithIgnoreCase -->

### `ContainsIgnoreCase(string text, string compareText)`
<!-- METHOD: ContainsIgnoreCase -->
**Purpose**: Checks if a string contains a specified substring, ignoring the case of the characters.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| text | `string` | The string to search within. |
| compareText | `string` | The substring to search for. |

**Returns**: `bool` - `true` if the string contains the substring, ignoring case; otherwise, `false`. Returns `false` if either string is `null`.

**Example**:
```csharp
string logEntry = "ERROR: User login failed.";
bool containsError = logEntry.ContainsIgnoreCase("error"); // true
bool containsSuccess = logEntry.ContainsIgnoreCase("success"); // false
```

**Notes**:
- Uses `StringComparison.InvariantCultureIgnoreCase` for comparison.
- Returns `false` if `text` or `compareText` is `null`.

<!-- END_METHOD: ContainsIgnoreCase -->

## USAGE EXAMPLES

### Basic String Manipulation
This example demonstrates using `EnsureSuffixApplied` and `TrimSuffix` for path manipulation.

```csharp
string baseDirectory = "C:\\EdFiData";
string dataPath = baseDirectory.EnsureSuffixApplied("\\"); // "C:\\EdFiData\\"

string fullPath = dataPath + "Extracts\\"; // "C:\\EdFiData\\Extracts\\"
string trimmedFullPath = fullPath.TrimSuffix("\\"); // "C:\\EdFiData\\Extracts"

Console.WriteLine($"Data Path: {dataPath}");
Console.WriteLine($"Trimmed Full Path: {trimmedFullPath}");
```

### Case-Insensitive Comparisons
This example shows how to use case-insensitive comparison methods.

```csharp
string configurationKey = "ApiUrl";
string userProvidedKey = "apiurl";

if (configurationKey.EqualsIgnoreCase(userProvidedKey))
{
    Console.WriteLine("Configuration key matches.");
}

string logMessage = "Processing complete.";
if (logMessage.ContainsIgnoreCase("complete"))
{
    Console.WriteLine("Log message indicates completion.");
}
```

### Camel Case Conversion
This example illustrates the `ToCamelCase` method with various inputs.

```csharp
string apiEndpoint = "Students";
string camelCaseEndpoint = apiEndpoint.ToCamelCase(); // "students"

string complexName = "EdFiAPI";
string camelCaseComplexName = complexName.ToCamelCase(); // "edFiApi"

string acronymExample = "HTTPResponse";
string camelCaseAcronymExample = acronymExample.ToCamelCase(); // "httpResponse"
```

## RELATIONSHIPS

### Depends On
- `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Used implicitly by the context of the project, not directly in this file.
- `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Used implicitly by the context of the project, not directly in this file.

### Used By
- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This class is likely used by `StreamingResourceProcessor` for various string manipulation tasks.

### See Also
- `System.String`: The base .NET class for string manipulation.