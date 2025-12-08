# Inflector Class

**Purpose**: Provides utility methods for inflecting words, such as pluralization, singularization, and case conversions.

**Architectural Role**: Utility/Helper

**Design Patterns**: None explicitly, but employs a rule-based approach similar to a simple rule engine.

**Key Responsibilities**:
*   Pluralizing and singularizing English words based on defined rules.
*   Converting words between different casing conventions (PascalCase, camelCase, human-readable).
*   Adding ordinal suffixes to numbers.

## TECHNICAL DETAILS

### Dependencies

This class relies on the `System.Text.RegularExpressions` namespace for pattern matching and string manipulation.

### Thread Safety

The `Inflector` class is designed to be thread-safe. All its public methods are static, and it operates on static internal collections (`_plurals`, `_singulars`, `_uncountables`). Access to these collections is implicitly synchronized by the .NET runtime for static members.

## API REFERENCE

### Method Summary

| Method Name           | Description                                                                    |
| --------------------- | ------------------------------------------------------------------------------ |
| `AddIrregularRule`    | Adds a rule for irregular pluralization and singularization.                   |
| `AddUnknownCountRule` | Marks a word as uncountable (e.g., "information").                             |
| `AddPluralRule`       | Adds a regular expression rule for pluralizing words.                          |
| `AddSingularRule`     | Adds a regular expression rule for singularizing words.                        |
| `MakePlural`          | Converts a word to its plural form.                                            |
| `MakeSingular`        | Converts a word to its singular form.                                          |
| `Inflect`             | Inflects a word to its singular or plural form based on a count.               |
| `ToTitleCase`         | Converts a word to title case (e.g., "hello world" -> "Hello World").        |
| `ToHumanCase`         | Converts a lowercased, underscored word to a human-readable format.            |
| `AddUnderscores`      | Converts PascalCase or camelCase to snake_case.                                |
| `MakeInitialCaps`     | Converts the first letter of a word to uppercase and the rest to lowercase.    |
| `MakeInitialLowerCase`| Converts the first letter of a word to lowercase.                              |
| `MakeInitialUpperCase`| Converts the first letter of a word to uppercase.                              |
| `StripLeftTerms`      | Splits a camel-cased string and yields all right-hand side terms.              |
| `CollapseNames`       | Collapses multiple name strings by overlapping common suffixes.                |
| `IsStringNumeric`     | Checks if a string can be parsed as a numeric value.                           |
| `AddOrdinalSuffix`    | Appends the correct ordinal suffix (st, nd, rd, th) to a number string.        |
| `ConvertUnderscoresToDashes` | Replaces underscores in a string with dashes.                              |

## METHOD DOCUMENTATION

### `AddIrregularRule(string singular, string plural)`
<!-- METHOD: AddIrregularRule -->

**Purpose**: Adds a rule to handle irregular pluralization and singularization for a specific word. This method is used for words that do not follow standard pluralization rules (e.g., "child" -> "children").

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| singular | `string` | The singular form of the word. |
| plural | `string` | The plural form of the word. |

**Returns**: `void`

**Throws**:
- `ArgumentNullException`: If `singular` or `plural` is null.
- `ArgumentException`: If `singular` or `plural` is empty.

**Example**:
```csharp
Inflector.AddIrregularRule("child", "children");
Inflector.AddIrregularRule("man", "men");
```

**Notes**:
- This method internally calls `AddPluralRule` and `AddSingularRule` with generated regular expressions to match the beginning of the word and replace it with the corresponding part of the plural or singular form.

<!-- END_METHOD: AddIrregularRule -->

### `AddUnknownCountRule(string word)`
<!-- METHOD: AddUnknownCountRule -->

**Purpose**: Registers a word as uncountable, meaning it will not be pluralized or singularized by the `MakePlural` or `MakeSingular` methods.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| word | `string` | The word to be marked as uncountable. |

**Returns**: `void`

**Throws**:
- `ArgumentNullException`: If `word` is null.

**Example**:
```csharp
Inflector.AddUnknownCountRule("information");
Inflector.AddUnknownCountRule("fish");
```

**Notes**:
- The word is converted to lowercase before being added to the internal `_uncountables` collection to ensure case-insensitive matching.

