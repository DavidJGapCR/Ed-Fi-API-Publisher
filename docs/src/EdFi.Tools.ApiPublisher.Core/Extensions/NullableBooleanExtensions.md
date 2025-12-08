# NullableBooleanExtensions Class

## CLASS OVERVIEW

**Purpose**: Provides extension methods for simplifying checks against nullable boolean values.
**Architectural Role**: Utility/Helper Class.
**Design Patterns**: Extension Methods.
**Key Responsibilities**:
*  Offer convenient methods to determine if a nullable boolean is explicitly true, false, or not true/false.
*  Improve code readability by abstracting common nullable boolean comparison logic.

## TECHNICAL DETAILS

### Dependencies

This class has no direct external dependencies beyond the .NET Framework.

### Thread Safety

The extension methods are stateless and operate on the input `bool?` value. They are inherently thread-safe.

## API REFERENCE

### Method Summary Table

| Method Name | Description |
|---|---|
| `IsTrue` | Checks if the nullable boolean value is explicitly true. |
| `IsNotTrue` | Checks if the nullable boolean value is not explicitly true (i.e., it's false or null). |
| `IsFalse` | Checks if the nullable boolean value is explicitly false. |
| `IsNotFalse` | Checks if the nullable boolean value is not explicitly false (i.e., it's true or null). |

## METHOD DOCUMENTATION

### `IsTrue(this bool? value)`
<!-- METHOD: IsTrue -->

**Purpose**: Determines if the nullable boolean value is explicitly set to `true`.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `value` | `bool?` | The nullable boolean value to check. |

**Returns**: `bool` - `true` if the `value` is `true`, otherwise `false`.

**Example**:

```csharp
bool? myBool = true;
bool? anotherBool = null;

if (myBool.IsTrue())
{
    Console.WriteLine("myBool is true."); // This will be printed
}

if (anotherBool.IsTrue())
{
    Console.WriteLine("anotherBool is true."); // This will not be printed
}
```

**Notes**:
*   This method correctly handles `null` values, returning `false` for them.

<!-- END_METHOD: IsTrue -->

### `IsNotTrue(this bool? value)`
<!-- METHOD: IsNotTrue -->

**Purpose**: Determines if the nullable boolean value is not explicitly set to `true`. This includes cases where the value is `false` or `null`.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `value` | `bool?` | The nullable boolean value to check. |

**Returns**: `bool` - `true` if the `value` is `false` or `null`, otherwise `false`.

**Example**:

```csharp
bool? myBool = false;
bool? anotherBool = null;
bool? yetAnotherBool = true;

if (myBool.IsNotTrue())
{
    Console.WriteLine("myBool is not true."); // This will be printed
}

if (anotherBool.IsNotTrue())
{
    Console.WriteLine("anotherBool is not true."); // This will be printed
}

if (yetAnotherBool.IsNotTrue())
{
    Console.WriteLine("yetAnotherBool is not true."); // This will not be printed
}
```

**Notes**:
*   This method provides a concise way to check for conditions that are not explicitly `true`.

<!-- END_METHOD: IsNotTrue -->

### `IsFalse(this bool? value)`
<!-- METHOD: IsFalse -->

**Purpose**: Determines if the nullable boolean value is explicitly set to `false`.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `value` | `bool?` | The nullable boolean value to check. |

**Returns**: `bool` - `true` if the `value` is `false`, otherwise `false`.

**Example**:

```csharp
bool? myBool = false;
bool? anotherBool = null;

if (myBool.IsFalse())
{
    Console.WriteLine("myBool is false."); // This will be printed
}

if (anotherBool.IsFalse())
{
    Console.WriteLine("anotherBool is false."); // This will not be printed
}
```

**Notes**:
*   This method correctly handles `null` values, returning `false` for them.

<!-- END_METHOD: IsFalse -->

### `IsNotFalse(this bool? value)`
<!-- METHOD: IsNotFalse -->

**Purpose**: Determines if the nullable boolean value is not explicitly set to `false`. This includes cases where the value is `true` or `null`.

**Parameters**:

| Name | Type | Description |
|------|------|-------------|
| `value` | `bool?` | The nullable boolean value to check. |

**Returns**: `bool` - `true` if the `value` is `true` or `null`, otherwise `false`.

**Example**:

```csharp
bool? myBool = true;
bool? anotherBool = null;
bool? yetAnotherBool = false;

if (myBool.IsNotFalse())
{
    Console.WriteLine("myBool is not false."); // This will be printed
}

if (anotherBool.IsNotFalse())
{
    Console.WriteLine("anotherBool is not false."); // This will be printed
}

if (yetAnotherBool.IsNotFalse())
{
    Console.WriteLine("yetAnotherBool is not false."); // This will not be printed
}
```

**Notes**:
*   This method provides a concise way to check for conditions that are not explicitly `false`.

<!-- END_METHOD: IsNotFalse -->

## USAGE EXAMPLES

### Basic Nullable Boolean Checks

This example demonstrates the typical use of the extension methods for checking the state of nullable booleans.

```csharp
using EdFi.Tools.ApiPublisher.Core.Extensions;

// Scenario 1: Explicitly true
bool? configEnabled = true;
if (configEnabled.IsTrue())
{
    Console.WriteLine("Configuration is enabled.");
}

// Scenario 2: Explicitly false
bool? featureDisabled = false;
if (featureDisabled.IsFalse())
{
    Console.WriteLine("Feature is disabled.");
}

// Scenario 3: Null value - not true
bool? unknownState = null;
if (unknownState.IsNotTrue())
{
    Console.WriteLine("The state is not explicitly true (could be false or null).");
}

// Scenario 4: Null value - not false
if (unknownState.IsNotFalse())
{
    Console.WriteLine("The state is not explicitly false (could be true or null).");
}

// Scenario 5: Explicitly true - not false
bool? alwaysOn = true;
if (alwaysOn.IsNotFalse())
{
    Console.WriteLine("The state is not explicitly false.");
}
```

## RELATIONSHIPS

### Depends On

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: This dependency is listed in the provided context but is not directly utilized by the `NullableBooleanExtensions` class itself. It's possible this is a broader project-level dependency or a remnant from previous analysis.

### Used By

*   This is a set of general-purpose extension methods, and as such, it can be used by any part of the application that deals with nullable boolean values and wishes to improve code clarity.

### See Also

*   `bool?` (System.Nullable<Boolean>): The underlying type for which these extensions provide utility.