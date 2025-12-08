# NodeJsRemediationsModule

**Purpose**: This module configures the dependency injection container to support Node.js execution for remediations, either by enabling the Node.js service or providing a null implementation if no remediation script is configured.

**Architectural Role**: Dependency Injection Module / Configuration

**Design Patterns**: Dependency Injection

**Key Responsibilities**:
* Conditionally registers Node.js services based on configuration.
* Configures Node.js service options for concurrency.
* Provides a null object implementation for Node.js services when not in use.

## TECHNICAL DETAILS

### Dependencies

* **Autofac**: Used for dependency injection container configuration.
* **Autofac.Extensions.DependencyInjection**: Integrates Autofac with Microsoft's `IServiceCollection`.
* **EdFi.Tools.ApiPublisher.Core.NodeJs**: Contains the `INodeJSService` and `NullNodeJsService` interfaces and implementations.
* **Jering.Javascript.NodeJS**: The core library for executing JavaScript in Node.js.
* **Microsoft.Extensions.Configuration**: Used to read configuration values.
* **Microsoft.Extensions.DependencyInjection**: Used to build the service collection.

### Configuration

This module reads the `Options:RemediationsScriptFile` setting from the application's configuration. If this value is present and not empty, Node.js services are configured. Otherwise, a `NullNodeJsService` is registered.

### Thread Safety

The module itself is not directly involved in runtime operations that would require explicit thread safety considerations. The thread safety of the registered `INodeJSService` implementations would depend on their respective implementations. The `OutOfProcessNodeJSServiceOptions` are configured once during module loading.

## API REFERENCE

### `Load` Method Summary

| Method Name | Description |
|---|---|
| `Load` | Loads the module's services into the Autofac container. |

## METHOD DOCUMENTATION

### `Load(ContainerBuilder builder)`
<!-- METHOD: Load -->

**Purpose**: Loads the module's services into the Autofac container, conditionally registering Node.js support based on configuration.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| builder | `ContainerBuilder` | The Autofac container builder to which services will be added. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- `ArgumentNullException`: If the `builder` parameter is null.

**Example**:
```csharp
// Assuming 'builder' is an instance of Autofac.ContainerBuilder
var module = new NodeJsRemediationsModule(configuration);
module.Load(builder);
```

**Notes**:
- This method is part of the Autofac `Module` base class and is called automatically when the container is built.
- It reads the `Options:RemediationsScriptFile` from the `_initialConfiguration`.
- If `RemediationsScriptFile` is configured, it adds `NodeJS` support and configures `OutOfProcessNodeJSServiceOptions` for multi-process concurrency.
- If `RemediationsScriptFile` is not configured, it registers a `NullNodeJsService` as a singleton.
- The `ServiceCollection` is populated into the `ContainerBuilder` using `builder.Populate(services)`.

<!-- END_METHOD: Load -->

## USAGE EXAMPLES

### Basic Module Registration

This module is typically registered during the application's startup process when configuring the dependency injection container.

```csharp
// In your application's startup code (e.g., Program.cs or Startup.cs)

// Assuming 'configuration' is an instance of IConfigurationRoot
var builder = new ContainerBuilder();

// Register other services...

// Register the NodeJsRemediationsModule
builder.RegisterModule(new NodeJsRemediationsModule(configuration));

// Build the container
var container = builder.Build();

// Resolve services from the container...
```

## RELATIONSHIPS

### Depends On
* [`Module`](https://autofac.org/api/Autofac.Module.html) - Base class for Autofac modules.
* [`IConfigurationRoot`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.iconfigurationroot) - Interface for accessing application configuration.
* [`ServiceCollection`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.servicecollection) - Represents a collection of service descriptors.
* [`AddNodeJS()`](https://jering.github.io/Jering.Javascript.NodeJS/api/Jering.Javascript.NodeJS.NodeJSDependencyInjectionExtensions.html#Jering_Javascript_NodeJS_NodeJSDependencyInjectionExtensions_AddNodeJS_Microsoft_Extensions_DependencyInjection_IServiceCollection_) - Extension method to add Node.js services.
* [`Configure<T>()`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.dependencyinjection.optionsconfigurationextensions.configure) - Extension method to configure options.
* [`OutOfProcessNodeJSServiceOptions`](https://jering.github.io/Jering.Javascript.NodeJS/api/Jering.Javascript.NodeJS.OutOfProcessNodeJSServiceOptions.html) - Options for configuring the out-of-process Node.js service.
* [`Concurrency`](https://jering.github.io/Jering.Javascript.NodeJS/api/Jering.Javascript.NodeJS.Concurrency.html) - Enum for specifying Node.js concurrency.
* [`AddSingleton<TService>()`](https://autofac.org/api/Autofac.RegistrationExtensions.html#Autofac_RegistrationExtensions_RegisterSingleton__1_Autofac_IRegistrationBuilder___0___Autofac_IRegistrationBuilder___0___) - Autofac method to register a singleton service.
* [`INodeJSService`](docs\src\EdFi.Tools.ApiPublisher.Core\NodeJs\INodeJSService.md) - Interface for Node.js service.
* [`NullNodeJsService`](docs\src\EdFi.Tools.ApiPublisher.Core\NodeJs\NullNodeJsService.md) - A null object implementation of `INodeJSService`.
* [`Populate()`](https://autofac.org/api/Autofac.ContainerBuilder.html#Autofac_ContainerBuilder_Populate_Microsoft_Extensions_DependencyInjection_IServiceCollection_) - Autofac method to populate the container from an `IServiceCollection`.

### Used By
* This module is typically used by the application's main startup or composition root.

### See Also
* [`NullNodeJsService`](docs\src\EdFi.Tools.ApiPublisher.Core\NodeJs\NullNodeJsService.md)
* [`INodeJSService`](docs\src\EdFi.Tools.ApiPublisher.Core\NodeJs\INodeJSService.md)