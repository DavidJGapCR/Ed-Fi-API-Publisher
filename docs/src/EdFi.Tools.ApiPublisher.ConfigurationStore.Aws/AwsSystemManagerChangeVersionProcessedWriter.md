# AwsSystemManagerChangeVersionProcessedWriter

**Purpose**: Writes the last processed change version for a given source and target connection pair to AWS Systems Manager Parameter Store.
**Architectural Role**: Configuration Repository / Service
**Design Patterns**: Dependency Injection (via `IAmazonSimpleSystemsManagement`), Repository (abstracting data persistence for change versions)
**Key Responsibilities**:
*   Persisting the last processed change version to AWS Systems Manager Parameter Store.
*   Reading existing processed change versions from AWS Systems Manager Parameter Store.
*   Handling the creation of new parameters if they do not exist.

## TECHNICAL DETAILS

### Dependencies

This class relies on the following external services and libraries:
*   **Amazon.SimpleSystemsManagement**: For interacting with AWS Systems Manager Parameter Store.
*   **Microsoft.Extensions.Configuration**: For retrieving AWS configuration settings.
*   **Newtonsoft.Json**: For serializing and deserializing JSON data stored in Parameter Store.
*   **Serilog**: For logging information and errors.
*   **EdFi.Tools.ApiPublisher.Core.Configuration**: For configuration-related helpers.
*   **EdFi.Tools.ApiPublisher.Core.Processing**: For the `IChangeVersionProcessedWriter` interface.

### Configuration

The class expects AWS configuration to be available through `Microsoft.Extensions.Configuration`. Specifically, it looks for a section named "awsParameterStore" within the configuration, which should contain the necessary AWS credentials and region information. This is typically achieved by calling `configurationStoreSection.GetAWSOptions("awsParameterStore")`.

### Error Handling

The class implements error handling for the following scenarios:
*   **Parameter Not Found**: If the parameter storing change versions does not exist in AWS Parameter Store, a new one will be created. This is logged as a debug message.
*   **AWS API Errors**: If an error occurs during the `GetParameterAsync` or `PutParameterAsync` operations (e.g., authentication issues, network problems, insufficient permissions), a generic `System.Exception` is thrown with a descriptive message including the AWS response status code.

### Performance Considerations

*   The `ConfigureAwait(false)` method is used throughout the asynchronous operations to avoid potential deadlocks and improve performance in ASP.NET applications.
*   The serialization and deserialization of JSON are performed using `Newtonsoft.Json`, which is generally efficient for this purpose.

### Thread Safety

The class itself is designed to be thread-safe. The `ILogger` instance is static and thread-safe. The `SetProcessedChangeVersionAsync` method operates on distinct parameters based on `sourceConnectionName`, and the AWS SDK is designed to be thread-safe. However, callers should ensure that concurrent calls to `SetProcessedChangeVersionAsync` with the same `sourceConnectionName` and `targetConnectionName` are managed appropriately if strict ordering is required, though the `Overwrite = true` flag in `PutParameterRequest` ensures the latest value will prevail.

## API REFERENCE

### Method Summary

| Method Name                        | Description                                                                                                                                                           |
| :--------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SetProcessedChangeVersionAsync` | Asynchronously sets the processed change version for a given source and target connection pair in AWS Systems Manager Parameter Store.                               |

### Property Summary

This class does not expose any public properties.

## METHOD DOCUMENTATION

### `Task SetProcessedChangeVersionAsync(string sourceConnectionName, string targetConnectionName, long changeVersion, IConfigurationSection configurationStoreSection)`
<!-- METHOD: SetProcessedChangeVersionAsync -->

**Purpose**: Asynchronously sets the processed change version for a given source and target connection pair in AWS Systems Manager Parameter Store.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| `sourceConnectionName` | `string` | The name of the source API connection for which the change version is being processed. |
| `targetConnectionName` | `string` | The name of the target API connection to which the changes are being applied. |
| `changeVersion` | `long` | The change version that has been successfully processed. |
| `configurationStoreSection` | `IConfigurationSection` | The configuration section containing AWS Parameter Store settings. |

**Returns**: `Task` - A task representing the asynchronous operation.

**Throws**:
- `Exception`: If there is an error reading from or writing to AWS Systems Manager Parameter Store, or if the AWS API returns an error status code.

**Example**:
```csharp
// Assuming you have configuration and AWS client setup
var configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json")
    .Build();

var awsConfigSection = configuration.GetSection("AwsParameterStore"); // Assuming your AWS config is under this section

var writer = new AwsSystemManagerChangeVersionProcessedWriter();
await writer.SetProcessedChangeVersionAsync("SourceApi", "TargetApi", 12345L, awsConfigSection);
```

**Notes**:
- This method retrieves AWS client configuration from the provided `configurationStoreSection`.
- It constructs a parameter name in the format `"{sourceConnectionName}/lastChangeVersionsProcessed"`.
- It reads the current JSON object from Parameter Store, updates the `targetConnectionName` property with the new `changeVersion`, and then writes the updated JSON back.
- If the parameter does not exist, it will be created.
- The `Overwrite` property is set to `true` to ensure the parameter is updated.

<!-- END_METHOD: SetProcessedChangeVersionAsync -->

## USAGE EXAMPLES

### Basic Usage

This example demonstrates how to instantiate `AwsSystemManagerChangeVersionProcessedWriter` and use it to record a processed change version.

```csharp
using Microsoft.Extensions.Configuration;
using EdFi.Tools.ApiPublisher.ConfigurationStore.Aws;
using System.Threading.Tasks;

// Assume configuration is loaded from appsettings.json or other sources
var configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json")
    .Build();

// Get the specific configuration section for AWS Parameter Store
// Ensure your appsettings.json has a section like:
// "AwsParameterStore": {
//   "Region": "us-east-1",
//   "Profile": "default" // or your specific profile
// }
var awsParameterStoreConfigSection = configuration.GetSection("AwsParameterStore");

var sourceApiName = "EdFiApiProduction";
var targetApiName = "EdFiApiStaging";
var lastProcessedVersion = 56789L;

var changeVersionWriter = new AwsSystemManagerChangeVersionProcessedWriter();

try
{
    await changeVersionWriter.SetProcessedChangeVersionAsync(
        sourceApiName,
        targetApiName,
        lastProcessedVersion,
        awsParameterStoreConfigSection);

    Console.WriteLine($"Successfully updated processed change version for {sourceApiName} -> {targetApiName} to {lastProcessedVersion}.");
}
catch (Exception ex)
{
    Console.Error.WriteLine($"Error updating change version: {ex.Message}");
}
```

## RELATIONSHIPS

### Depends On
- `[IAmazonSimpleSystemsManagement](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IAmazonSimpleSystemsManagement.md)`: Interface for AWS Systems Manager client operations.
- `[IChangeVersionProcessedWriter](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\IChangeVersionProcessedWriter.md)`: Interface defining the contract for writing processed change versions.
- `[ConfigurationStoreHelper](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConfigurationStoreHelper.md)`: Helper class for generating configuration keys.
- `[GetAWSOptions](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ConfigurationExtensions.md)`: Extension method to retrieve AWS options from configuration.

### Used By
- `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: Likely uses this writer to persist the state of processed change versions during streaming operations.

### See Also
- `[AwsSystemManagerConfigurationStore](docs\src\EdFi.Tools.ApiPublisher.ConfigurationStore.Aws\AwsSystemManagerConfigurationStore.md)`: Another class that likely interacts with AWS Systems Manager for configuration storage.