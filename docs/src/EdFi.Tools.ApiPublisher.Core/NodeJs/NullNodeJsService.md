# NullNodeJsService

**Purpose**: A placeholder implementation of the `INodeJSService` interface that throws `NotImplementedException` for all its methods.
**Architectural Role**: Service (Stub/Mock)
**Design Patterns**: Null Object Pattern
**Key Responsibilities**:
- Provides a non-functional implementation of the `INodeJSService` interface.
- Allows for scenarios where Node.js execution is not required or desired, preventing runtime errors from missing implementations.

## TECHNICAL DETAILS

### Dependencies
This class implements the `INodeJSService` interface from the `Jering.Javascript.NodeJS` NuGet package.

### Thread Safety
This class is not thread-safe as it is intended to be a stub and does not manage any shared state.

## API REFERENCE

### Method Summary
| Method | Description |
|---|---|
| `Dispose()` | Disposes of the object. |
| `InvokeFromFileAsync<T>(string modulePath, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())` | Invokes a Node.js module from a file asynchronously and returns a result of type `T`. |
| `InvokeFromFileAsync(string modulePath, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())` | Invokes a Node.js module from a file asynchronously. |
| `InvokeFromStringAsync<T>(string moduleString, string cacheIdentifier = null, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())` | Invokes a Node.js module from a string asynchronously and returns a result of type `T`. |
| `InvokeFromStringAsync(string moduleString, string cacheIdentifier = null, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())` | Invokes a Node.js module from a string asynchronously. |
| `InvokeFromStringAsync<T>(Func<string> moduleFactory, string cacheIdentifier, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())` | Invokes a Node.js module from a factory function that returns a string asynchronously and returns a result of type `T`. |
| `InvokeFromStringAsync(Func<string> moduleFactory, string cacheIdentifier, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())` | Invokes a Node.js module from a factory function that returns a string asynchronously. |
| `InvokeFromStreamAsync<T>(Stream moduleStream, string cacheIdentifier = null, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())` | Invokes a Node.js module from a stream asynchronously and returns a result of type `T`. |
| `InvokeFromStreamAsync(Stream moduleStream, string cacheIdentifier = null, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())` | Invokes a Node.js module from a stream asynchronously. |
| `InvokeFromStreamAsync<T>(Func<Stream> moduleFactory, string cacheIdentifier, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())` | Invokes a Node.js module from a factory function that returns a stream asynchronously and returns a result of type `T`. |
| `InvokeFromStreamAsync(Func<Stream> moduleFactory, string cacheIdentifier, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())` | Invokes a Node.js module from a factory function that returns a stream asynchronously. |
| `TryInvokeFromCacheAsync<T>(string cacheIdentifier, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())` | Attempts to invoke a Node.js module from cache asynchronously and returns a result of type `T` along with a success flag. |
| `TryInvokeFromCacheAsync(string cacheIdentifier, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())` | Attempts to invoke a Node.js module from cache asynchronously and returns a success flag. |
| `MoveToNewProcess()` | Moves the Node.js service to a new process. |
| `INodeJSService.MoveToNewProcessAsync()` | Moves the Node.js service to a new process asynchronously. |

## METHOD DOCUMENTATION

### `Dispose()`
<!-- METHOD: Dispose -->

**Purpose**: Disposes of the object.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| None | | |

