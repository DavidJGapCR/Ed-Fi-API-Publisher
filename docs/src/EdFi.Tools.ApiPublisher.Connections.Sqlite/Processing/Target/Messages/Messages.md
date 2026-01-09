## File: ResourceJsonMessage.cs

### 1. OVERVIEW
- **Purpose**: Defines a base message structure for transmitting resource JSON data and its associated URL.
- **Architectural Role**: Model
- **Key Responsibilities**:
    - Holds the relative URL of a resource.
    - Stores the JSON payload for a resource.
- **Design Patterns**: Base Class/Derived Class

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: None directly within this file.
- **Error Handling**: Not explicitly defined.
- **Performance**: Not critical for this model.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| (Constructor) | Initializes a new instance of the `ResourceJsonMessage` class. |

### 4. MAIN METHODS
N/A (This is a data model class with no significant methods beyond constructors and property accessors).

### 5. RELATIONSHIPS
- **Depends On**: [`Connections`](../../../../EdFi.Tools.ApiPublisher.Core/Configuration/ConnectionConfiguration.md), [`Version`](../../../../EdFi.Tools.ApiPublisher.Core/Helpers/Version.md)
- **Used By**: `KeyChangesJsonMessage`, `UpsertsJsonMessage`, `DeletesJsonMessage`