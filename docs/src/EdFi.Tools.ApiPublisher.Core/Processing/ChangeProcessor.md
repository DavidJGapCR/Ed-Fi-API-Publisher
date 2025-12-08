# ChangeProcessor

**Purpose**: Orchestrates the processing of changes from a source API to a target API, handling upserts and deletes based on change versions and dependencies.
**Architectural Role**: Service
**Design Patterns**: Strategy (for different publishing stages), Dependency Injection
**Key Responsibilities**:
*   Retrieves the last processed change version from the source.
*   Manages the processing pipeline for resource upserts, including dependency management and parallel execution.
*   Validates the overall success of the processing operation, ensuring all tasks completed and no unrecoverable errors occurred.

## TECHNICAL DETAILS

### Dependencies

The `ChangeProcessor` class relies on several other components to perform its duties:

*   `ISourceConnectionDetails`: Provides connection details for the source API, including information about the last processed change version.
*   `ITargetConnectionDetails`: Provides connection details for the target API.
*   `IPublishingStageInitiator`: An interface responsible for initiating processing for different publishing stages (e.g., upserts).
*   `IErrorPublisher`: Handles the publishing of errors encountered during processing.
*   `ISourceCurrentChangeVersionProvider`: Provides the current change version from the source.
*   `IEdFiVersionsChecker`: Used to check compatibility with Ed-Fi versions.
*   `IResourceDependencyProvider`: Resolves dependencies between resources.
*   `ISourceCapabilities`: Provides information about the capabilities of the source API.
*   `ISourceIsolationApplicator`: Applies source isolation rules.
*   `IChangeVersionProcessedWriter`: Writes the last processed change version to the target.
*   `PublishErrorsBlocksFactory`: A factory for creating blocks that publish errors.
*   `ChangeProcessorConfiguration`: Configuration settings for the change processor.
*   `Options`: General options for the API publisher.
*   `AuthorizationFailureHandling`: Configuration for handling authorization failures.
*   `ChangeWindow`: Defines the window of changes to process.
*   `EdFiApiConstants`: Constants related to Ed-Fi API.
*   `Conventions`: Helper class for API conventions.
*   `IFinalizationActivity`: Activities to perform after processing is complete.
*   `ILogger`: For logging information and errors.
*   `ResourcePathHelper`: Utility for resource path manipulation.

### Configuration

The `ChangeProcessor` is configured via `ChangeProcessorConfiguration` and `Options` objects, which dictate aspects like:
*   Maximum degree of parallelism for resource processing.
*   How to handle authorization failures.
*   The specific change window to process.

### Error Handling

The `ChangeProcessor` integrates with `IErrorPublisher` to capture and report errors. It also performs a final check (`EnsureProcessingWasSuccessful`) to determine if any critical tasks failed or if unrecoverable errors occurred. If processing is not successful, an exception is thrown, and the last change version is not updated.

### Performance Considerations

The `MaxDegreeOfParallelismForResourceProcessing` option in `Options` directly impacts the performance by controlling how many resources can be processed concurrently. The use of `SemaphoreSlim` ensures that this parallelism is managed effectively.

### Thread Safety

The `ChangeProcessor` is designed to be thread-safe. It uses `SemaphoreSlim` to manage concurrent access to resources during processing.

## API REFERENCE

### `GetLastChangeVersionProcessed`
<!-- METHOD: GetLastChangeVersionProcessed -->

**Purpose**: Retrieves the last change version that was successfully processed for the current connection. It prioritizes an explicitly provided value, then falls back to a pre-configured value based on the target name.

**Parameters**:
None

**Returns**: `long` - The last processed change version.

**Notes**:
- This method is internal and used to determine the starting point for change processing.

<!-- END_METHOD: GetLastChangeVersionProcessed -->

### `ProcessUpsertsToCompletion`
<!-- METHOD: ProcessUpsertsToCompletion -->

