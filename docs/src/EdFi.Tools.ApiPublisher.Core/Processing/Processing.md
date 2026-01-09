## File: IErrorPublisher.cs

### 1. OVERVIEW
- **Purpose**: Defines a contract for publishing error messages generated during API processing.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Publishing batches of error messages.
    - Tracking the total number of published errors.
- **Design Patterns**: None explicitly.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ErrorItemMessage`
- **Error Handling**: Not explicitly defined within this interface.
- **Performance**: No specific performance considerations are inherent to the interface definition.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| PublishErrorsAsync | Publishes an array of error messages asynchronously. |
| GetPublishedErrorCount | Retrieves the total count of published errors. |

### 4. MAIN METHODS
- **Signature**: `Task PublishErrorsAsync(ErrorItemMessage[] messages)`
- **Purpose**: Asynchronously publishes a collection of error messages.
- **Key Parameters**: `messages` - An array of `ErrorItemMessage` objects to be published.
- **Returns**: A `Task` representing the asynchronous operation.

- **Signature**: `long GetPublishedErrorCount()`
- **Purpose**: Returns the total number of errors that have been published.
- **Key Parameters**: None.
- **Returns**: A `long` representing the count of published errors.

### 5. RELATIONSHIPS
- **Depends On**: [`ErrorItemMessage`](Messages/ErrorItemMessage.md)
- **Used By**: [`StreamingResourceProcessor`](StreamingResourceProcessor.md)

## File: SerilogErrorPublisher.cs

### 1. OVERVIEW
- **Purpose**: Publishes errors by logging their JSON serialized representations to Serilog, omitting sensitive request content.
- **Architectural Role**: Service
- **Key Responsibilities**: Logs error messages, tracks the count of published errors.
- **Design Patterns**: None explicitly.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Serilog`, `Newtonsoft.Json`, `IErrorPublisher`, `ErrorItemMessage`.
- **Error Handling**: Errors are logged via Serilog's `Error` method.
- **Performance**: Uses `Task.Run` for asynchronous logging, `Interlocked` for thread-safe counter updates.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `PublishErrorsAsync` | Publishes an array of error messages by serializing them to JSON and logging them. |
| `GetPublishedErrorCount` | Retrieves the total count of errors that have been published. |

### 4. MAIN METHODS
- **Signature**: `Task PublishErrorsAsync(ErrorItemMessage[] messages)`
- **Purpose**: Logs serialized error messages to Serilog and increments the error count.
- **Key Parameters**: `messages` - An array of `ErrorItemMessage` objects to be published.
- **Returns**: A `Task` representing the asynchronous operation.

- **Signature**: `long GetPublishedErrorCount()`
- **Purpose**: Returns the current count of published errors.
- **Key Parameters**: None
- **Returns**: A `long` representing the total number of published errors.

### 5. RELATIONSHIPS
- **Depends On**: [`IErrorPublisher`](IErrorPublisher.md), [`ErrorItemMessage`](Messages/ErrorItemMessage.md)
- **Used By**: [`StreamingResourceProcessor`](StreamingResourceProcessor.md)

## File: ChangeProcessor.cs

### 1. OVERVIEW
- **Purpose**: Orchestrates the processing of changes from a source API to a target API, handling upserts and deletes.
- **Architectural Role**: Controller/Service
- **Key Responsibilities**:
    - Determines the last processed change version.
    - Manages the parallel processing of resource upserts.
    - Validates the success of the entire processing operation.