**Returns**: `void` - This method does not return a value.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// nodeJsService.Dispose();
```

**Notes**:
- This method is part of the `IDisposable` interface but is not implemented in this null object.

<!-- END_METHOD: Dispose -->

### `InvokeFromFileAsync<T>(string modulePath, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())`
<!-- METHOD: InvokeFromFileAsync -->

**Purpose**: Invokes a Node.js module from a file asynchronously and returns a result of type `T`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| modulePath | `string` | The absolute or relative path to the Node.js module file. |
| exportName | `string` | The name of the exported function to invoke. If not specified, the default export will be invoked. |
| args | `object[]` | An array of arguments to pass to the exported function. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task<T>` - A task that represents the asynchronous operation, containing the result of type `T`.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// var result = await nodeJsService.InvokeFromFileAsync<string>("path/to/module.js", "myFunction");
```

**Notes**:
- This method is intended to be a stub and will not execute any Node.js code.

<!-- END_METHOD: InvokeFromFileAsync -->

### `InvokeFromFileAsync(string modulePath, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())`
<!-- METHOD: InvokeFromFileAsync -->

**Purpose**: Invokes a Node.js module from a file asynchronously.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| modulePath | `string` | The absolute or relative path to the Node.js module file. |
| exportName | `string` | The name of the exported function to invoke. If not specified, the default export will be invoked. |
| args | `object[]` | An array of arguments to pass to the exported function. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task` - A task that represents the asynchronous operation.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// await nodeJsService.InvokeFromFileAsync("path/to/module.js", "myFunction");
```

**Notes**:
- This method is intended to be a stub and will not execute any Node.js code.

<!-- END_METHOD: InvokeFromFileAsync -->

### `InvokeFromStringAsync<T>(string moduleString, string cacheIdentifier = null, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())`
<!-- METHOD: InvokeFromStringAsync -->

**Purpose**: Invokes a Node.js module from a string asynchronously and returns a result of type `T`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| moduleString | `string` | The Node.js module code as a string. |
| cacheIdentifier | `string` | An identifier for caching the module. |
| exportName | `string` | The name of the exported function to invoke. If not specified, the default export will be invoked. |
| args | `object[]` | An array of arguments to pass to the exported function. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task<T>` - A task that represents the asynchronous operation, containing the result of type `T`.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// var result = await nodeJsService.InvokeFromStringAsync<int>("module.exports = () => 42;", null, "default");
```

**Notes**:
- This method is intended to be a stub and will not execute any Node.js code.

<!-- END_METHOD: InvokeFromStringAsync -->

### `InvokeFromStringAsync(string moduleString, string cacheIdentifier = null, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())`
<!-- METHOD: InvokeFromStringAsync -->

**Purpose**: Invokes a Node.js module from a string asynchronously.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| moduleString | `string` | The Node.js module code as a string. |
| cacheIdentifier | `string` | An identifier for caching the module. |
| exportName | `string` | The name of the exported function to invoke. If not specified, the default export will be invoked. |
| args | `object[]` | An array of arguments to pass to the exported function. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task` - A task that represents the asynchronous operation.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// await nodeJsService.InvokeFromStringAsync("module.exports = () => {};", "myCacheKey");
```

**Notes**:
- This method is intended to be a stub and will not execute any Node.js code.

<!-- END_METHOD: InvokeFromStringAsync -->

### `InvokeFromStringAsync<T>(Func<string> moduleFactory, string cacheIdentifier, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())`
<!-- METHOD: InvokeFromStringAsync -->

**Purpose**: Invokes a Node.js module from a factory function that returns a string asynchronously and returns a result of type `T`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| moduleFactory | `Func<string>` | A function that returns the Node.js module code as a string. |
| cacheIdentifier | `string` | An identifier for caching the module. |
| exportName | `string` | The name of the exported function to invoke. If not specified, the default export will be invoked. |
| args | `object[]` | An array of arguments to pass to the exported function. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task<T>` - A task that represents the asynchronous operation, containing the result of type `T`.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// Func<string> moduleFactory = () => "module.exports = { greet: (name) => `Hello, ${name}!` };";
// var result = await nodeJsService.InvokeFromStringAsync<string>(moduleFactory, "greetingCache", "greet", new object[] { "World" });
```

**Notes**:
- This method is intended to be a stub and will not execute any Node.js code.

<!-- END_METHOD: InvokeFromStringAsync -->

### `InvokeFromStringAsync(Func<string> moduleFactory, string cacheIdentifier, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())`
<!-- METHOD: InvokeFromStringAsync -->

**Purpose**: Invokes a Node.js module from a factory function that returns a string asynchronously.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| moduleFactory | `Func<string>` | A function that returns the Node.js module code as a string. |
| cacheIdentifier | `string` | An identifier for caching the module. |
| exportName | `string` | The name of the exported function to invoke. If not specified, the default export will be invoked. |
| args | `object[]` | An array of arguments to pass to the exported function. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task` - A task that represents the asynchronous operation.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// Func<string> moduleFactory = () => "module.exports = () => {};";
// await nodeJsService.InvokeFromStringAsync(moduleFactory, "myCacheKey");
```

**Notes**:
- This method is intended to be a stub and will not execute any Node.js code.

<!-- END_METHOD: InvokeFromStringAsync -->

### `InvokeFromStreamAsync<T>(Stream moduleStream, string cacheIdentifier = null, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())`
<!-- METHOD: InvokeFromStreamAsync -->

**Purpose**: Invokes a Node.js module from a stream asynchronously and returns a result of type `T`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| moduleStream | `Stream` | A stream containing the Node.js module code. |
| cacheIdentifier | `string` | An identifier for caching the module. |
| exportName | `string` | The name of the exported function to invoke. If not specified, the default export will be invoked. |
| args | `object[]` | An array of arguments to pass to the exported function. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task<T>` - A task that represents the asynchronous operation, containing the result of type `T`.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// using (var stream = new MemoryStream(System.Text.Encoding.UTF8.GetBytes("module.exports = () => 123;")))
// {
//     var result = await nodeJsService.InvokeFromStreamAsync<int>(stream, "myStreamCache");
// }
```

**Notes**:
- This method is intended to be a stub and will not execute any Node.js code.

<!-- END_METHOD: InvokeFromStreamAsync -->

### `InvokeFromStreamAsync(Stream moduleStream, string cacheIdentifier = null, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())`
<!-- METHOD: InvokeFromStreamAsync -->

**Purpose**: Invokes a Node.js module from a stream asynchronously.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| moduleStream | `Stream` | A stream containing the Node.js module code. |
| cacheIdentifier | `string` | An identifier for caching the module. |
| exportName | `string` | The name of the exported function to invoke. If not specified, the default export will be invoked. |
| args | `object[]` | An array of arguments to pass to the exported function. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task` - A task that represents the asynchronous operation.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// using (var stream = new MemoryStream(System.Text.Encoding.UTF8.GetBytes("module.exports = () => {};")))
// {
//     await nodeJsService.InvokeFromStreamAsync(stream, "myStreamCache");
// }
```

**Notes**:
- This method is intended to be a stub and will not execute any Node.js code.

<!-- END_METHOD: InvokeFromStreamAsync -->

### `InvokeFromStreamAsync<T>(Func<Stream> moduleFactory, string cacheIdentifier, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())`
<!-- METHOD: InvokeFromStreamAsync -->

**Purpose**: Invokes a Node.js module from a factory function that returns a stream asynchronously and returns a result of type `T`.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| moduleFactory | `Func<Stream>` | A function that returns a stream containing the Node.js module code. |
| cacheIdentifier | `string` | An identifier for caching the module. |
| exportName | `string` | The name of the exported function to invoke. If not specified, the default export will be invoked. |
| args | `object[]` | An array of arguments to pass to the exported function. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task<T>` - A task that represents the asynchronous operation, containing the result of type `T`.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// Func<Stream> streamFactory = () => new MemoryStream(System.Text.Encoding.UTF8.GetBytes("module.exports = { getValue: () => 99 };"));
// var result = await nodeJsService.InvokeFromStreamAsync<int>(streamFactory, "streamFactoryCache", "getValue");
```

**Notes**:
- This method is intended to be a stub and will not execute any Node.js code.

<!-- END_METHOD: InvokeFromStreamAsync -->

### `InvokeFromStreamAsync(Func<Stream> moduleFactory, string cacheIdentifier, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())`
<!-- METHOD: InvokeFromStreamAsync -->

**Purpose**: Invokes a Node.js module from a factory function that returns a stream asynchronously.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| moduleFactory | `Func<Stream>` | A function that returns a stream containing the Node.js module code. |
| cacheIdentifier | `string` | An identifier for caching the module. |
| exportName | `string` | The name of the exported function to invoke. If not specified, the default export will be invoked. |
| args | `object[]` | An array of arguments to pass to the exported function. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task` - A task that represents the asynchronous operation.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// Func<Stream> streamFactory = () => new MemoryStream(System.Text.Encoding.UTF8.GetBytes("module.exports = () => {};"));
// await nodeJsService.InvokeFromStreamAsync(streamFactory, "streamFactoryCache");
```

**Notes**:
- This method is intended to be a stub and will not execute any Node.js code.

<!-- END_METHOD: InvokeFromStreamAsync -->

### `TryInvokeFromCacheAsync<T>(string cacheIdentifier, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())`
<!-- METHOD: TryInvokeFromCacheAsync -->

**Purpose**: Attempts to invoke a Node.js module from cache asynchronously and returns a result of type `T` along with a success flag.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| cacheIdentifier | `string` | The identifier of the cached module. |
| exportName | `string` | The name of the exported function to invoke. If not specified, the default export will be invoked. |
| args | `object[]` | An array of arguments to pass to the exported function. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task<(bool, T)>` - A task that represents the asynchronous operation, containing a tuple where the first element is a boolean indicating success and the second element is the result of type `T`.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// var (success, result) = await nodeJsService.TryInvokeFromCacheAsync<int>("cachedModuleId");
```

**Notes**:
- This method is intended to be a stub and will not execute any Node.js code.

<!-- END_METHOD: TryInvokeFromCacheAsync -->

### `TryInvokeFromCacheAsync(string cacheIdentifier, string exportName = null, object[] args = null, CancellationToken cancellationToken = new CancellationToken())`
<!-- METHOD: TryInvokeFromCacheAsync -->

**Purpose**: Attempts to invoke a Node.js module from cache asynchronously and returns a success flag.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| cacheIdentifier | `string` | The identifier of the cached module. |
| exportName | `string` | The name of the exported function to invoke. If not specified, the default export will be invoked. |
| args | `object[]` | An array of arguments to pass to the exported function. |
| cancellationToken | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task<bool>` - A task that represents the asynchronous operation, containing a boolean indicating success.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// var success = await nodeJsService.TryInvokeFromCacheAsync("cachedModuleId");
```

**Notes**:
- This method is intended to be a stub and will not execute any Node.js code.

<!-- END_METHOD: TryInvokeFromCacheAsync -->

### `MoveToNewProcess()`
<!-- METHOD: MoveToNewProcess -->

**Purpose**: Moves the Node.js service to a new process.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| None | | |

**Returns**: `void` - This method does not return a value.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// nodeJsService.MoveToNewProcess();
```

