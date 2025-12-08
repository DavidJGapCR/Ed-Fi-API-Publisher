# EdFiVersionsChecker

**Purpose**: Verifies the compatibility of Ed-Fi API versions between a source and a target system.
**Architectural Role**: Service
**Design Patterns**: Dependency Injection
**Key Responsibilities**:
*   Retrieves API version metadata from both source and target Ed-Fi APIs.
*   Compares the retrieved API versions and data model versions for compatibility.
*   Updates the `ChangeProcessorConfiguration` with the resolved API versions.

## TECHNICAL DETAILS

### Dependencies

This class relies on the following interfaces for retrieving API version metadata:
*   `ISourceEdFiApiVersionMetadataProvider`: To fetch version information from the source API.
*   `ITargetEdFiApiVersionMetadataProvider`: To fetch version information from the target API.

It also utilizes the `Newtonsoft.Json.Linq` library for parsing JSON responses and `Serilog` for logging. The `Version` helper class is used for robust version comparison.

### Configuration

The `ChangeProcessorConfiguration` object is used to pass configuration details and is updated by this class with the resolved source and target API versions.

### Error Handling

The class handles scenarios where either the source or target API does not provide version metadata by logging a warning and returning without performing further checks. It also logs warnings if the API versions do not match or if the Ed-Fi Standard versions differ, indicating potential publishing issues.

### Thread Safety

The `EdFiVersionsChecker` class is designed to be thread-safe. Its methods do not rely on mutable instance state that could be accessed concurrently by multiple threads. The logger instance is also thread-safe.

## API REFERENCE

### `CheckApiVersionsAsync`
<!-- METHOD: CheckApiVersionsAsync -->

**Purpose**: Asynchronously checks the Ed-Fi API versions of the source and target systems and logs warnings if they are incompatible.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| configuration | `ChangeProcessorConfiguration` | The configuration object containing source and target API details, which will be updated with resolved versions. |

**Returns**: `Task` - A task representing the asynchronous operation.

**Throws**:
- None explicitly documented, but underlying provider calls might throw exceptions if API communication fails.

**Example**:
```csharp
var configuration = new ChangeProcessorConfiguration
{
    // ... other configuration properties
};

var versionsChecker = new EdFiVersionsChecker(sourceProvider, targetProvider);
await versionsChecker.CheckApiVersionsAsync(configuration);

// configuration.SourceApiVersion and configuration.TargetApiVersion are now populated
```

**Notes**:
*   This method retrieves version metadata from both source and target APIs concurrently for efficiency.
*   It updates the `SourceApiVersion` and `TargetApiVersion` properties on the provided `ChangeProcessorConfiguration` object.
*   Warnings are logged if version metadata is missing, if API versions do not match, or if Ed-Fi Standard versions differ (for APIs v3.1 and above).

<!-- END_METHOD: CheckApiVersionsAsync -->

## USAGE EXAMPLES

### Basic Version Check

This example demonstrates how to instantiate and use `EdFiVersionsChecker` to perform a version compatibility check.

```csharp
using EdFi.Tools.ApiPublisher.Core.Configuration;
using EdFi.Tools.ApiPublisher.Core.Versioning;
using EdFi.Tools.ApiPublisher.Core.Helpers; // Assuming Version is here

// Assume these are implemented and configured
ISourceEdFiApiVersionMetadataProvider sourceProvider = new SomeSourceProvider();
ITargetEdFiApiVersionMetadataProvider targetProvider = new SomeTargetProvider();

var configuration = new ChangeProcessorConfiguration
{
    // ... initialize other configuration properties as needed
};

var versionsChecker = new EdFiVersionsChecker(sourceProvider, targetProvider);

await versionsChecker.CheckApiVersionsAsync(configuration);

// After execution, configuration.SourceApiVersion and configuration.TargetApiVersion
// will be populated with the resolved API versions.
// Warnings will be logged to the console (or configured Serilog sink)
// if versions are incompatible or metadata is missing.

Console.WriteLine($"Source API Version: {configuration.SourceApiVersion}");
Console.WriteLine($"Target API Version: {configuration.TargetApiVersion}");
```

## RELATIONSHIPS

**Depends On**:
*   `[ChangeProcessorConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ChangeProcessorConfiguration.md)`: Used to pass configuration and receive resolved API versions.
*   `[ISourceEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ISourceEdFiApiVersionMetadataProvider.md)`: Interface for retrieving version metadata from the source API.
*   `[ITargetEdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\ITargetEdFiApiVersionMetadataProvider.md)`: Interface for retrieving version metadata from the target API.
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Helper class for parsing and comparing API version strings.
*   `[ILogger](https://nblumhardt.com/introducing-serilog/)`: Used for logging diagnostic and warning messages.

**Used By**:
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses `EdFiVersionsChecker` to ensure API version compatibility before processing resources.

**See Also**:
*   `[EdFiApiVersionMetadataProvider](docs\src\EdFi.Tools.ApiPublisher.Core\Versioning\EdFiApiVersionMetadataProvider.md)`: A potential concrete implementation of the metadata provider interfaces.
*   `[ApiPublisherService](docs\src\EdFi.Tools.ApiPublisher.Core\Services\ApiPublisherService.md)`: The orchestrating service that likely uses `EdFiVersionsChecker`.