<!-- END_METHOD: AddUnknownCountRule -->

### `AddPluralRule(string rule, string replacement)`
<!-- METHOD: AddPluralRule -->

**Purpose**: Adds a custom regular expression rule for pluralizing words.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| rule | `string` | The regular expression pattern to match for pluralization. |
| replacement | `string` | The replacement string to use when the pattern is matched. |

**Returns**: `void`

**Throws**:
- `ArgumentNullException`: If `rule` or `replacement` is null.
- `ArgumentException`: If `rule` or `replacement` is empty.

**Example**:
```csharp
// Example: Pluralize words ending in 'y' preceded by a vowel by adding 's'
Inflector.AddPluralRule("([aeiou])y$", "$1ys");
// Example: Pluralize words ending in 'x' by adding 'es'
Inflector.AddPluralRule("x$", "xes");
```

**Notes**:
- Rules are applied in the order they are added, but `ApplyRules` iterates in reverse order of the list to ensure more specific rules (added later) take precedence.

<!-- END_METHOD: AddPluralRule -->

### `AddSingularRule(string rule, string replacement)`
<!-- METHOD: AddSingularRule -->

**Purpose**: Adds a custom regular expression rule for singularizing words.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| rule | `string` | The regular expression pattern to match for singularization. |
| replacement | `string` | The replacement string to use when the pattern is matched. |

**Returns**: `void`

**Throws**:
- `ArgumentNullException`: If `rule` or `replacement` is null.
- `ArgumentException`: If `rule` or `replacement` is empty.

**Example**:
```csharp
// Example: Singularize words ending in 'ies' to 'y'
Inflector.AddSingularRule("ies$", "y");
// Example: Singularize words ending in 'es' to '' (remove 'es')
Inflector.AddSingularRule("es$", "");
```

**Notes**:
- Rules are applied in the order they are added, but `ApplyRules` iterates in reverse order of the list to ensure more specific rules (added later) take precedence.

<!-- END_METHOD: AddSingularRule -->

### `MakePlural(string word)`
<!-- METHOD: MakePlural -->

**Purpose**: Converts a given word to its plural form based on a set of predefined and custom rules.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| word | `string` | The word to pluralize. |

**Returns**: `string` - The pluralized form of the word.

**Throws**:
- `ArgumentNullException`: If `word` is null.

**Example**:
```csharp
string singular = "cat";
string plural = Inflector.MakePlural(singular); // Result: "cats"

string irregularSingular = "mouse";
string irregularPlural = Inflector.MakePlural(irregularSingular); // Result: "mice" (if rule is added)
```

**Notes**:
- If the word is found in the uncountable list, it is returned as is.
- The method iterates through the pluralization rules in reverse order to apply the most specific rules first.

<!-- END_METHOD: MakePlural -->

### `MakeSingular(string word)`
<!-- METHOD: MakeSingular -->

**Purpose**: Converts a given word to its singular form based on a set of predefined and custom rules.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| word | `string` | The word to singularize. |

**Returns**: `string` - The singularized form of the word.

**Throws**:
- `ArgumentNullException`: If `word` is null.

**Example**:
```csharp
string plural = "dogs";
string singular = Inflector.MakeSingular(plural); // Result: "dog"

string irregularPlural = "children";
string irregularSingular = Inflector.MakeSingular(irregularPlural); // Result: "child" (if rule is added)
```

**Notes**:
- If the word is found in the uncountable list, it is returned as is.
- The method iterates through the singularization rules in reverse order to apply the most specific rules first.

<!-- END_METHOD: MakeSingular -->

### `Inflect(string word, int basisCount, string singularWordOverride = null, string pluralWordOverride = null)`
<!-- METHOD: Inflect -->

**Purpose**: Inflects a word to its singular or plural form based on a provided count. Optionally allows overriding the singular and plural forms.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| word | `string` | The base word to inflect. |
| basisCount | `int` | The count to determine whether to use the singular or plural form. |
| singularWordOverride | `string` | An optional string to use as the singular form, overriding the default inflection. |
| pluralWordOverride | `string` | An optional string to use as the plural form, overriding the default inflection. |

**Returns**: `string` - The correctly inflected word (singular or plural).

