# IncludeOnlyResourcesTests

**Purpose**: This class contains unit tests for the `IncludeOnlyResources` functionality within the API Publisher, specifically verifying that only the explicitly included resources are processed, and their dependencies or unrelated resources are not.

**Architectural Role**: Test Class

**Design Patterns**: Mocking (using `FakeItEasy`)

**Key Responsibilities**:
*   Verify that dependent resources are not fetched or published when only a parent resource is included.
*   Verify that unrelated resources are not fetched or published.
*   Assert that the logging accurately reflects the inclusion of a resource without its dependencies.

# TECHNICAL DETAILS

## Dependencies

This test class relies heavily on mocking frameworks to simulate external dependencies. The primary dependencies being mocked are:

*   `IFakeHttpRequestHandler`: Used to mock the behavior of source and target API request handlers, allowing assertions on whether specific API calls were made.
*   `MockRequests`: A utility class providing predefined API endpoint URLs for mocking.

# API REFERENCE

## Method Summary

| Method Name                                                                                              | Description                                                                                                                                  |
|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| `Should_NOT_attempt_to_publish_resources_that_are_dependencies_of_the_included_resources`                | Verifies that resources that are dependencies of an included resource are not attempted to be published (neither GET nor POST).              |
| `Should_attempt_to_publish_the_resource_that_is_included`                                                | Verifies that the explicitly included resource is attempted to be published (both GET and POST).                                             |
| `Should_reflect_the_processing_as_an_inclusion_without_its_dependencies_in_the_log`                     | Asserts that the logging output correctly indicates the inclusion of a resource without its dependencies at a DEBUG level.                   |
| `Should_NOT_attempt_to_publish_resources_that_are_not_dependencies_of_the_included_resource`           | Verifies that resources that are not dependencies of the included resource are not attempted to be published (neither GET nor POST).         |

# METHOD DOCUMENTATION

### `Should_NOT_attempt_to_publish_resources_that_are_dependencies_of_the_included_resources(string resourceCollectionName)`
<!-- METHOD: Should_NOT_attempt_to_publish_resources_that_are_dependencies_of_the_included_resources -->

**Purpose**: Verifies that when a resource is included, its dependencies are not fetched from the source or posted to the target.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| resourceCollectionName | `string` | The name of the resource collection to test, which is expected to be a dependency of an included resource. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- `FakeAsyncFunctionException`: If any of the mocked `MustNotHaveHappened` assertions fail.

**Example**:
```csharp
// Assuming 'students' is an included resource and 'studentSchoolAssociations' is a dependency
_fixture.Should_NOT_attempt_to_publish_resources_that_are_dependencies_of_the_included_resources("studentSchoolAssociations");
```

**Notes**:
- This test uses `A.CallTo(...).MustNotHaveHappened()` to assert that no HTTP GET or POST requests were made to the specified resource endpoints.
- The `A<HttpRequestMessage>.Ignored` parameter is used because the specific content of the request message is not relevant for this assertion.

<!-- END_METHOD: Should_NOT_attempt_to_publish_resources_that_are_dependencies_of_the_included_resources -->

### `Should_attempt_to_publish_the_resource_that_is_included()`
<!-- METHOD: Should_attempt_to_publish_the_resource_that_is_included -->

**Purpose**: Verifies that the explicitly included resource is indeed fetched from the source and posted to the target.

**Parameters**:
*None*

**Returns**: `void` - This method does not return a value.

**Throws**:
- `FakeAsyncFunctionException`: If any of the mocked `MustHaveHappened` assertions fail.

**Example**:
```csharp
_fixture.Should_attempt_to_publish_the_resource_that_is_included();
```

**Notes**:
- This test uses `A.CallTo(...).MustHaveHappened()` to assert that HTTP GET and POST requests were made to the "schools" resource endpoint.
- The `A<HttpRequestMessage>.Ignored` parameter is used because the specific content of the request message is not relevant for this assertion.