**Notes**:
- This method is intended to be a stub and will not perform any action.

<!-- END_METHOD: MoveToNewProcess -->

### `INodeJSService.MoveToNewProcessAsync()`
<!-- METHOD: MoveToNewProcessAsync -->

**Purpose**: Moves the Node.js service to a new process asynchronously.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| None | | |

**Returns**: `ValueTask` - A task that represents the asynchronous operation.

**Throws**:
- `NotImplementedException`: Always thrown as this is a null object implementation.

**Example**:
```csharp
// This method will always throw an exception.
// var nodeJsService = new NullNodeJsService();
// await ((INodeJSService)nodeJsService).MoveToNewProcessAsync();
```

**Notes**:
- This method is intended to be a stub and will not perform any action.

<!-- END_METHOD: MoveToNewProcessAsync -->

## USAGE EXAMPLES

### Basic Instantiation
The `NullNodeJsService` is typically used in scenarios where a real `INodeJSService` is not available or not desired. This is common in unit testing or when a feature that relies on Node.js execution is conditionally disabled.

```csharp
// In a unit test, you might mock the INodeJSService
var mockNodeJsService = new NullNodeJsService();

// Or inject it when Node.js execution is not needed
// public class MyService
// {
//     private readonly INodeJSService _nodeJsService;
//
//     public MyService(INodeJSService nodeJsService)
//     {
//         _nodeJsService = nodeJsService;
//     }
//
//     public async Task DoSomethingAsync()
//     {
//         // If _nodeJsService is a NullNodeJsService, these calls will throw NotImplementedException
//         // await _nodeJsService.InvokeFromFileAsync("some_script.js");
//     }
// }
```