**Throws**:
- `ArgumentOutOfRangeException`: If `basisCount` is less than 0.
- `ArgumentNullException`: If `word` is null.

**Example**:
```csharp
// Basic usage
string result1 = Inflector.Inflect("apple", 1);      // "apple"
string result2 = Inflector.Inflect("apple", 5);      // "apples"
string result3 = Inflector.Inflect("mouse", 1);      // "mouse"
string result4 = Inflector.Inflect("mouse", 2);      // "mice"

// With overrides
string result5 = Inflector.Inflect("person", 1, singularWordOverride: "individual"); // "individual"
string result6 = Inflector.Inflect("person", 3, pluralWordOverride: "people");      // "people"
```

**Notes**:
- If `basisCount` is 1, the `singularWordOverride` is used if provided, otherwise `MakeSingular(word)` is called.
- If `basisCount` is not 1 (and greater than or equal to 0), the `pluralWordOverride` is used if provided, otherwise `MakePlural(word)` is called.

<!-- END_METHOD: Inflect -->

### `ToTitleCase(string word)`
<!-- METHOD: ToTitleCase -->

**Purpose**: Converts a string to title case, capitalizing the first letter of each word.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| word | `string` | The input string to convert. |

**Returns**: `string` - The string in title case.

**Throws**:
- `ArgumentNullException`: If `word` is null.

**Example**:
```csharp
string input = "hello world";
string titleCase = Inflector.ToTitleCase(input); // Result: "Hello World"

string input2 = "api_publisher_core";
string titleCase2 = Inflector.ToTitleCase(input2); // Result: "Api Publisher Core"
```

**Notes**:
- This method first converts the input to human-readable case (replacing underscores with spaces and capitalizing the first letter of each word) and then applies title casing.

<!-- END_METHOD: ToTitleCase -->

### `ToHumanCase(string lowercaseAndUnderscoredWord)`
<!-- METHOD: ToHumanCase -->

**Purpose**: Converts a string that is typically in `lowercase_and_underscored` format to a human-readable format by replacing underscores with spaces and capitalizing the first letter of each word.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| lowercaseAndUnderscoredWord | `string` | The input string in lowercase and underscored format. |

**Returns**: `string` - The human-readable string.

**Throws**:
- `ArgumentNullException`: If `lowercaseAndUnderscoredWord` is null.

**Example**:
```csharp
string input = "api_publisher_core";
string humanReadable = Inflector.ToHumanCase(input); // Result: "Api Publisher Core"
```

**Notes**:
- This method first replaces underscores with spaces and then uses `MakeInitialCaps` to capitalize the first letter of each word.

<!-- END_METHOD: ToHumanCase -->

### `AddUnderscores(string pascalCasedWord)`
<!-- METHOD: AddUnderscores -->

**Purpose**: Converts a PascalCased or camelCased string into a `snake_case` string.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| pascalCasedWord | `string` | The input string in PascalCase or camelCase. |

**Returns**: `string` - The string converted to snake_case.

**Throws**:
- `ArgumentNullException`: If `pascalCasedWord` is null.

**Example**:
```csharp
string pascal = "ApiPublisherCore";
string snakeCase = Inflector.AddUnderscores(pascal); // Result: "api_publisher_core"

string camel = "apiPublisherCore";
string snakeCase2 = Inflector.AddUnderscores(camel); // Result: "api_publisher_core"
```

**Notes**:
- This method uses a series of regular expressions to insert underscores between words based on capitalization changes and then converts the entire string to lowercase. It also replaces hyphens and spaces with underscores.

<!-- END_METHOD: AddUnderscores -->

### `MakeInitialCaps(string word)`
<!-- METHOD: MakeInitialCaps -->

**Purpose**: Converts the first letter of a string to uppercase and the rest to lowercase.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| word | `string` | The input string. |

**Returns**: `string` - The string with its first letter capitalized and the rest lowercased.

**Throws**:
- `ArgumentNullException`: If `word` is null.
- `ArgumentException`: If `word` is empty.

**Example**:
```csharp
string input = "HELLO";
string result = Inflector.MakeInitialCaps(input); // Result: "Hello"

string input2 = "wORLd";
string result2 = Inflector.MakeInitialCaps(input2); // Result: "World"
```

**Notes**:
- This method internally calls `MakeInitialUpperCase` and then `ToLower()`.

