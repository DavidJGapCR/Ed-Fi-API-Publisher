# AutofacRegistrationExtensions Class

## Class Overview

**Purpose**: Provides extension methods for Autofac's `IRegistrationBuilder` to simplify the registration of services based on a default implementation convention.
**Architectural Role**: Registration/Configuration Helper.
**Design Patterns**: Dependency Injection (via Autofac).
**Key Responsibilities**:
*   Defines a convention for mapping interfaces to their default implementations.
*   Simplifies the process of registering services with Autofac based on this convention.
*   Ensures single instance lifetime for services registered using this convention.

## Technical Details

### Dependencies

This class is a static extension method for Autofac's `IRegistrationBuilder`. It directly uses Autofac's scanning and registration features.

### Configuration

This class does not have explicit configuration options. Its behavior is determined by the convention defined within the `UsingDefaultImplementationConvention` method.

### Thread Safety

As a static class containing only static extension methods, and given that the methods themselves do not manage shared mutable state, `AutofacRegistrationExtensions` is thread-safe. The Autofac container manages the thread safety of the resolved instances.

## API Reference

### Method Summary

| Method Name                        | Description                                                                                             |
| :--------------------------------- | :------------------------------------------------------------------------------------------------------ |
| `UsingDefaultImplementationConvention` | Extends `IRegistrationBuilder` to register services based on a convention where interfaces start with 'I'. |

## Method Documentation

### `UsingDefaultImplementationConvention`
<!-- METHOD: UsingDefaultImplementationConvention -->

**Purpose**: Configures an Autofac `IRegistrationBuilder` to register types that follow a specific convention: the type implements an interface named by prepending "I" to the type's name. It registers these types as single instances and preserves any existing default registrations.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `registrationBuilder` | `IRegistrationBuilder<object, ScanningActivatorData, DynamicRegistrationStyle>` | The Autofac registration builder to configure. |

**Returns**: `IRegistrationBuilder<object, ScanningActivatorData, DynamicRegistrationStyle>` - The modified registration builder.

**Example**:
```csharp
// Assuming 'builder' is an Autofac ContainerBuilder
builder.RegisterAssemblyTypes(assembly)
    .Where(t => t.Name.EndsWith("Service")) // Example: filter for types ending in "Service"
    .UsingDefaultImplementationConvention(); // Apply the convention
```

**Notes**:
*   The convention checks if a type `MyService` implements an interface named `IMyService`.
*   If the convention is met, the type is registered with `AsImplementedInterfaces()`, meaning it will be resolved via all interfaces it implements.
*   `SingleInstance()` ensures that only one instance of the registered type is created and reused across all requests.
*   `PreserveExistingDefaults()` ensures that if a type was already registered with a specific lifetime or as a default, those settings are maintained.
*   A `Console.WriteLine` statement is included for debugging purposes, indicating when a type matches the convention and its corresponding interface. This might be removed in production builds.

<!-- END_METHOD: UsingDefaultImplementationConvention -->

## Usage Examples

### Registering Services with the Convention

This extension method is typically used when registering types from an assembly with Autofac. It automates the process of mapping interfaces to their concrete implementations when a clear naming convention is followed.

```csharp
using Autofac;
using EdFi.Tools.ApiPublisher.Core.Registration; // Assuming this extension is in this namespace

// Assume 'builder' is an Autofac ContainerBuilder and 'apiPublisherCoreAssembly' is the assembly to scan
var builder = new ContainerBuilder();

builder.RegisterAssemblyTypes(apiPublisherCoreAssembly)
    .Where(type => type.Namespace != null && type.Namespace.StartsWith("EdFi.Tools.ApiPublisher.Core")) // Example: Filter by namespace
    .UsingDefaultImplementationConvention();

// The container can now resolve services based on their interfaces,
// e.g., IMyService will resolve to MyService if MyService implements IMyService.
```

## Relationships

### Depends On

*   `Autofac.Builder.IRegistrationBuilder<object, Autofac.Features.Scanning.ScanningActivatorData, Autofac.Builder.DynamicRegistrationStyle>`: The core Autofac interface this extension method operates on.
*   `Autofac.Features.Scanning.ScanningActivatorData`: Data associated with scanning types in Autofac.
*   `Autofac.Builder.DynamicRegistrationStyle`: The registration style used by Autofac.
*   `System.Type.GetInterface(string)`: Used to check for the existence of an interface matching the convention.
*   `System.Console.WriteLine`: Used for diagnostic output.

### Used By

*   This is an extension method, so it is used by any code that calls it on an `IRegistrationBuilder` instance. It's typically found in assembly scanning registration logic within Autofac configurations.

### See Also

*   [`[Version]`](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)
*   [`[using]`](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)