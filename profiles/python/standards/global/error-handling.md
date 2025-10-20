## Python error handling standards

- **Exception Hierarchy**: Create custom exceptions that inherit from appropriate built-in exceptions
- **Specific Exceptions**: Catch specific exceptions rather than bare `except:` clauses
- **Exception Chaining**: Use `raise ... from ...` to preserve exception context
- **Resource Management**: Use context managers (`with` statements) for resource cleanup
- **Logging**: Log exceptions with full tracebacks using `logger.exception()`
- **Error Messages**: Include relevant context and actionable information in error messages
- **Fail Fast**: Validate inputs early and raise exceptions immediately when validation fails
- **Recovery Patterns**: Implement retry logic with exponential backoff for transient failures
- **Exception Documentation**: Document raised exceptions in function docstrings
- **Finally Blocks**: Use `finally` blocks only for cleanup that must happen regardless of exceptions
- **Custom Exception Attributes**: Add relevant attributes to custom exceptions for programmatic handling
- **Graceful Degradation**: Handle non-critical failures gracefully without crashing the application