- **Design Patterns**: Strategy (for publishing stages), SemaphoreSlim (for concurrency control).

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IErrorPublisher`, `ISourceConnectionDetails`, `ITargetBlock<ErrorItemMessage>`, `IPublishingStageInitiator`, `Options`.
- **Error Handling**: Throws an exception if any processing stage (key changes, upserts, deletes) or error publishing fails to complete successfully.
- **Performance**: Utilizes `SemaphoreSlim` to control the maximum degree of parallelism for resource processing, configurable via `Options.MaxDegreeOfParallelismForResourceProcessing`.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `GetLastChangeVersionProcessed()` | Retrieves the last change version that was successfully processed. |
| `ProcessUpsertsToCompletion(...)` | Manages the asynchronous processing of resource upserts, respecting dependencies and concurrency limits. |
| `EnsureProcessingWasSuccessful(...)` | Validates that all processing tasks (key changes, upserts, deletes) and error publishing completed without unrecoverable issues. |

### 4. MAIN METHODS
- **Signature**: `long GetLastChangeVersionProcessed()`
- **Purpose**: Determines the starting point for change processing by retrieving the last successfully processed change version.
- **Key Parameters**: None
- **Returns**: `long` - The last processed change version.

- **Signature**: `TaskStatus[] ProcessUpsertsToCompletion(IDictionary<string, string[]> postDependenciesByResourcePath, Options options, AuthorizationFailureHandling[] authorizationFailureHandling, ChangeWindow changeWindow, ITargetBlock<ErrorItemMessage> errorPublishingBlock, Func<string> javascriptModuleFactory, CancellationToken cancellationToken)`
- **Purpose**: Initiates and monitors the processing of resource upserts, ensuring they complete before proceeding.
- **Key Parameters**:
    - `postDependenciesByResourcePath`: Defines resource dependencies for upsert operations.
    - `options`: Configuration settings for the publishing process.
    - `changeWindow`: The time window for changes to be processed.
    - `errorPublishingBlock`: A block for publishing any encountered errors.
    - `cancellationToken`: For cancelling the operation.
- **Returns**: `TaskStatus[]` - An array of task statuses indicating the completion state of each upsert operation.

- **Signature**: `void EnsureProcessingWasSuccessful(TaskStatus[] keyChangeTaskStatuses, TaskStatus[] postTaskStatuses, TaskStatus[] deleteTaskStatuses)`
- **Purpose**: Verifies that all processing stages (key changes, upserts, deletes) and error publishing completed successfully.
- **Key Parameters**:
    - `keyChangeTaskStatuses`: Statuses of key change processing tasks.
    - `postTaskStatuses`: Statuses of upsert processing tasks.
    - `deleteTaskStatuses`: Statuses of delete processing tasks.
- **Returns**: None. Throws an exception if processing was not successful.

### 5. RELATIONSHIPS
- **Depends On**: [`IErrorPublisher`](IErrorPublisher.md), [`ISourceConnectionDetails`](../Configuration/ISourceConnectionDetails.md), [`ITargetBlock<ErrorItemMessage>`](ErrorItemMessage.md), [`IPublishingStageInitiator`](IPublishingStageInitiator.md), [`Options`](../Configuration/ApiPublisherSettings.md), [`ChangeWindow`](ChangeWindow.md), [`AuthorizationFailureHandling`](../Configuration/ApiPublisherSettings.md), [`Func<string>`](System.Func.md), [`CancellationToken`](System.Threading.CancellationToken.md), [`TaskStatus`](System.Threading.Tasks.TaskStatus.md), [`_logger`](System.Action.md), [`_publishingStageInitiatorByStage`](System.Collections.Generic.IDictionary.md), [`_errorPublisher`](System.Action.md), [`_sourceConnectionDetails`](System.Action.md), [`_lcvpTargetName`](System.String.md)
- **Used By**: None explicitly shown in the provided code snippet.

---

## OVERVIEW
- **Purpose**: Manages the asynchronous processing and completion of streaming tasks for API resources, ensuring dependencies are met and providing progress updates.
- **Architectural Role**: Controller/Service
- **Key Responsibilities**:
    - Orchestrates the waiting and completion of multiple asynchronous resource streaming tasks.
    - Monitors task progress and logs detailed status information, including dependencies.
    - Manages semaphore for controlling concurrent processing slots.
- **Design Patterns**: Observer (implicit in task completion monitoring)

## KEY TECHNICAL DETAILS
- **Dependencies**: `StreamingPagesItem`, `Options`, `SemaphoreSlim`, `ILogger`, `Task`, `DateTime`, `TimeSpan`, `StringBuilder`.
- **Error Handling**: Logs fatal errors for faulted streaming tasks and warnings for semaphore release exceptions.
- **Performance**: Utilizes `Task.WaitAny` for efficient waiting on multiple tasks and a configurable `StreamingPagesWaitDurationSeconds` for progress update frequency.

## METHOD SUMMARY
| Method | Description |
|---|---|
| `WaitForResourceStreamingToComplete` | Waits for all specified resource streaming tasks to complete, managing dependencies and providing progress updates. |

## MAIN METHODS
- **Signature**: `TaskStatus[] WaitForResourceStreamingToComplete(string activityDescription, IDictionary<string, StreamingPagesItem> streamingPagesByResourcePath, SemaphoreSlim processingSemaphore, Options options)`
- **Purpose**: Orchestrates the waiting for multiple asynchronous resource streaming tasks to finish, handling dependencies and logging progress.
- **Key Parameters**:
    - `activityDescription`: A string describing the current processing activity (e.g., "data synchronization").
    - `streamingPagesByResourcePath`: A dictionary mapping resource paths to their streaming item details, including completion tasks.
    - `processingSemaphore`: A semaphore to control the number of concurrently processing tasks.
    - `options`: Configuration options, including wait durations.
- **Returns**: An array of `TaskStatus` indicating the completion status of each streaming task.

## RELATIONSHIPS
- **Depends On**: [`IErrorPublisher`](IErrorPublisher.md), [`IEdFiVersionsChecker`](../Versioning/IEdFiVersionsChecker.md), [`ChangeWindow`](ChangeWindow.md), [`ISourceConnectionDetails`](../Configuration/ISourceConnectionDetails.md), [`IFinalizationActivity`](../Finalization/IFinalizationActivity.md), [`Conventions`](Conventions.md), [`ITargetConnectionDetails`](../Configuration/ITargetConnectionDetails.md), [`IResourceDependencyProvider`](../Dependencies/IResourceDependencyProvider.md), [`ISourceIsolationApplicator`](../Isolation/ISourceIsolationApplicator.md), [`StreamingPagesItem`](StreamingPagesItem.md), [`ISourceCurrentChangeVersionProvider`](../Versioning/ISourceCurrentChangeVersionProvider.md), [`ISourceCapabilities`](../Capabilities/ISourceCapabilities.md), [`AuthorizationFailureHandling`](../Configuration/ApiPublisherSettings.md), [`Options`](../Configuration/ApiPublisherSettings.md), [`IChangeVersionProcessedWriter`](IChangeVersionProcessedWriter.md), [`ChangeProcessorConfiguration`](../Configuration/ChangeProcessorConfiguration.md), [`ErrorItemMessage`](Messages/ErrorItemMessage.md), [`Version`](../Helpers/Version.md), [`EdFiApiConstants`](EdFiApiConstants.md), [`IPublishingStageInitiator`](IPublishingStageInitiator.md), [`using`](StreamingResourceProcessor.md), [`ResourcePathHelper`](../Helpers/ResourcePathHelper.md), [`PublishErrorsBlocksFactory`](Blocks/PublishErrorsBlocksFactory.md)
- **Used By**: None explicitly listed in the provided context.

---

`ProcessingContext` is a record that encapsulates all the necessary information for processing changes within the API publisher.

### 1. OVERVIEW
- **Purpose**: Holds the context required for processing API change data.
- **Architectural Role**: Model
- **Key Responsibilities**:
    - Stores change window information.
    - Manages dependency keys and error publishing blocks.
    - Holds configuration options and semaphore for concurrency control.
- **Design Patterns**: None explicitly.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ChangeWindow`, `IDictionary<string, string[]>`, `ITargetBlock<ErrorItemMessage>`, `SemaphoreSlim`, `Options`, `AuthorizationFailureHandling[]`, `string[]`, `Func<string>`, `string`.
- **Error Handling**: Not directly handled within this record; errors are passed to `PublishErrorsIngestionBlock`.
- **Performance**: The `SemaphoreSlim` is used for managing concurrency, implying performance considerations for parallel processing.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `ToString()` | Returns a string representation of the `ProcessingContext` object. |

