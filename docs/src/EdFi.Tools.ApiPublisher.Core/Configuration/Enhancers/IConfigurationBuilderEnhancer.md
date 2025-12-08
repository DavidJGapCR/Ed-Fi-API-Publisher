# IConfigurationBuilderEnhancer Interface

**Purpose**: Defines a contract for components that can modify or extend an `IConfigurationBuilder` during application startup.
**Architectural Role**: Configuration Enhancer
**Design Patterns**: Strategy (allows different enhancement strategies to be plugged in)
**Key Responsibilities**:
*   Provide a mechanism to add custom configuration sources or modify existing ones.
*   Enable late-binding or dynamic configuration loading.
*   Facilitate the integration of external configuration providers.

## TECHNICAL DETAILS

### Dependencies

This interface does not have direct external dependencies beyond the .NET Core configuration abstractions. Its implementations will likely depend on various configuration providers and services.

### Configuration

This interface is part of the configuration loading pipeline. Implementations are responsible for interacting with `IConfigurationBuilder` to define how configuration is loaded.

## API REFERENCE

### Method Summary Table

| Method Signature | Description |
|---|---|
| `void Enhance(IConfigurationRoot initialConfiguration, IConfigurationBuilder configurationBuilder)` | Enhances the `IConfigurationBuilder` with additional configuration sources or modifications. |

## METHOD DOCUMENTATION

### `void Enhance(IConfigurationRoot initialConfiguration, IConfigurationBuilder configurationBuilder)`
<!-- METHOD: Enhance -->

**Purpose**: Allows custom logic to be applied to the `IConfigurationBuilder` to add, remove, or modify configuration sources before the `IConfigurationRoot` is built.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `initialConfiguration` | `IConfigurationRoot` | The configuration root built from initial sources. This can be used to read existing settings to influence the enhancement. |
| `configurationBuilder` | `IConfigurationBuilder` | The builder instance that can be modified by adding new configuration providers or setting up existing ones. |

**Returns**: `void` - This method does not return a value. Its effect is achieved by modifying the `configurationBuilder`.

**Throws**:
- `ArgumentNullException`: If `initialConfiguration` or `configurationBuilder` is null.

**Example**:
```csharp
// Assuming an implementation of IConfigurationBuilderEnhancer called MyCustomEnhancer
public class MyCustomEnhancer : IConfigurationBuilderEnhancer
{
    public void Enhance(IConfigurationRoot initialConfiguration, IConfigurationBuilder configurationBuilder)
    {
        // Example: Add a JSON configuration file from a specific path
        configurationBuilder.AddJsonFile("custom-settings.json", optional: true, reloadOnChange: true);

        // Example: Read a value from initial configuration to decide on another source
        var environment = initialConfiguration["ASPNETCORE_ENVIRONMENT"];
        if (environment == "Development")
        {
            configurationBuilder.AddUserSecrets<MyCustomEnhancer>();
        }
    }
}

// Usage within application startup:
var builder = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("appsettings.json"); // Initial configuration source

var initialConfig = builder.Build(); // Build initial configuration to read from

// Apply enhancements
var enhancer = new MyCustomEnhancer();
enhancer.Enhance(initialConfig, builder);

// Build the final configuration
var finalConfiguration = builder.Build();
```

**Notes**:
- This method is intended to be called during the application's bootstrapping phase, typically before `IConfigurationRoot` is finalized.
- Implementations can leverage the `initialConfiguration` to make decisions about which configuration sources to add or how to configure them. For instance, an environment variable read from `initialConfiguration` might dictate whether to load user secrets or a specific environment-specific configuration file.
- The `configurationBuilder` can have multiple configuration sources added to it. The order in which they are added can be significant, as later sources can override values from earlier ones.

<!-- END_METHOD: Enhance -->

## USAGE EXAMPLES

### Integrating Custom Configuration Sources

This interface is designed to be implemented by classes that need to inject custom configuration logic into the application's startup process. For example, you might create an enhancer to:

*   Load configuration from a database.
*   Fetch configuration from a remote service.
*   Dynamically generate configuration values based on other settings.
*   Conditionally add configuration sources based on environment or other factors.

```csharp
// Example: An enhancer that adds environment-specific configuration
public class EnvironmentConfigurationEnhancer : IConfigurationBuilderEnhancer
{
    public void Enhance(IConfigurationRoot initialConfiguration, IConfigurationBuilder configurationBuilder)
    {
        var environment = Environment.GetEnvironmentVariable("ASPNETCORE_ENVIRONMENT");
        if (!string.IsNullOrEmpty(environment))
        {
            configurationBuilder.AddJsonFile($"appsettings.{environment}.json", optional: true, reloadOnChange: true);
        }
    }
}

// In Program.cs or Startup.cs:
var builder = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("appsettings.json");

var initialConfig = builder.Build();

// Instantiate and apply the enhancer
var envEnhancer = new EnvironmentConfigurationEnhancer();
envEnhancer.Enhance(initialConfig, builder);

var configuration = builder.Build();
```

## RELATIONSHIPS

### Depends On
- `IConfigurationRoot`: Represents the final, immutable configuration settings.
- `IConfigurationBuilder`: The interface used to construct `IConfigurationRoot` by adding configuration sources.

### Used By
- Classes responsible for bootstrapping the application and configuring the `IConfigurationBuilder`.

### See Also
- `[IConfigurationBuilder](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationbuilder)` (Microsoft Docs)
- `[IConfigurationRoot](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationroot)` (Microsoft Docs)