### Conditional Node.js Execution
This class allows for conditional execution of Node.js code. If Node.js is not configured or enabled, an instance of `NullNodeJsService` can be used to satisfy the `INodeJSService` dependency without causing errors.

```csharp
INodeJSService nodeJsService;
if (Configuration.NodeJsEnabled)
{
    nodeJsService = new NodeJSService(); // Assuming NodeJSService is the real implementation
}
else
{
    nodeJsService = new NullNodeJsService();
}

// Now, nodeJsService can be used safely, knowing that if it's NullNodeJsService,
// any calls to its invoke methods will throw NotImplementedException,
// which might be handled or expected in this non-Node.js execution path.
```

## RELATIONSHIPS

### Depends On
- `Jering.Javascript.NodeJS.INodeJSService`: This class implements the interface provided by the `Jering.Javascript.NodeJS` library.

### Used By
- This class is typically used as a dependency injection substitute or mock in place of a concrete `INodeJSService` implementation. Specific classes that would use it are those that require an `INodeJSService` but might not need to execute Node.js code in certain environments or configurations.

### See Also
- `[NodeJSService](docs\src\EdFi.Tools.ApiPublisher.Core\NodeJs\NodeJSService.md)`: The concrete implementation of `INodeJSService` that actually executes Node.js code.