### 4. MAIN METHODS
- **`ToString()`**
    - **Purpose**: Provides a string representation of the processing context.
    - **Key Parameters**: None
    - **Returns**: `string` - A formatted string detailing the context's properties.

### 5. RELATIONSHIPS
- **Depends On**: `ChangeWindow`, `IDictionary<string, string[]>`, `ITargetBlock<ErrorItemMessage>`, `SemaphoreSlim`, `Options`, `AuthorizationFailureHandling[]`, `string[]`, `Func<string>`, `string`.
- **Used By**: `ChangeProcessor`

## File: ChangeWindow.cs

### 1. OVERVIEW
- **Purpose**: Represents a range of change versions for data processing.
- **Architectural Role**: Model
- **Key Responsibilities**:
    - Stores a minimum and maximum change version.
    - Validates that change versions are non-negative.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None explicitly listed beyond base .NET types.
- **Error Handling**: Throws `ArgumentOutOfRangeException` if `MinChangeVersion` or `MaxChangeVersion` are set to a negative value.
- **Performance**: No significant performance considerations.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| None | This class primarily uses properties. |

### 4. MAIN METHODS
N/A

### 5. RELATIONSHIPS
- **Depends On**: None
- **Used By**: [`StreamingResourceProcessor`](StreamingResourceProcessor.md)