**Purpose**: Processes all resource upserts within a given `ChangeWindow` to completion, respecting parallelism limits and dependency order.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| postDependenciesByResourcePath | `IDictionary<string, string[]>` | A dictionary mapping resource paths to their dependent resource paths, defining the order of operations. |
| options | `Options` | Configuration options for the API publisher, including parallelism settings. |
| authorizationFailureHandling | `AuthorizationFailureHandling[]` | An array specifying how to handle authorization failures. |
| changeWindow | `ChangeWindow` | The window of changes to be processed. |
| errorPublishingBlock | `ITargetBlock<ErrorItemMessage>` | A target block for publishing error messages. |
| javascriptModuleFactory | `Func<string>` | A factory function to create JavaScript modules for custom processing logic. |
| cancellationToken | `CancellationToken` | A token to signal cancellation of the operation. |

**Returns**: `TaskStatus[]` - An array of `TaskStatus` objects, one for each upsert task, indicating their completion status.

**Throws**:
- `OperationCanceledException`: If the operation is cancelled via the `cancellationToken`.

**Notes**:
- This method sets up a `SemaphoreSlim` to control the degree of parallelism for resource processing.
- It initiates the upsert processing stage and then waits for all upsert tasks to complete.

<!-- END_METHOD: ProcessUpsertsToCompletion -->

### `EnsureProcessingWasSuccessful`
<!-- METHOD: EnsureProcessingWasSuccessful -->

**Purpose**: Validates that all processing stages (key changes, upserts, deletes) completed successfully and that no unrecoverable errors occurred.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| keyChangeTaskStatuses | `TaskStatus[]` | An array of task statuses for key change processing. |
| postTaskStatuses | `TaskStatus[]` | An array of task statuses for upsert processing. |
| deleteTaskStatuses | `TaskStatus[]` | An array of task statuses for delete processing. |

**Returns**: `void`

**Throws**:
- `Exception`: If any processing stage did not complete successfully or if there were unrecoverable errors.

**Notes**:
- This method checks the number of published errors and the completion status of tasks in each processing stage.
- If any stage failed or errors were found, it logs the issues and throws a general `Exception` indicating that processing did not complete successfully. The last change version will not be updated in such cases.

<!-- END_METHOD: EnsureProcessingWasSuccessful -->

## USAGE EXAMPLES

### Processing Upserts

This example demonstrates how to initiate the processing of resource upserts.

```csharp
// Assuming 'changeProcessor' is an instance of ChangeProcessor
// and all necessary dependencies are injected.

var options = new Options { MaxDegreeOfParallelismForResourceProcessing = 5 };
var changeWindow = new ChangeWindow(DateTime.UtcNow.AddDays(-1), DateTime.UtcNow);
var authorizationFailures = new AuthorizationFailureHandling[] { AuthorizationFailureHandling.Fail };
var errorPublishingBlock = new BufferBlock<ErrorItemMessage>(new DataflowBlockOptions { MaxDegreeOfParallelism = 1 });
Func<string> jsFactory = () => "return 'some_js_module';";

// Assume postDependenciesByResourcePath is populated with resource dependencies
var postDependenciesByResourcePath = new Dictionary<string, string[]>();
// ... populate postDependenciesByResourcePath ...

var cancellationToken = CancellationToken.None;

try
{
    var postTaskStatuses = changeProcessor.ProcessUpsertsToCompletion(
        postDependenciesByResourcePath,
        options,
        authorizationFailures,
        changeWindow,
        errorPublishingBlock,
        jsFactory,
        cancellationToken);

    // Further processing or logging based on postTaskStatuses
    Console.WriteLine($"Upsert processing completed with {postTaskStatuses.Length} tasks.");
}
catch (Exception ex)
{
    Console.WriteLine($"An error occurred during upsert processing: {ex.Message}");
}
```

### Ensuring Processing Success

This example shows how `EnsureProcessingWasSuccessful` might be called after all processing stages have completed.

