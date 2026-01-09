## File: AutofacRegistrationExtensions.cs

### 1. OVERVIEW
- **Purpose**: Extends Autofac's `IRegistrationBuilder` to simplify convention-based registration of services implementing interfaces prefixed with 'I'.
- **Architectural Role**: Registration/Configuration
- **Key Responsibilities**:
    - Implements a convention for registering types based on their interface names.
    - Configures registrations to use `SingleInstance` and preserve existing defaults.
- **Design Patterns**: Extension Methods

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: Autofac core libraries (`Autofac`, `Autofac.Builder`, `Autofac.Features.Scanning`).
- **Error Handling**: Implicitly relies on Autofac's dependency injection container for error handling during resolution.
- **Performance**: `SingleInstance` registration can improve performance by reusing object instances.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `UsingDefaultImplementationConvention` | Configures the registration builder to follow a default implementation convention. |

### 4. MAIN METHODS
- **`UsingDefaultImplementationConvention`**
    - **Signature**: `IRegistrationBuilder<object, ScanningActivatorData, DynamicRegistrationStyle> UsingDefaultImplementationConvention(this IRegistrationBuilder<object, ScanningActivatorData, DynamicRegistrationStyle> registrationBuilder)`
    - **Purpose**: Applies a convention to register types that implement an interface named 'I' followed by the type's name.
    - **Key Parameters**: `registrationBuilder` - The Autofac registration builder to configure.
    - **Returns**: The modified `IRegistrationBuilder`.

### 5. RELATIONSHIPS
- **Depends On**: `Version`
- **Used By**: `using`

## File: AssemblyLoaderHelper.cs

### 1. OVERVIEW
- **Purpose**: This class provides utility methods for loading assemblies dynamically into the current application domain.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**:
    - Loads DLL assemblies from the executing folder.
    - Recursively loads referenced assemblies.
    - Filters assemblies based on framework inclusion.
- **Design Patterns**: N/A

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Serilog` for logging, `System.Reflection` for assembly manipulation.
- **Error Handling**: Implicit error handling through `Assembly.Load` and `TryAdd` which may throw exceptions if assemblies are invalid or cannot be loaded.
- **Performance**: Uses a `ConcurrentDictionary` to avoid redundant assembly loading and `Stopwatch` for measuring loading duration.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `LoadAssembliesFromExecutingFolder(bool includeFramework = false)` | Loads assemblies from the executing directory and their dependencies. |

### 4. MAIN METHODS
- **Signature**: `LoadAssembliesFromExecutingFolder(bool includeFramework = false)`
- **Purpose**: Loads all DLLs from the executing folder and recursively loads their dependencies.
- **Key Parameters**:
    - `includeFramework`: A boolean indicating whether to include .NET framework assemblies.
- **Returns**: `void`

### 5. RELATIONSHIPS
- **Depends On**: `Version`
- **Used By**: `StreamingResourceProcessor`