## File: Conventions.cs

### 1. OVERVIEW
- **Purpose**: Defines constants and conventions used throughout the API publisher core processing.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**:
    - Provides standardized naming conventions.
    - Centralizes commonly used string constants.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None directly, but relies on the concept of versioning implicitly.
- **Error Handling**: Not applicable.
- **Performance**: Not applicable.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|

### 4. MAIN METHODS
None. This class is a static class containing constants.

### 5. RELATIONSHIPS
- **Depends On**: [`Version`](../Helpers/Version.md)
- **Used By**: Unknown

## File: StreamingPagesItem.cs

### 1. OVERVIEW
- **Purpose**: Represents an item to be processed in a streaming page, including its dependencies and a completion block for error reporting.
- **Architectural Role**: Model
- **Key Responsibilities**:
    - Holds information about data dependencies for a streaming page item.
    - Provides a mechanism for reporting completion status and errors.
- **Design Patterns**: None apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ErrorItemMessage`, `ISourceBlock<ErrorItemMessage>`
- **Error Handling**: Errors are reported via the `CompletionBlock`.
- **Performance**: Not applicable.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|

### 4. MAIN METHODS
None.

### 5. RELATIONSHIPS
- **Depends On**: [`ErrorItemMessage`](Messages/ErrorItemMessage.md)
- **Used By**: [`StreamingResourceProcessor`](StreamingResourceProcessor.md)

## File: IChangeVersionProcessedWriter.cs

### 1. OVERVIEW
- **Purpose**: Defines a contract for writing the last processed change version for a given data source and target.
- **Architectural Role**: Unknown
- **Key Responsibilities**:
    - Record the change version that has been successfully processed.
    - Associate processed versions with specific source and target systems.
    - Utilize configuration to determine where to store this information.
- **Design Patterns**: Interface

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Microsoft.Extensions.Configuration.IConfigurationSection`, `System.Threading.Tasks.Task`
- **Error Handling**: Not explicitly defined in the interface.
- **Performance**: Not explicitly defined in the interface.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `SetProcessedChangeVersionAsync` | Asynchronously records the processed change version for a given source and target connection. |

### 4. MAIN METHODS
- **Signature**: `Task SetProcessedChangeVersionAsync(string sourceConnectionName, string targetConnectionName, long changeVersion, IConfigurationSection configurationStoreSection)`
- **Purpose**: Asynchronously records the processed change version for a given source and target connection.
- **Key Parameters**:
    - `sourceConnectionName`: The name of the source connection.
    - `targetConnectionName`: The name of the target connection.
    - `changeVersion`: The change version that has been processed.
    - `configurationStoreSection`: Configuration section for the storage mechanism.
- **Returns**: `Task` representing the asynchronous operation.

