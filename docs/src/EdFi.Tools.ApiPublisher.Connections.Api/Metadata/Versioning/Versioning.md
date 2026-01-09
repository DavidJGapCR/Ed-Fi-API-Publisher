## File: SourceEdFiApiVersionMetadataProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides version metadata for the source Ed-Fi API.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Initializes with a specific API role ("Source").
    - Leverages an `ISourceEdFiApiClientProvider` to obtain API clients.
    - Inherits version metadata retrieval logic from `EdFiApiVersionMetadataProviderBase`.
- **Design Patterns**: Template Method (inherits from `EdFiApiVersionMetadataProviderBase`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `ISourceEdFiApiClientProvider`, `EdFiApiVersionMetadataProviderBase`
- **Error Handling**: Inherited from base class.
- **Performance**: Not critically specified, relies on base class implementation.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| SourceEdFiApiVersionMetadataProvider | Constructor. |

### 4. MAIN METHODS
- **Signature**: `SourceEdFiApiVersionMetadataProvider(ISourceEdFiApiClientProvider sourceEdFiApiClientProvider)`
- **Purpose**: Constructs a `SourceEdFiApiVersionMetadataProvider` instance.
- **Key Parameters**:
    - `sourceEdFiApiClientProvider`: Provider for obtaining source Ed-Fi API clients.
- **Returns**: N/A (Constructor)

### 5. RELATIONSHIPS
- **Depends On**: [`ISourceEdFiApiClientProvider`](../../ApiClientManagement/ISourceEdFiApiClientProvider.md), [`EdFiApiVersionMetadataProviderBase`](EdFiApiVersionMetadataProviderBase.md)
- **Used By**: Unknown

## File: TargetEdFiApiVersionMetadataProvider.cs

### 1. OVERVIEW
- **Purpose**: Provides version metadata for the target Ed-Fi API.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Initializes version metadata provider for the target API.
    - Leverages an API client provider to interact with the target API.
- **Design Patterns**: Template Method (inherits from `EdFiApiVersionMetadataProviderBase`)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `EdFiApiVersionMetadataProviderBase`, `ITargetEdFiApiClientProvider`
- **Error Handling**: Inherited from base class.
- **Performance**: Not critically specified.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| TargetEdFiApiVersionMetadataProvider | Constructor for the `TargetEdFiApiVersionMetadataProvider`. |

### 4. MAIN METHODS
- **Signature**: `TargetEdFiApiVersionMetadataProvider(ITargetEdFiApiClientProvider targetEdFiApiClientProvider)`
- **Purpose**: Initializes the target Ed-Fi API version metadata provider.
- **Key Parameters**:
    - `targetEdFiApiClientProvider`: Provides the API client for the target Ed-Fi instance.
- **Returns**: N/A (Constructor)

### 5. RELATIONSHIPS
- **Depends On**: [`EdFiApiVersionMetadataProviderBase`](EdFiApiVersionMetadataProviderBase.md), [`ITargetEdFiApiClientProvider`](../../ApiClientManagement/ITargetEdFiApiClientProvider.md)
- **Used By**: Unknown

## File: EdFiApiVersionMetadataProviderBase.cs

### 1. OVERVIEW
- **Purpose**: Provides a base class for retrieving API version metadata from an Ed-Fi API endpoint.
- **Architectural Role**: Service
- **Key Responsibilities**:
    - Fetches version information from a configured Ed-Fi API.
    - Parses the JSON response to extract version details.
    - Handles potential errors during the API call or JSON parsing.
- **Design Patterns**: Template Method (implicitly, as subclasses would extend its behavior if needed, though not explicitly shown here).

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `IEdFiApiClientProvider`, `Newtonsoft.Json` (for JSON parsing), `Serilog` (for logging).
- **Error Handling**: Throws exceptions for non-successful HTTP status codes and for JSON parsing failures.
- **Performance**: Relies on the underlying `HttpClient` for network performance. JSON parsing is generally efficient.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `GetVersionMetadata()` | Asynchronously retrieves and parses API version metadata. |

### 4. MAIN METHODS
- **Signature**: `Task<JObject> GetVersionMetadata()`
- **Purpose**: Asynchronously retrieves and parses API version metadata from the Ed-Fi API.
- **Key Parameters**: None
- **Returns**: A `JObject` representing the parsed version metadata.

### 5. RELATIONSHIPS
- **Depends On**: [`IEdFiApiClientProvider`](../../ApiClientManagement/IEdFiApiClientProvider.md)
- **Used By**: [`Connections`](../../../EdFi.Tools.ApiPublisher.Core/Configuration/ConnectionConfiguration.md), [`Version`](../../../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md), [`using`](../../../EdFi.Tools.ApiPublisher.Core/Processing/StreamingResourceProcessor.md)