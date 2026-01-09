## File: TextFormatter.cs

### 1. OVERVIEW
- **Purpose**: Provides a custom text formatter for Serilog logs, allowing for flexible message formatting.
- **Architectural Role**: Utility/Helper
- **Key Responsibilities**:
    - Formats `LogEvent` objects into a human-readable string based on a specified format.
    - Extracts and maps relevant log event properties (Timestamp, Level, ThreadId, SourceContext, Message, Exception) for formatting.
    - Leverages `SmartFormat` for advanced string formatting capabilities.
- **Design Patterns**: Strategy (for formatting logic)

### 2. KEY TECHNICAL DETAILS
- **Dependencies**: `Serilog.Events.LogEvent`, `Serilog.Formatting.ITextFormatter`, `SmartFormat`, `System.IO.TextWriter`, `System.Environment`.
- **Error Handling**: Includes a try-catch block to gracefully handle exceptions during log formatting, writing an error message to the output if formatting fails.
- **Performance**: Uses `SmartFormat` which is generally efficient for string formatting.

### 3. METHOD SUMMARY
| Method | Description |
|--------|-------------|
| `TextFormatter(string format)` | Initializes the formatter with a custom or default log message format. |
| `Format(LogEvent logEvent, TextWriter output)` | Formats a `LogEvent` and writes it to the provided `TextWriter`. |

### 4. MAIN METHODS
- **`Format(LogEvent logEvent, TextWriter output)`**
    - **Purpose**: Formats a `LogEvent` into a string and writes it to the output.
    - **Key Parameters**:
        - `logEvent`: The Serilog log event to format.
        - `output`: The `TextWriter` to write the formatted log to.
    - **Returns**: `void`

### 5. RELATIONSHIPS
- **Depends On**: `SmartFormat`, `Serilog.Events.LogEvent`, `Serilog.Formatting.ITextFormatter`, `System.IO.TextWriter`, `System.Environment`.
- **Used By**: Classes that require custom log formatting.