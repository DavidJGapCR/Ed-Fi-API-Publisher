## File: StreamResourceMessage.cs

### 1. OVERVIEW
- **Purpose**: Represents a message used for streaming resource data from the Ed-Fi ODS API.
- **Architectural Role**: Model
- **Key Responsibilities**: Encapsulates resource-specific and global processing context for streaming operations.
- **Design Patterns**: None explicitly apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ChangeWindow`, `CancellationTokenSource`, `SemaphoreSlim`.
- **Error Handling**: Includes a `PostAuthorizationFailureRetry` action for handling authorization failures.
- **Performance**: `PageSize` property suggests control over data retrieval batching.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|

### 4. MAIN METHODS
No public methods are defined in this class.

### 5. RELATIONSHIPS
- **Depends On**: [`ChangeWindow`](../ChangeWindow.md)
- **Used By**: [`StreamingResourceProcessor`](../StreamingResourceProcessor.md)

## File: ErrorItemMessage.cs

### 1. OVERVIEW
- **Purpose**: Represents a structured message for reporting errors encountered during API publishing.
- **Architectural Role**: Model
- **Key Responsibilities**: Captures details of an API publishing error, including request information, response status, and exception details.
- **Design Patterns**: None explicitly.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Newtonsoft.Json.Linq`, `System`, `System.Net`.
- **Error Handling**: Stores `Exception` objects and `HttpStatusCode` for detailed error reporting.
- **Performance**: No specific performance considerations are evident from the class definition.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| ErrorItemMessage() | Initializes a new instance of the `ErrorItemMessage` class with the current UTC date and time. |

### 4. MAIN METHODS
- **Signature**: `ErrorItemMessage()`
- **Purpose**: Constructor to initialize a new error message.
- **Key Parameters**: None
- **Returns**: None

### 5. RELATIONSHIPS
- **Depends On**: `[`Newtonsoft.Json.Linq`](../../Helpers/Version.md)`, `[`System`](../../Helpers/Version.md)`, `[`System.Net`](../../Helpers/Version.md)`
- **Used By**: `[`StreamingResourceProcessor`](../StreamingResourceProcessor.md)`

## File: StreamResourcePageMessage.cs

### 1. OVERVIEW
- **Purpose**: Represents details needed for obtaining a page of JSON data from the source connection.
- **Architectural Role**: Model
- **Key Responsibilities**:
    - Holds resource-specific URL and retry logic.
    - Encapsulates paging strategy parameters.
    - Carries global processing context like change windows and cancellation tokens.
- **Design Patterns**: None explicitly apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `System`, `System.Collections.Generic`, `System.Threading`, `ChangeWindow`.
- **Error Handling**: Includes a `PostAuthorizationFailureRetry` action for handling authorization failures.
- **Performance**: Paging parameters (`Offset`, `Limit`, `PartitionFrom`, `PartitionUntil`) are crucial for efficient data retrieval.

### 3. METHOD SUMMARY
| Method | Description |
|---|---|
| (Constructor) | Initializes a new instance of the `StreamResourcePageMessage` class. |

### 4. MAIN METHODS
- **Signature**: `StreamResourcePageMessage<TProcessDataMessage>()`
- **Purpose**: Initializes a new instance of the `StreamResourcePageMessage` class.
- **Key Parameters**: None
- **Returns**: A new `StreamResourcePageMessage` object.

### 5. RELATIONSHIPS
- **Depends On**: [`ChangeWindow`](../ChangeWindow.md)
- **Used By**: [`StreamingResourceProcessor`](../StreamingResourceProcessor.md)