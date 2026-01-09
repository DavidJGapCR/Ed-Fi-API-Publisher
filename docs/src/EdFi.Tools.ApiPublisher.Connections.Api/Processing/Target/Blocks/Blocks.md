## File: ChangeResourceKeyProcessingBlocksFactory.cs

### 1. OVERVIEW
- **Purpose**: Creates processing messages for resources that have undergone key changes.
- **Architectural Role**: Factory/Service
- **Key Responsibilities**:
    - Parses JSON responses containing resource key change information.
    - Generates `GetItemForKeyChangeMessage` objects for each resource with key changes.
    - Handles cancellation requests and gracefully stops processing when key change data is missing from the source API.
- **Design Patterns**: Factory Method

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `JArray`, `JObject`, `GetItemForKeyChangeMessage`, `StreamResourcePageMessage`, `EdFiApiConstants`, `ILogger`.
- **Error Handling**: Detects missing key value properties (`OldKeyValuesPropertyName`) in the source API response, logs a warning, cancels processing via `CancellationSource`, and returns `null` to stop message generation.
- **Performance**: Iterates through a JSON array, parsing and creating messages. Cancellation checks are performed within the loop to allow for early termination.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `CreateProcessDataMessages` | Creates `GetItemForKeyChangeMessage` objects from a JSON string representing a page of resource key changes. |

### 4. MAIN METHODS
- **Signature**: `IEnumerable<GetItemForKeyChangeMessage> CreateProcessDataMessages(StreamResourcePageMessage<GetItemForKeyChangeMessage> message, string json)`
- **Purpose**: Generates a sequence of messages for processing resource key changes from a paginated JSON response.
- **Key Parameters**:
    - `message`: The incoming message containing resource URL, cancellation token, and other context.
    - `json`: The JSON string representing the page of resource key change data.
- **Returns**: An `IEnumerable<GetItemForKeyChangeMessage>` containing messages for each resource with key changes, or an empty enumerable if cancellation is requested or no valid key change data is found.

### 5. RELATIONSHIPS
- **Depends On**: [`GetItemForKeyChangeMessage`](../Messages/GetItemForKeyChangeMessage.md), [`StreamResourcePageMessage`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/Messages/StreamResourcePageMessage.md), [`EdFiApiConstants`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/EdFiApiConstants.md)
- **Used By**: Unknown

## File: PostResourceProcessingBlocksFactory.cs

### 1. OVERVIEW
- **Purpose**: Creates messages for processing individual resources to be posted to a target API.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Parses JSON representing a page of resources.
    - Generates `PostItemMessage` for each resource.
    - Supports cancellation during item processing.
- **Design Patterns**: Factory

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Newtonsoft.Json` for JSON parsing, `Microsoft.Extensions.Logging` for logging.
- **Error Handling**: Gracefully handles cancellation requests by yielding no further items.
- **Performance**: Processes items iteratively, yielding them as they are created to avoid buffering the entire page in memory.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| `CreateProcessDataMessages` | Creates a sequence of `PostItemMessage` from a JSON string representing a page of resources. |

### 4. MAIN METHODS
- **Signature**: `IEnumerable<PostItemMessage> CreateProcessDataMessages(StreamResourcePageMessage<PostItemMessage> message, string json)`
- **Purpose**: Generates individual `PostItemMessage` objects from a JSON payload for posting to the target API.
- **Key Parameters**:
    - `message`: The incoming message containing resource page details and cancellation source.
    - `json`: The JSON string representing the page of resources.
- **Returns**: An enumerable collection of `PostItemMessage` objects.

### 5. RELATIONSHIPS
- **Depends On**: [`PostItemMessage`](../Messages/PostItemMessage.md), [`StreamResourcePageMessage`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/Messages/StreamResourcePageMessage.md)
- **Used By**: [`StreamingResourceProcessor`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md)

## File: DeleteResourceProcessingBlocksFactory.cs

### 1. OVERVIEW
- **Purpose**: Factory for creating processing blocks to handle resource deletions.
- **Architectural Role**: Service/Factory
- **Key Responsibilities**:
    - Parses JSON responses containing items to be deleted.
    - Creates `GetItemForDeletionMessage` for each item.
    - Handles cancellation requests and missing key value information.
- **Design Patterns**: Factory Method

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `JArray`, `JObject`, `GetItemForDeletionMessage`, `StreamResourcePageMessage`, `EdFiApiConstants`, `ILogger`.
- **Error Handling**: Gracefully cancels processing if key values are missing from the source API response, preventing delete operations. Logs warnings and debug messages.
- **Performance**: Iterates through items, yielding messages as they are created to avoid loading all items into memory at once. Cancellation check within the loop prevents unnecessary processing.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `CreateProcessDataMessages` | Creates messages for processing resource deletions from a paginated stream of JSON data. |

### 4. MAIN METHODS
- **Signature**: `IEnumerable<GetItemForDeletionMessage> CreateProcessDataMessages(StreamResourcePageMessage<GetItemForDeletionMessage> message, string json)`
- **Purpose**: Generates a sequence of `GetItemForDeletionMessage` objects from a JSON string representing a page of items to be deleted.
- **Key Parameters**:
    - `message`: The `StreamResourcePageMessage` containing context like `ResourceUrl` and `CancellationSource`.
    - `json`: The JSON string representing the page of items.
- **Returns**: An `IEnumerable<GetItemForDeletionMessage>` yielding messages for each item to be deleted, or an empty sequence if cancellation is requested or processing cannot proceed.

### 5. RELATIONSHIPS
- **Depends On**: `JArray`, `JObject`, `GetItemForDeletionMessage`, `StreamResourcePageMessage`, `EdFiApiConstants`, `ILogger`.
- **Used By**: Classes implementing `IProcessingBlocksFactory`.