<!-- END_METHOD: Should_attempt_to_publish_the_resource_that_is_included -->

### `Should_reflect_the_processing_as_an_inclusion_without_its_dependencies_in_the_log()`
<!-- METHOD: Should_reflect_the_processing_as_an_inclusion_without_its_dependencies_in_the_log -->

**Purpose**: Asserts that the logging mechanism correctly records the action of including a resource without its dependencies at a DEBUG level.

**Parameters**:
*None*

**Returns**: `void` - This method does not return a value.

**Throws**:
- `AssertionException`: If the log events do not contain the expected message or level.

**Example**:
```csharp
_fixture.Should_reflect_the_processing_as_an_inclusion_without_its_dependencies_in_the_log();
```

**Notes**:
- This test checks the `LogEvents` collection for a specific message template indicating resource inclusion without dependencies.
- It also verifies that the log event's level is `LogEventLevel.Debug`.

<!-- END_METHOD: Should_reflect_the_processing_as_an_inclusion_without_its_dependencies_in_the_log -->

### `Should_NOT_attempt_to_publish_resources_that_are_not_dependencies_of_the_included_resource(string resourceCollectionName)`
<!-- METHOD: Should_NOT_attempt_to_publish_resources_that_are_not_dependencies_of_the_included_resource -->

**Purpose**: Verifies that resources that are neither included nor dependencies of included resources are not attempted to be published.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| resourceCollectionName | `string` | The name of the resource collection to test, which is expected to be unrelated to the included resources. |

**Returns**: `void` - This method does not return a value.

**Throws**:
- `FakeAsyncFunctionException`: If any of the mocked `MustNotHaveHappened` assertions fail.

**Example**:
```csharp
_fixture.Should_NOT_attempt_to_publish_resources_that_are_not_dependencies_of_the_included_resource("educationOrganizationNetworks");
```

**Notes**:
- This test uses `A.CallTo(...).MustNotHaveHappened()` to assert that no HTTP GET or POST requests were made to the specified resource endpoints.
- The `A<HttpRequestMessage>.Ignored` parameter is used because the specific content of the request message is not relevant for this assertion.

<!-- END_METHOD: Should_NOT_attempt_to_publish_resources_that_are_not_dependencies_of_the_included_resource -->

# USAGE EXAMPLES

This class is designed for unit testing and is not intended for direct instantiation or usage in application code. It is executed by a testing framework (e.g., NUnit, xUnit) to validate the behavior of the `IncludeOnlyResources` processing logic.

# RELATIONSHIPS

## Depends On
*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: Used for versioning information, likely in the context of API interactions.
*   `[Options](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: Represents configuration settings for the API Publisher.
*   `[EdFiApiConstants](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\EdFiApiConstants.md)`: Provides constants related to the Ed-Fi API structure.
*   `[using](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: The core processing logic for streaming resources.
*   `[MockRequests](docs\src\EdFi.Tools.ApiPublisher.Tests\MockRequests.md)`: Helper class for defining mock API request URLs.
*   `[ChangeProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\ChangeProcessor.md)`: The main component responsible for processing changes.
*   `[IFakeHttpRequestHandler](docs\src\EdFi.Tools.ApiPublisher.Tests\IFakeHttpRequestHandler.md)`: Interface for faking HTTP request handlers.
*   `[ChangeProcessorConfiguration](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ChangeProcessorConfiguration.md)`: Configuration specific to the Change Processor.

## Used By
*   This class is a test class and is not directly "used by" other application components. It is invoked by the test runner.

## See Also
*   `[StreamingResourceProcessor](docs\src\EdFi.Tools.ApiPublisher.Core\Processing\StreamingResourceProcessor.md)`: The component whose behavior is being tested.
*   `[ApiPublisherSettings](docs\src\EdFi.Tools.ApiPublisher.Core\Configuration\ApiPublisherSettings.md)`: The configuration object that likely dictates which resources are included.