```csharp
// Assuming 'changeProcessor' is an instance of ChangeProcessor
// and 'keyChangeStatuses', 'postStatuses', 'deleteStatuses' are populated TaskStatus arrays.

var keyChangeStatuses = new TaskStatus[] { TaskStatus.RanToCompletion, TaskStatus.Faulted };
var postStatuses = new TaskStatus[] { TaskStatus.RanToCompletion };
var deleteStatuses = new TaskStatus[] { TaskStatus.RanToCompletion };

try
{
    changeProcessor.EnsureProcessingWasSuccessful(keyChangeStatuses, postStatuses, deleteStatuses);
    Console.WriteLine("Processing completed successfully.");
}
catch (Exception ex)
{
    Console.WriteLine($"Processing failed: {ex.Message}");
    // The last change version will not be updated.
}
```

## RELATIONSHIPS

### Depends On
*   `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`: Used to initiate processing for different stages like upserts.
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Likely used for version comparisons or manipulations.
*   `[IErrorPublisher](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IErrorPublisher.md)`: To report and track errors during processing.
*   `[ResourcePathHelper](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\ResourcePathHelper.md)`: For utility operations on resource paths.
*   `[IChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IChangeVersionProcessedWriter.md)`: To persist the last processed change version.
*   `[IEdFiVersionsChecker](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\IEdFiVersionsChecker.md)`: To ensure compatibility with Ed-Fi API versions.
*   `[ISourceCurrentChangeVersionProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceCurrentChangeVersionProvider.md)`: To fetch the current change version from the source.
*   `[AuthorizationFailureHandling](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Configuration for handling authorization failures.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: General configuration options for the publisher.
*   `[ChangeWindow](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeWindow.md)`: Defines the time window for processing changes.
*   `[EdFiApiConstants](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\EdFiApiConstants.md)`: Contains constants related to the Ed-Fi API.
*   `[Conventions](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Conventions.md)`: Helper class for API conventions.
*   `[IFinalizationActivity](docs\src\EdFi.Tools.ApiPublisher.Core\Finalization\IFinalizationActivity.md)`: Represents activities to be performed after the main processing.
*   `[ISourceCapabilities](docs\src\EdFi.Tools.ApiPublisher.Core\Capabilities\ISourceCapabilities.md)`: To query capabilities of the source API.
*   `[StreamingPagesItem](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingPagesItem.md)`: Represents a page of items being streamed for processing.
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely used within the context of streaming resource processing.
*   `[ISourceIsolationApplicator](docs\src\EdFi.Tools.ApiPublisher.Core\Isolation\ISourceIsolationApplicator.md)`: To apply source isolation rules.
*   `[ISourceConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ISourceConnectionDetails.md)`: Provides details about the source API connection.
*   `[ITargetConnectionDetails](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ITargetConnectionDetails.md)`: Provides details about the target API connection.
*   `[ErrorItemMessage](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Messages\ErrorItemMessage.md)`: Represents a message containing error information.
*   `[PublishErrorsBlocksFactory](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\Blocks\PublishErrorsBlocksFactory.md)`: Factory for creating blocks that publish errors.
*   `[IResourceDependencyProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Dependencies\IResourceDependencyProvider.md)`: To resolve dependencies between different API resources.
*   `[ChangeProcessorConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ChangeProcessorConfiguration.md)`: Configuration specific to the change processor.
*   `ILogger`: For logging diagnostic information and errors.
*   `SemaphoreSlim`: For managing concurrency and limiting the degree of parallel processing.
*   `TaskStatus`: Represents the status of a task.
*   `CancellationToken`: For cooperative cancellation of operations.
*   `IDictionary<string, string[]>`: Used for dependency mapping.
*   `Func<string>`: Used for creating JavaScript modules.
*   `ITargetBlock<ErrorItemMessage>`: Used as a destination for error messages.

### Used By
*   `[ApiPublisherService](docs\src\EdFi.Tools.ApiPublisher.Core\Services\ApiPublisherService.md)`: Likely uses `ChangeProcessor` to orchestrate the overall publishing process.

### See Also
*   `[IPublishingStageInitiator](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IPublishingStageInitiator.md)`: Interface for initiating different processing stages.
*   `[ChangeWindow](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeWindow.md)`: Represents a defined period for change processing.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: General configuration for the API publisher.

---

# ChangeProcessor Class

**Purpose**: Processes changes for API publishing, managing resource streaming and dependencies.
**Architectural Role**: Service
**Design Patterns**: Observer (implicitly through task completion), Strategy (for different processing stages)
**Key Responsibilities**:
* Manages the asynchronous streaming of resources, waiting for individual resource processing to complete.
* Tracks dependencies between resources to ensure correct processing order.
* Provides progress updates and logs detailed information about the streaming process.
* Handles potential task failures during streaming.

# TECHNICAL DETAILS

## Dependencies

* **`ILogger`**: Used for logging information, warnings, and errors throughout the processing lifecycle.
* **`Options`**: Configuration settings that influence the behavior of the streaming process, such as wait durations.
* **`SemaphoreSlim`**: Used to control the concurrency of processing operations, limiting the number of simultaneous resource streams.
* **`StreamingPagesItem`**: Represents an item being streamed, containing its completion task and dependency information.
* **`Task`**: Used extensively for asynchronous operations and waiting for completion.

## Error Handling

The `WaitForResourceStreamingToComplete` method explicitly checks for faulted tasks during the `Task.WaitAny` operation. If a task is faulted, it logs a fatal error message including the resource path and the exception details. It also includes a `try-catch` block around the `processingSemaphore.Release()` call to gracefully handle potential exceptions during semaphore release, logging them as warnings.

## Performance Considerations

The method uses `Task.WaitAny` to efficiently wait for multiple asynchronous operations to complete. The `options.StreamingPagesWaitDurationSeconds` parameter controls the polling interval, which can impact responsiveness and resource utilization. The logging of detailed progress information can also contribute to I/O overhead, especially in high-volume scenarios.

## Thread Safety

The `WaitForResourceStreamingToComplete` method appears to be designed for use within a single thread or managed by a higher-level concurrency control mechanism. While it uses `SemaphoreSlim` to manage concurrency of *processing slots*, the internal state of `streamingPagesByResourcePath` and `completedStreamingPagesByResourcePath` is modified within the loop. If this method were to be called concurrently by multiple threads on the same instance, synchronization mechanisms would be required to protect these shared data structures.

# API REFERENCE

## Method Summary

| Method Name | Description |
|---|---|
| `WaitForResourceStreamingToComplete` | Asynchronously waits for multiple resource streaming operations to complete, managing dependencies and concurrency. |

# METHOD DOCUMENTATION

### `TaskStatus[] WaitForResourceStreamingToComplete(string activityDescription, IDictionary<string, StreamingPagesItem> streamingPagesByResourcePath, SemaphoreSlim processingSemaphore, Options options)`
<!-- METHOD: WaitForResourceStreamingToComplete -->

**Purpose**: Asynchronously waits for multiple resource streaming operations to complete, managing dependencies and concurrency. This method polls for completed tasks, logs progress, handles task failures, and releases processing slots as resources finish streaming.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `activityDescription` | `string` | A descriptive string for the current activity (e.g., "resource publishing"). Used in log messages. |
| `streamingPagesByResourcePath` | `IDictionary<string, StreamingPagesItem>` | A dictionary where keys are resource paths and values are `StreamingPagesItem` objects representing the streaming progress and completion tasks for each resource. This dictionary is modified in-place as resources complete. |
| `processingSemaphore` | `SemaphoreSlim` | A semaphore used to limit the number of concurrent processing operations. This semaphore is released when a streaming task completes. |
| `options` | `Options` | Configuration options, including the duration to wait between progress updates and the timeout for waiting on individual tasks. |

**Returns**: `TaskStatus[]` - An array of `TaskStatus` values indicating the completion status of each resource that was streamed.

**Throws**:
- `Exception`: Potentially any exception thrown by the underlying `Task.WaitAny` or semaphore operations, though specific exceptions are caught and logged as warnings.

**Example**:
```csharp
// Assuming 'streamingItems' is an IDictionary<string, StreamingPagesItem>
// and 'semaphore' is a SemaphoreSlim, and 'apiPublisherOptions' are loaded.
var statuses = await _changeProcessor.WaitForResourceStreamingToComplete(
    "initial data load",
    streamingItems,
    semaphore,
    apiPublisherOptions);
