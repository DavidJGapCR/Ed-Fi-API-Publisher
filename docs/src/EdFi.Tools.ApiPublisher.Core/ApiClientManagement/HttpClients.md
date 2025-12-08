# HttpClients

**Purpose**: A simple class to hold `HttpClient` instances for both source and target API endpoints.
**Architectural Role**: Model/Data Holder
**Design Patterns**: None
**Key Responsibilities**:
*   Encapsulate `HttpClient` instances for distinct API endpoints.
*   Provide a clear structure for managing API client connections.

## TECHNICAL DETAILS

### Dependencies

This class has no significant external dependencies beyond the .NET framework's `System.Net.Http.HttpClient`.

### Configuration

The `HttpClient` instances themselves are expected to be configured externally before being assigned to this class. This class does not handle any configuration logic.

### Error Handling

This class itself does not implement specific error handling. Errors related to `HttpClient` operations (e.g., network issues, invalid responses) would be handled by the code that utilizes these `HttpClient` instances.

### Performance Considerations

The performance of the `HttpClient` instances is managed by the underlying .NET `HttpClient` implementation, which is designed for efficiency and connection pooling. This class simply holds these instances.

### Thread Safety

The `HttpClients` class itself is not inherently thread-safe if its properties are modified concurrently by multiple threads. However, the `HttpClient` instances themselves are designed to be thread-safe for making requests. If the `Source` or `Target` properties are modified after being used for requests, it could lead to unexpected behavior. It is recommended to initialize and assign `HttpClient` instances to this class before they are used in concurrent operations.

## API REFERENCE

### Property Summary

| Name   | Type     | Description                                    |
|--------|----------|------------------------------------------------|
| Source | `HttpClient` | The `HttpClient` instance for the source API.  |
| Target | `HttpClient` | The `HttpClient` instance for the target API.  |

## RELATIONSHIPS

### Depends On

*   `System.Net.Http.HttpClient`: The fundamental .NET class for making HTTP requests.

### Used By

*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses these clients to interact with source and target APIs during streaming operations.

### See Also

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: May be related in the context of API versioning, though not directly dependent on `HttpClients`.