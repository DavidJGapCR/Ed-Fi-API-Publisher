## File: PostItemMessage.cs

### 1. OVERVIEW
- **Purpose**: Represents a message for posting a single resource item to an API endpoint.
- **Architectural Role**: Model
- **Key Responsibilities**: Holds the target URL, the resource item data, and a callback for authorization failures.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Newtonsoft.Json.Linq.JObject` for representing JSON data.
- **Error Handling**: Includes a delegate (`PostAuthorizationFailureRetry`) to handle authorization failures.
- **Performance**: Not applicable for this data-holding class.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| (Constructor) | Initializes a new instance of the `PostItemMessage` class. |

### 4. MAIN METHODS
- **Signature**: `PostItemMessage()`
- **Purpose**: Initializes a new instance of the `PostItemMessage` class.
- **Key Parameters**: None
- **Returns**: A new `PostItemMessage` object.

### 5. RELATIONSHIPS
- **Depends On**: `Newtonsoft.Json.Linq.JObject`
- **Used By**: `Connections`, `Version`, `using`

## File: GetItemForKeyChangeMessage.cs

### 1. OVERVIEW
- **Purpose**: Represents a message containing information required to retrieve a resource by its key for a potential key change operation.
- **Architectural Role**: Model
- **Key Responsibilities**:
    - Holds the resource URL.
    - Stores existing and new natural key values.
    - Carries the source identifier and cancellation token.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Newtonsoft.Json.Linq.JToken`, `System.Threading.CancellationToken`
- **Error Handling**: Not explicitly defined within this class.
- **Performance**: No specific performance considerations are evident.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| (Constructor) | Initializes a new instance of the `GetItemForKeyChangeMessage` class. |

### 4. MAIN METHODS
N/A (This is a data-holding class, not a class with significant methods.)

### 5. RELATIONSHIPS
- **Depends On**: [`Connections`](../../../../EdFi.Tools.ApiPublisher.Core/Configuration/ConnectionConfiguration.md), [`Version`](../../../../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md), [`using`](../../../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md)
- **Used By**: Unknown

## File: ChangeKeyMessage.cs

### 1. OVERVIEW
- **Purpose**: Represents a message containing information required to update the key of a resource in the target API.
- **Architectural Role**: Model
- **Key Responsibilities**:
    - Holds the relative URL of the resource to be modified.
    - Carries the target API's resource identifier.
    - Contains the updated resource body for the PUT operation.
    - Includes the source API's identifier for correlation.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None explicitly defined within this file.
- **Error Handling**: Not specified.
- **Performance**: Not specified.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| (Constructor) | Initializes a new instance of the `ChangeKeyMessage` class. |

### 4. MAIN METHODS
N/A (This is a data-holding class with no significant methods beyond its constructor and property accessors.)

### 5. RELATIONSHIPS
- **Depends On**: [`Connections`](../../../../EdFi.Tools.ApiPublisher.Core/Configuration/ConnectionConfiguration.md), [`Version`](../../../../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md)
- **Used By**: Unknown

## File: GetItemForDeletionMessage.cs

### 1. OVERVIEW
- **Purpose**: Represents a message containing information required to delete a specific resource item from the target API.
- **Architectural Role**: Model
- **Key Responsibilities**:
    - Holds the relative URL of the resource to be deleted.
    - Stores the natural key values to identify the resource.
    - Captures the source API's identifier for informational purposes.
- **Design Patterns**: None explicitly apparent.

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Newtonsoft.Json.Linq.JToken`, `System.Threading.CancellationToken`
- **Error Handling**: Not explicitly defined within this message class.
- **Performance**: No specific performance considerations are evident from the message structure itself.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| (Constructor) | Initializes a new instance of the `GetItemForDeletionMessage` class. |

### 4. MAIN METHODS
N/A (This is a data-holding class, not a class with significant executable methods).

### 5. RELATIONSHIPS
- **Depends On**: `Newtonsoft.Json.Linq.JToken`, `System.Threading.CancellationToken`
- **Used By**: `Connections`, `Version`, `using`

## File: DeleteItemMessage.cs

### 1. OVERVIEW
- **Purpose**: Represents a message for deleting a resource from the target API.
- **Architectural Role**: Model
- **Key Responsibilities**:
    - Holds information about the resource to be deleted.
    - Specifies the resource's location and identifiers.
- **Design Patterns**: None

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None directly within this file.
- **Error Handling**: Not applicable to this data-holding class.
- **Performance**: Not applicable to this data-holding class.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| (None) | This class is a data container and has no public methods beyond standard property accessors. |

### 4. MAIN METHODS
This class is a data transfer object (DTO) and does not have significant methods to detail.

### 5. RELATIONSHIPS
- **Depends On**: None
- **Used By**: Unknown