```

**Notes**:
- This method enters a loop that continues as long as there are items in `streamingPagesByResourcePath`.
- It periodically logs progress, detailing which resources are processing and which are waiting for dependencies.
- `Task.WaitAny` is used to efficiently wait for the earliest completion of any of the streaming tasks.
- Upon completion of a task, its status is recorded, the item is removed from the dictionary, and the `processingSemaphore` is released.
- Fatal errors during task execution are logged.

<!-- END_METHOD: WaitForResourceStreamingToComplete -->

# USAGE EXAMPLES

## Basic Usage

The `WaitForResourceStreamingToComplete` method is typically called internally by the `ChangeProcessor` after initiating multiple asynchronous streaming operations. It's part of a larger orchestration flow that ensures all resources are processed in the correct order and with controlled concurrency.

```csharp
// This is a conceptual example of how WaitForResourceStreamingToComplete might be used.
// The actual initiation of streaming tasks would happen elsewhere.

// Assume these are initialized elsewhere:
// private readonly ILogger _logger;
// private readonly Options _options;
// private readonly SemaphoreSlim _processingSemaphore;
// private readonly IDictionary<string, StreamingPagesItem> _streamingPagesByResourcePath;

// ... inside a method of ChangeProcessor ...

// Initiate streaming for multiple resources (this part is not shown in the provided snippet)
// For each resource, a StreamingPagesItem with a CompletionBlock containing a Task is added to _streamingPagesByResourcePath.

