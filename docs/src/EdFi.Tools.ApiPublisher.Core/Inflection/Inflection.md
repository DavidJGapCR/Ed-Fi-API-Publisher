## File: CompositeTermInflector.cs

### 1. OVERVIEW
- **Purpose**: Inflects composite terms (e.g., "StudentSchoolAssociation") by applying pluralization or singularization rules to individual components.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**:
    - Splits composite terms into individual words.
    - Applies pluralization/singularization to words, respecting ignored suffixes.
    - Caches results for performance.
- **Design Patterns**: Caching

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Inflector` for base inflection logic.
- **Error Handling**: No explicit error handling is demonstrated; relies on underlying `Inflector` and `Regex` behavior.
- **Performance**: Utilizes `ConcurrentDictionary` for caching to improve performance on repeated calls.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `AddIgnoredSuffix` | Adds a suffix to a list of terms that should not be pluralized/singularized. |
| `MakePlural` | Converts a composite term to its plural form. |
| `MakeSingular` | Converts a composite term to its singular form. |

### 4. MAIN METHODS
- **Signature**: `static void AddIgnoredSuffix(string suffix)`
- **Purpose**: Registers a suffix that should be ignored during inflection.
- **Key Parameters**:
    - `suffix`: The string suffix to ignore.

- **Signature**: `static string MakePlural(string compositeTerm)`
- **Purpose**: Generates the plural form of a given composite term.
- **Key Parameters**:
    - `compositeTerm`: The term to pluralize.
- **Returns**: The pluralized composite term.

- **Signature**: `static string MakeSingular(string compositeTerm)`
- **Purpose**: Generates the singular form of a given composite term.
- **Key Parameters**:
    - `compositeTerm`: The term to singularize.
- **Returns**: The singularized composite term.

### 5. RELATIONSHIPS
- **Depends On**: [`Inflector`](Inflector.md)
- **Used By**: [`Version`](../Helpers/Version.md), [`StreamingResourceProcessor`](../Processing/StreamingResourceProcessor.md)

## File: Inflector.cs

### 1. OVERVIEW
- **Purpose**: Provides utility methods for inflecting words, such as pluralization, singularization, and case conversions.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**:
    - Pluralizing and singularizing words based on defined rules.
    - Converting words between different casing conventions (PascalCase, camelCase, human-readable).
    - Adding ordinal suffixes to numbers.
- **Design Patterns**: Rule-based processing.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `System.Text.RegularExpressions`, `System.Globalization.NumberStyles`, `System.Globalization.NumberFormatInfo`.
- **Error Handling**: `ArgumentOutOfRangeException` is thrown for invalid `basisCount` in `Inflect`.
- **Performance**: Regular expression operations are used extensively; compilation options are applied to some regex for potential performance gains.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `MakePlural` | Converts a word to its plural form. |
| `MakeSingular` | Converts a word to its singular form. |
| `Inflect` | Inflects a word based on a count, optionally overriding singular/plural forms. |
| `ToTitleCase` | Converts a word to title case. |
| `ToHumanCase` | Converts a lowercased, underscored word to human-readable format. |
| `AddUnderscores` | Converts PascalCase or camelCase to underscored format. |
| `MakeInitialCaps` | Capitalizes the first letter of a word and lowercases the rest. |
| `MakeInitialLowerCase` | Lowercases the first letter of a word. |
| `MakeInitialUpperCase` | Uppercases the first letter of a word. |
| `StripLeftTerms` | Generates a sequence of strings by stripping terms from the left of a camel-cased string. |
| `CollapseNames` | Collapses multiple name strings by overlapping common suffixes. |
| `IsStringNumeric` | Checks if a string can be parsed as a numeric value. |
| `AddOrdinalSuffix` | Appends the correct ordinal suffix (st, nd, rd, th) to a number string. |
| `ConvertUnderscoresToDashes` | Replaces underscores in a string with dashes. |

### 4. MAIN METHODS
- **Signature**: `Inflect(string word, int basisCount, string singularWordOverride = null, string pluralWordOverride = null)`
- **Purpose**: Inflects a word based on a count, optionally overriding singular/plural forms.
- **Key Parameters**:
    - `word`: The word to inflect.
    - `basisCount`: The count to determine singular or plural form.
- **Returns**: The inflected word (singular or plural).

- **Signature**: `AddOrdinalSuffix(string number)`
- **Purpose**: Appends the correct ordinal suffix (st, nd, rd, th) to a number string.
- **Key Parameters**:
    - `number`: The numeric string to append a suffix to.
- **Returns**: The number string with the appropriate ordinal suffix.

- **Signature**: `AddUnderscores(string pascalCasedWord)`
- **Purpose**: Converts PascalCase or camelCase to underscored format.
- **Key Parameters**:
    - `pascalCasedWord`: The word to convert.
- **Returns**: The underscored and lowercased word.

### 5. RELATIONSHIPS
- **Depends On**: [`Version`](../Helpers/Version.md)
- **Used By**: [`StreamingResourceProcessor`](../Processing/StreamingResourceProcessor.md)