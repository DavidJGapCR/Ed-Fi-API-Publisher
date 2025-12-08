# SqlServerConfiguration

## CLASS OVERVIEW

**Purpose**: Represents the configuration structure for storing API publisher settings within a SQL Server database.
**Architectural Role**: Configuration Model
**Design Patterns**: Not applicable. This is a simple data structure.
**Key Responsibilities**:
*   Define the hierarchical structure for SQL Server specific configuration.
*   Hold the connection string required to access the SQL Server database.

## TECHNICAL DETAILS

### Configuration

The `SqlServerConfigurationStore` class acts as a container for `SqlServerConfiguration`. The `SqlServer` property within `SqlServerConfigurationStore` is expected to be populated with an instance of `SqlServerConfiguration`, which contains the actual database connection details.

### Dependencies

This class does not have any direct external code dependencies. It serves as a data structure.

## API REFERENCE

### Property Summary

| Property Name | Type | Description |
|---|---|---|
| `SqlServer` | `SqlServerConfiguration` | Configuration settings specific to the SQL Server data store. |

### Property Documentation

#### `SqlServer`

**Purpose**: Gets or sets the SQL Server specific configuration.

**Type**: `SqlServerConfiguration`

**Notes**: This property holds the details necessary to connect to and interact with the SQL Server database.

---

# SqlServerConfiguration

## CLASS OVERVIEW

**Purpose**: Holds the connection string for a SQL Server database.
**Architectural Role**: Configuration Model
**Design Patterns**: Not applicable. This is a simple data structure.
**Key Responsibilities**:
*   Store the database connection string.

## TECHNICAL DETAILS

### Configuration

This class is intended to be serialized and deserialized from a configuration source (e.g., JSON, XML). The `ConnectionString` property is the primary piece of configuration data.

## API REFERENCE

### Property Summary

| Property Name | Type | Description |
|---|---|---|
| `ConnectionString` | `string` | The SQL Server connection string. |

### Property Documentation

#### `ConnectionString`

**Purpose**: Gets or sets the SQL Server connection string.

**Type**: `string`

**Notes**: This string contains all the necessary information for establishing a connection to the SQL Server database, such as server name, database name, authentication credentials, etc.

## RELATIONSHIPS

### Depends On

*   `[Version](docs\src\EdFi.Tools.ApiPublisher.Core\Helpers\Version.md)`: This dependency is listed in the provided context but is not directly utilized by the `SqlServerConfiguration` or `SqlServerConfigurationStore` classes themselves. It might be a dependency of a class that *uses* these configuration classes.

### Used By

*   Classes that deserialize configuration data and require SQL Server connection details.

### See Also

*   `SqlServerConfigurationStore`: The parent configuration object that contains `SqlServerConfiguration`.