<!-- END_METHOD: MakeInitialCaps -->

### `MakeInitialLowerCase(string word)`
<!-- METHOD: MakeInitialLowerCase -->

**Purpose**: Converts the first character of a string to its lowercase equivalent.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| word | `string` | The input string. |

**Returns**: `string` - The string with its first character converted to lowercase.

**Throws**:
- `ArgumentNullException`: If `word` is null.
- `ArgumentException`: If `word` is empty.

**Example**:
```csharp
string input = "HELLO";
string result = Inflector.MakeInitialLowerCase(input); // Result: "hELLO"

string input2 = "World";
string result2 = Inflector.MakeInitialLowerCase(input2); // Result: "world"
```

**Notes**:
- If the string is empty, it is returned as is.

<!-- END_METHOD: MakeInitialLowerCase -->

### `MakeInitialUpperCase(string word)`
<!-- METHOD: MakeInitialUpperCase -->

**Purpose**: Converts the first character of a string to its uppercase equivalent.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| word | `string` | The input string. |

**Returns**: `string` - The string with its first character converted to uppercase.

**Throws**:
- `ArgumentNullException`: If `word` is null.
- `ArgumentException`: If `word` is empty.

**Example**:
```csharp
string input = "hello";
string result = Inflector.MakeInitialUpperCase(input); // Result: "Hello"

string input2 = "world";
string result2 = Inflector.MakeInitialUpperCase(input2); // Result: "World"
```

**Notes**:
- If the string is empty, it is returned as is.

<!-- END_METHOD: MakeInitialUpperCase -->

### `StripLeftTerms(string name)`
<!-- METHOD: StripLeftTerms -->

**Purpose**: Splits a camel-cased string into its constituent parts and yields all possible right-hand side terms.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| name | `string` | The camel-cased string to process. |

**Returns**: `IEnumerable<string>` - An enumerable collection of strings, where each string is a right-hand side term.

**Throws**:
- `ArgumentNullException`: If `name` is null.

**Example**:
```csharp
// Assuming SplitCamelCase correctly splits "ApiPublisherCore" into ["Api", "Publisher", "Core"]
IEnumerable<string> terms = Inflector.StripLeftTerms("ApiPublisherCore");
// terms will yield:
// "PublisherCore"
// "Core"
```

**Notes**:
- This method relies on `SplitCamelCase` to break down the input string.
- It then uses LINQ's `Skip` and `Aggregate` to construct the right-hand side terms.

<!-- END_METHOD: StripLeftTerms -->

### `CollapseNames(params string[] nameStrings)`
<!-- METHOD: CollapseNames -->

**Purpose**: Collapses multiple name strings by finding common suffixes and joining them. This is useful for combining parts of names or identifiers.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| nameStrings | `params string[]` | A variable number of strings to collapse. |

**Returns**: `string` - The collapsed string.

**Throws**:
- `ArgumentNullException`: If any of the `nameStrings` is null.

**Example**:
```csharp
string collapsed = Inflector.CollapseNames("Api", "Publisher", "Core"); // Result: "ApiPublisherCore"
string collapsed2 = Inflector.CollapseNames("User", "Service"); // Result: "UserService"
```

**Notes**:
- This method uses `SplitCamelCase` to break down each input string and then `OverlapArrays` to find common suffixes and merge the arrays.

<!-- END_METHOD: CollapseNames -->

### `IsStringNumeric(string str)`
<!-- METHOD: IsStringNumeric -->

**Purpose**: Determines if a given string can be parsed as a floating-point number.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| str | `string` | The string to check. |

**Returns**: `bool` - `true` if the string is numeric, `false` otherwise.

**Throws**:
- `ArgumentNullException`: If `str` is null.

**Example**:
```csharp
bool isNumeric1 = Inflector.IsStringNumeric("123");      // true
bool isNumeric2 = Inflector.IsStringNumeric("123.45");   // true
bool isNumeric3 = Inflector.IsStringNumeric("abc");      // false
bool isNumeric4 = Inflector.IsStringNumeric("-10");      // true
```

**Notes**:
- Uses `double.TryParse` with `NumberStyles.Float` and `NumberFormatInfo.CurrentInfo` for robust numeric parsing.