// Wait for all initiated streams to complete
TaskStatus[] completionStatuses = WaitForResourceStreamingToComplete(
    "resource streaming",
    _streamingPagesByResourcePath,
    _processingSemaphore,
    _options);

// Process the completionStatuses array as needed
```

# RELATIONSHIPS

## Depends On

* **`IDictionary<string, StreamingPagesItem>`**: Represents the collection of resources being streamed, each with its completion task and dependencies.
* **`SemaphoreSlim`**: Manages the concurrency of the streaming operations.
* **`Options`**: Provides configuration settings for the streaming process, such as wait durations.
* **`ILogger`**: Used for logging diagnostic and progress information.
* **`Task`**: Core .NET type for asynchronous operations, used here for `Task.WaitAny` and checking task status.
* **`DateTime`**: Used for time-based progress reporting.
* **`StringBuilder`**: Used for efficiently constructing log messages.
* **`StringComparer`**: Used for case-insensitive comparison of resource paths in the dictionary.
* **`LogEventLevel`**: Used to determine the appropriate logging level (Debug vs. Information).

## Used By

* **`ChangeProcessor`**: This method is a private helper method within the `ChangeProcessor` class, indicating it's an internal component of the change processing logic.

## See Also

* [`StreamingPagesItem`](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingPagesItem.md)
* [`Options`](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)
* [`SemaphoreSlim`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.semaphoreslim)
* [`Task.WaitAny`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.tasks.task.waitany)

---

# ChangeProcessor

**Purpose**: Orchestrates the processing of changes for Ed-Fi API resources, managing dependencies, error handling, and publishing stages.
**Architectural Role**: Service / Orchestrator
**Design Patterns**:
- **Dependency Injection**: Injected with various services and configurations to perform its tasks.
- **Pipeline/TPL Dataflow**: Utilizes `ITargetBlock<ErrorItemMessage>` for asynchronous error handling.
**Key Responsibilities**:
- Manages the flow of change processing, from fetching changes to publishing them.
- Handles resource dependencies and ensures correct processing order.
- Integrates with various publishing stages and error handling mechanisms.
- Configures and manages the processing pipeline based on provided settings.

## TECHNICAL DETAILS

### Dependencies

The `ChangeProcessor` relies on a comprehensive set of dependencies to fulfill its responsibilities. These include:

- **`IPublishingStageInitiator`**: To initiate and manage the various stages of the publishing process.
- **`Version`**: Likely used for version management and comparison of API resources.
- **`IErrorPublisher`**: To handle and publish any errors encountered during the change processing.
- **`ResourcePathHelper`**: To construct and manipulate resource URLs.
- **`IChangeVersionProcessedWriter`**: To record which change versions have been successfully processed.
- **`IEdFiVersionsChecker`**: To validate Ed-Fi API versions.
- **`ISourceCurrentChangeVersionProvider`**: To retrieve the current change version from the source system.
- **`AuthorizationFailureHandling`**: Configuration for how to handle authorization failures.
- **`Options`**: General options for the API publisher.
- **`ChangeWindow`**: Defines the window of changes to be processed.
- **`EdFiApiConstants`**: Provides constants related to Ed-Fi API interactions.
- **`Conventions`**: Likely used for establishing naming conventions or processing rules.
- **`IFinalizationActivity`**: To perform any necessary cleanup or finalization tasks after processing.
- **`ISourceCapabilities`**: To determine the capabilities of the source Ed-Fi API.
- **`StreamingPagesItem`**: Represents an item within a streaming page of changes.
- **`ISourceIsolationApplicator`**: To apply source isolation rules if configured.
- **`ISourceConnectionDetails`**: Details for connecting to the source Ed-Fi API.
- **`ITargetConnectionDetails`**: Details for connecting to the target Ed-Fi API.
- **`ErrorItemMessage`**: Represents an error item to be processed by the error publishing block.
- **`PublishErrorsBlocksFactory`**: A factory for creating blocks that handle publishing errors.
- **`IResourceDependencyProvider`**: To retrieve and manage dependencies between Ed-Fi resources.
- **`ChangeProcessorConfiguration`**: Configuration specific to the `ChangeProcessor`.

### Configuration

The `ChangeProcessor` is configured through the `ChangeProcessorConfiguration` object, which encapsulates various settings required for processing, including:

- **`ChangeWindow`**: The specific window of changes to be processed.
- **`Options`**: General API publisher options.
- **`AuthorizationFailureHandling`**: Strategy for handling authorization failures.
- **`ResourcesWithUpdatableKeys`**: A list of resources whose keys can be updated.
- **`JavaScriptModuleFactory`**: A factory function to create JavaScript modules, potentially for custom processing logic.
- **`ResourceUrlPathSuffix`**: A suffix to be appended to resource URLs.

### Error Handling

Error handling is a critical aspect of the `ChangeProcessor`. It utilizes an `ITargetBlock<ErrorItemMessage>` (`PublishErrorsIngestionBlock`) to asynchronously ingest and process error messages. This allows for robust error reporting and management without blocking the main processing pipeline.

### Thread Safety

The `ChangeProcessor` uses a `SemaphoreSlim` (`Semaphore`) to control concurrent access to shared resources or operations, indicating a focus on thread safety and managing concurrency within the processing pipeline.

## API REFERENCE

### Method Summary

| Method Signature | Description |
|---|---|
| `ProcessChangesAsync(ChangeWindow changeWindow, CancellationToken cancellationToken)` | Initiates the asynchronous processing of changes within the specified `ChangeWindow`. |

### Property Summary

| Property Name | Type | Description |
|---|---|---|
| `ChangeWindow` | `ChangeWindow` | Gets the current change window being processed. |
| `DependencyKeysByResourceKey` | `IDictionary<string, string[]>` | Gets a dictionary mapping resource keys to their dependency keys. |
| `PublishErrorsIngestionBlock` | `ITargetBlock<ErrorItemMessage>` | Gets the target block for ingesting error messages. |
| `Semaphore` | `SemaphoreSlim` | Gets the semaphore used for concurrency control. |
| `Options` | `Options` | Gets the API publisher options. |
| `AuthorizationFailureHandling` | `AuthorizationFailureHandling[]` | Gets the array of authorization failure handling strategies. |
| `ResourcesWithUpdatableKeys` | `string[]` | Gets an array of resource names that have updatable keys. |
| `JavaScriptModuleFactory` | `Func<string>` | Gets the factory function for creating JavaScript modules. |
| `ResourceUrlPathSuffix` | `string` | Gets the suffix for resource URLs. |

## METHOD DOCUMENTATION

### `ProcessChangesAsync(ChangeWindow changeWindow, CancellationToken cancellationToken)`
<!-- METHOD: ProcessChangesAsync -->

**Purpose**: Initiates the asynchronous processing of changes within the specified `ChangeWindow`. This method orchestrates the entire change processing pipeline, from fetching changes to publishing them to the target API, while managing dependencies and errors.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `changeWindow` | `ChangeWindow` | The window of changes to be processed. This defines the scope of changes to be considered. |
| `cancellationToken` | `CancellationToken` | A token to observe for cancellation requests. |

**Returns**: `Task` - An asynchronous task representing the completion of the change processing operation.

**Throws**:
- `OperationCanceledException`: If the `cancellationToken` is signaled before the operation completes.
- Other exceptions may be thrown by underlying dependencies during the processing.

**Example**:
```csharp
// Assuming 'changeProcessor' is an instance of ChangeProcessor
// and 'cancellationToken' is a valid CancellationToken
var changeWindow = new ChangeWindow(DateTime.UtcNow.AddDays(-1), DateTime.UtcNow);
await changeProcessor.ProcessChangesAsync(changeWindow, cancellationToken);
```

**Notes**:
- This method is the primary entry point for initiating change processing.
- It internally manages the creation and execution of various processing stages and blocks.
- The method leverages the `CancellationToken` to allow for graceful termination of the processing if needed.
- The `ChangeWindow` parameter dictates the data that will be processed.

<!-- END_METHOD: ProcessChangesAsync -->

## USAGE EXAMPLES

### Basic Change Processing

This example demonstrates how to instantiate and use the `ChangeProcessor` to process a defined window of changes.

```csharp
// Assume necessary dependencies are resolved via Dependency Injection
// For demonstration purposes, we'll mock some dependencies
var mockPublishingStageInitiator = new Mock<IPublishingStageInitiator>();
var mockErrorPublisher = new Mock<IErrorPublisher>();
var mockChangeVersionProcessedWriter = new Mock<IChangeVersionProcessedWriter>();
var mockEdFiVersionsChecker = new Mock<IEdFiVersionsChecker>();
var mockSourceCurrentChangeVersionProvider = new Mock<ISourceCurrentChangeVersionProvider>();
var mockSourceCapabilities = new Mock<ISourceCapabilities>();
var mockSourceIsolationApplicator = new Mock<ISourceIsolationApplicator>();
var mockSourceConnectionDetails = new Mock<ISourceConnectionDetails>();
var mockTargetConnectionDetails = new Mock<ITargetConnectionDetails>();
var mockResourceDependencyProvider = new Mock<IResourceDependencyProvider>();
var mockPublishErrorsBlocksFactory = new Mock<PublishErrorsBlocksFactory>();