### 5. RELATIONSHIPS
- **Depends On**: `IConfigurationSection`, `Task`
- **Used By**: [`StreamingResourceProcessor`](../Helpers/StreamingResourceProcessor.md)

## File: IProcessingBlocksFactory.cs

### 1. OVERVIEW
- **Purpose**: Defines methods for integrating custom data processing into the pipeline by creating and configuring processing blocks.
- **Architectural Role**: Service/Factory
- **Key Responsibilities**:
    - Constructing data processing pipeline blocks.
    - Generating custom data processing messages from raw JSON.
    - Handling error reporting within the pipeline.
- **Design Patterns**: Factory Pattern

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ErrorItemMessage`, `CreateBlocksRequest`, `StreamResourcePageMessage`
- **Error Handling**: Outputs `ErrorItemMessage` to the final error publishing stage.
- **Performance**: N/A

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `CreateProcessingBlocks` | Creates the input and output blocks for custom data processing in the pipeline. |
| `CreateProcessDataMessages` | Creates custom data processing messages from page-level JSON content. |

### 4. MAIN METHODS
- **Signature**: `(ITargetBlock<TProcessDataMessage>, ISourceBlock<ErrorItemMessage>) CreateProcessingBlocks(CreateBlocksRequest createBlocksRequest)`
- **Purpose**: Creates the input and output blocks for the custom data processing stage of the pipeline.
- **Key Parameters**: `createBlocksRequest` - Request object containing configuration for block creation.
- **Returns**: A tuple containing the target block for incoming messages and the source block for error messages.

- **Signature**: `IEnumerable<TProcessDataMessage> CreateProcessDataMessages(StreamResourcePageMessage<TProcessDataMessage> message, string json)`
- **Purpose**: Transforms raw JSON data into a collection of messages ready for processing.
- **Key Parameters**:
    - `message`: Contextual message for the current streaming resource.
    - `json`: The JSON payload for the current data page.
- **Returns**: An enumerable collection of data processing messages.

### 5. RELATIONSHIPS
- **Depends On**: `ErrorItemMessage`, `CreateBlocksRequest`, `StreamResourcePageMessage`
- **Used By**: `StreamingResourceProcessor`

## File: EdFiApiConstants.cs

### 1. OVERVIEW
- **Purpose**: Defines constants for Ed-Fi API endpoints and key property names used in the API publisher.
- **Architectural Role**: Helper/Utility
- **Key Responsibilities**:
    - Provides standardized path segments for API resources.
    - Defines property names for key values in change and delete operations.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None directly, but relies on the structure of the Ed-Fi API.
- **Error Handling**: Not applicable, as this class only contains constants.
- **Performance**: Not applicable, as this class only contains constants.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| N/A | This is a static class containing only constants. |

### 4. MAIN METHODS
N/A

### 5. RELATIONSHIPS
- **Depends On**: [`which`](../../EdFi.Tools.ApiPublisher.Tests/Models/Snapshot.md), [`Version`](../Helpers/Version.md)
- **Used By**: Classes that interact with the Ed-Fi API, such as those handling data publishing and change tracking.

## File: IPublishingStageInitiator.cs

### 1. OVERVIEW
- **Purpose**: Defines a contract for initiating the processing of resources for a specific publishing stage.
- **Architectural Role**: Unknown
- **Key Responsibilities**:
    - Orchestrate the start of a publishing stage.
    - Integrate with `IStreamingResourceProcessor` to begin resource processing.
- **Design Patterns**: Strategy (implied by the interface, allowing different initiation strategies).

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IStreamingResourceProcessor`, `ProcessingContext`, `CancellationToken`, `StreamingPagesItem`.
- **Error Handling**: Not explicitly defined in the interface, relies on implementations.
- **Performance**: Not explicitly defined in the interface, relies on implementations.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `Start` | Initiates the processing of resources for a publishing stage. |