<!-- END_METHOD: IsStringNumeric -->

### `AddOrdinalSuffix(string number)`
<!-- METHOD: AddOrdinalSuffix -->

**Purpose**: Appends the correct English ordinal suffix (st, nd, rd, th) to a number string.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| number | `string` | The number string to append the suffix to. |

**Returns**: `string` - The number string with the ordinal suffix appended.

**Throws**:
- `ArgumentNullException`: If `number` is null.

**Example**:
```csharp
string result1 = Inflector.AddOrdinalSuffix("1");   // "1st"
string result2 = Inflector.AddOrdinalSuffix("2");   // "2nd"
string result3 = Inflector.AddOrdinalSuffix("3");   // "3rd"
string result4 = Inflector.AddOrdinalSuffix("4");   // "4th"
string result5 = Inflector.AddOrdinalSuffix("11");  // "11th"
string result6 = Inflector.AddOrdinalSuffix("21");  // "21st"
string result7 = Inflector.AddOrdinalSuffix("abc"); // "abc" (if not numeric)
```

**Notes**:
- If the input string is not numeric, it is returned unchanged.
- Handles special cases for numbers ending in 11, 12, and 13.

<!-- END_METHOD: AddOrdinalSuffix -->

### `ConvertUnderscoresToDashes(string underscoredWord)`
<!-- METHOD: ConvertUnderscoresToDashes -->

**Purpose**: Replaces all occurrences of underscores in a string with hyphens.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| underscoredWord | `string` | The string containing underscores. |

**Returns**: `string` - The string with underscores replaced by dashes.

**Throws**:
- `ArgumentNullException`: If `underscoredWord` is null.

**Example**:
```csharp
string input = "api_publisher_core";
string dashed = Inflector.ConvertUnderscoresToDashes(input); // Result: "api-publisher-core"
```

<!-- END_METHOD: ConvertUnderscoresToDashes -->

## USAGE EXAMPLES

### Basic Pluralization and Singularization

```csharp
// Pluralize a word
string pluralWord = Inflector.MakePlural("book"); // "books"

// Singularize a word
string singularWord = Inflector.MakeSingular("cars"); // "car"

// Handle uncountable words
Inflector.AddUnknownCountRule("information");
string uncountable = Inflector.MakePlural("information"); // "information"

// Handle irregular plurals
Inflector.AddIrregularRule("child", "children");
string pluralChild = Inflector.MakePlural("child"); // "children"
string singularChildren = Inflector.MakeSingular("children"); // "child"
```

### Case Conversions

```csharp
// Convert PascalCase to snake_case
string snakeCase = Inflector.AddUnderscores("MyApiEndpoint"); // "my_api_endpoint"

// Convert snake_case to human-readable format
string humanReadable = Inflector.ToHumanCase("my_api_endpoint"); // "My Api Endpoint"

// Convert to Title Case
string titleCase = Inflector.ToTitleCase("the quick brown fox"); // "The Quick Brown Fox"
```

### Ordinal Suffixes

```csharp
string ordinal1 = Inflector.AddOrdinalSuffix("1");   // "1st"
string ordinal2 = Inflector.AddOrdinalSuffix("22");  // "22nd"
string ordinal3 = Inflector.AddOrdinalSuffix("103"); // "103rd"
string ordinal4 = Inflector.AddOrdinalSuffix("5");   // "5th"
```

### Inflecting based on Count

```csharp
string message1 = $"You have {Inflector.Inflect("message", 1)}."; // "You have 1 message."
string message2 = $"You have {Inflector.Inflect("message", 3)}."; // "You have 3 messages."

// Using overrides
string person1 = Inflector.Inflect("person", 1, singularWordOverride: "individual"); // "individual"
string person2 = Inflector.Inflect("person", 2, pluralWordOverride: "people");      // "people"
```

## RELATIONSHIPS

### Depends On

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Used implicitly through the `System` namespace for `ArgumentOutOfRangeException`.
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This class is likely used by `StreamingResourceProcessor` for string manipulation related to resource names or identifiers.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: This class is listed as a dependency, suggesting `Inflector` is used within its processing logic.

### See Also

*   `InflectorRule` (internal class): Represents a single inflection rule with a regular expression and its replacement.