// Mocking the PublishErrorsIngestionBlock
var publishErrorsBlock = new BufferBlock<ErrorItemMessage>();
mockPublishErrorsBlocksFactory.Setup(f => f.Create(It.IsAny<ProcessingContext>())).Returns(publishErrorsBlock);

var options = new Options { /* ... configure options ... */ };
var authorizationFailureHandling = new AuthorizationFailureHandling[] { /* ... configure handling ... */ };
var resourcesWithUpdatableKeys = new string[] { "Student", "Section" };
Func<string> jsModuleFactory = () => "console.log('default module');";
var resourceUrlPathSuffix = "/api/v3";

var changeProcessorConfiguration = new ChangeProcessorConfiguration
{
    Options = options,
    AuthorizationFailureHandling = authorizationFailureHandling,
    ResourcesWithUpdatableKeys = resourcesWithUpdatableKeys,
    JavaScriptModuleFactory = jsModuleFactory,
    ResourceUrlPathSuffix = resourceUrlPathSuffix,
    PublishErrorsIngestionBlock = publishErrorsBlock // Inject the block
};

// Assuming ChangeWindow is properly instantiated
var changeWindow = new ChangeWindow(DateTime.UtcNow.AddDays(-1), DateTime.UtcNow);
var cancellationTokenSource = new CancellationTokenSource();
var cancellationToken = cancellationTokenSource.Token;