### 4. MAIN METHODS
- **`Start`**
    - **Signature**: `IDictionary<string, StreamingPagesItem> Start(ProcessingContext processingContext, CancellationToken cancellationToken)`
    - **Purpose**: Initiates the processing of resources for a specific publishing stage.
    - **Key Parameters**:
        - `processingContext`: Provides context for the processing operation.
        - `cancellationToken`: Signals cancellation requests.
    - **Returns**: A dictionary of streaming page items representing the initiated processing.

### 5. RELATIONSHIPS
- **Depends On**: [`StreamingPagesItem`](StreamingPagesItem.md), [`Version`](../Helpers/Version.md), [`using`](StreamingResourceProcessor.md), [`IStreamingResourceProcessor`](StreamingResourceProcessor.md)
- **Used By**: Unknown

## File: StreamingResourceProcessor.cs

### 1. OVERVIEW
- **Purpose**: Orchestrates the streaming of resources from a source API by setting up and linking dataflow blocks for processing and error handling.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Configures and links TPL Dataflow blocks for resource streaming.
    - Manages the creation of processing pipelines for individual resources.
    - Initiates the streaming process for all configured resources, respecting dependencies.
- **Design Patterns**: Factory (for `StreamResourceBlockFactory` and `StreamResourcePagesBlockFactory`), Pipeline (using TPL Dataflow).

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: Relies heavily on TPL Dataflow blocks for asynchronous processing. Integrates with `StreamResourceBlockFactory` and `StreamResourcePagesBlockFactory` for block creation. Utilizes `ISourceConnectionDetails` for connection information and `ProcessingContext` for overall processing configuration.
- **Error Handling**: Errors are propagated through `ErrorItemMessage` to a dedicated `PublishErrorsIngestionBlock`. Authorization failures can be handled via a retry mechanism.
- **Performance**: Designed for asynchronous, parallel processing of resources using TPL Dataflow, aiming for efficient data streaming and transformation.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `Start<TProcessDataMessage>` | Initiates the resource streaming process and returns a dictionary of streaming page items. |

### 4. MAIN METHODS
- **Signature**: `IDictionary<string, StreamingPagesItem> Start<TProcessDataMessage>(Func<CreateBlocksRequest, (ITargetBlock<TProcessDataMessage>, ISourceBlock<ErrorItemMessage>)> createProcessingBlocks, Func<StreamResourcePageMessage<TProcessDataMessage>, string, IEnumerable<TProcessDataMessage>> createProcessDataMessages, ProcessingContext processingContext, CancellationToken cancellationToken)`
- **Purpose**: Configures and starts the dataflow pipeline for streaming resources.
- **Key Parameters**:
    - `createProcessingBlocks`: A factory function to create the core processing blocks for a resource.
    - `createProcessDataMessages`: A function to transform streamed pages into individual data messages.
    - `processingContext`: Contains configuration and dependencies for the processing.
    - `cancellationToken`: To signal cancellation of the streaming operation.
- **Returns**: A dictionary mapping resource keys to their `StreamingPagesItem`, which includes completion blocks for monitoring.

### 5. RELATIONSHIPS
- **Depends On**: [`ChangeWindow`](../Helpers/ChangeWindow.md), [`Conventions`](../Helpers/Conventions.md), [`CreateBlocksRequest`](Blocks/CreateBlocksRequest.md), [`ErrorItemMessage`](Messages/ErrorItemMessage.md), [`IStreamingResourceProcessor`](IStreamingResourceProcessor.md), [`ISourceConnectionDetails`](../Configuration/ISourceConnectionDetails.md), [`ITargetBlock`](System.Threading.Tasks.Dataflow/ITargetBlock.md), [`ProcessingContext`](ProcessingContext.md), [`ResourcePathHelper`](../Helpers/ResourcePathHelper.md), [`StreamResourceBlockFactory`](Blocks/StreamResourceBlockFactory.md), [`StreamResourceMessage`](Messages/StreamResourceMessage.md), [`StreamResourcePageMessage`](Messages/StreamResourcePageMessage.md), [`StreamResourcePagesBlockFactory`](Blocks/StreamResourcePagesBlockFactory.md), [`StreamingPagesItem`](StreamingPagesItem.md), [`Version`](../Helpers/Version.md)
- **Used By**: None