// Instantiate ChangeProcessor (constructor would typically inject dependencies)
// For this example, we'll manually create it, but DI is preferred.
var changeProcessor = new ChangeProcessor(
    mockPublishingStageInitiator.Object,
    mockErrorPublisher.Object,
    mockChangeVersionProcessedWriter.Object,
    mockEdFiVersionsChecker.Object,
    mockSourceCurrentChangeVersionProvider.Object,
    mockSourceCapabilities.Object,
    mockSourceIsolationApplicator.Object,
    mockSourceConnectionDetails.Object,
    mockTargetConnectionDetails.Object,
    mockResourceDependencyProvider.Object,
    mockPublishErrorsBlocksFactory.Object,
    changeProcessorConfiguration // Pass the configuration
);

Console.WriteLine($"Starting change processing for window: {changeWindow.NewestChangeVersion}");

try
{
    await changeProcessor.ProcessChangesAsync(changeWindow, cancellationToken);
    Console.WriteLine("Change processing completed successfully.");
}
catch (OperationCanceledException)
{
    Console.WriteLine("Change processing was cancelled.");
}
catch (Exception ex)
{
    Console.WriteLine($"An error occurred during change processing: {ex.Message}");
    // Log the exception details
}
finally
{
    cancellationTokenSource.Dispose();
}
```

## RELATIONSHIPS

### Depends On

- **`IPublishingStageInitiator`**: Orchestrates the various stages of the publishing pipeline.
- **`Version`**: Used for version-related operations within the Ed-Fi API context.
- **`IErrorPublisher`**: Responsible for publishing any errors encountered during processing.
- **`ResourcePathHelper`**: Assists in constructing and manipulating resource URLs.
- **`IChangeVersionProcessedWriter`**: Records which change versions have been successfully processed.
- **`IEdFiVersionsChecker`**: Validates the compatibility of Ed-Fi API versions.
- **`ISourceCurrentChangeVersionProvider`**: Retrieves the current change version from the source system.
- **`Options`**: General configuration options for the API publisher.
- **`AuthorizationFailureHandling`**: Configuration for handling authorization failures.
- **`ChangeWindow`**: Defines the scope of changes to be processed.
- **`EdFiApiConstants`**: Provides essential constants for Ed-Fi API interactions.
- **`Conventions`**: Likely used for applying standard processing rules or naming conventions.
- **`IFinalizationActivity`**: Executes post-processing tasks.
- **`ISourceCapabilities`**: Determines the capabilities of the source Ed-Fi API.
- **`StreamingPagesItem`**: Represents an item within a streaming page of changes.
- **`ISourceIsolationApplicator`**: Applies source isolation rules if configured.
- **`ISourceConnectionDetails`**: Provides connection details for the source API.
- **`ITargetConnectionDetails`**: Provides connection details for the target API.
- **`ErrorItemMessage`**: Represents an error item to be processed.
- **`PublishErrorsBlocksFactory`**: A factory for creating blocks that handle publishing errors.
- **`IResourceDependencyProvider`**: Manages and retrieves resource dependencies.
- **`ChangeProcessorConfiguration`**: Contains specific configuration for the `ChangeProcessor`.

### Used By

- (This information is not directly available from the provided code snippet. It would typically be inferred from other classes that instantiate or call `ChangeProcessor`.)

### See Also

- **`ChangeWindow`**: For understanding the scope of changes being processed.
- **`ProcessingContext`**: The context object used throughout the processing pipeline.
- **`IPublishingStageInitiator`**: For understanding how publishing stages are managed.
- **`IErrorPublisher`**: For details on error reporting mechanisms.