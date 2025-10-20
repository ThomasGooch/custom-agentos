## Custom CQRS implementation standards

- **No MediatR Dependency**: Implement custom CQRS pattern without external libraries like MediatR
- **Command/Query Interfaces**: Define `ICommand`, `IQuery<TResult>`, `ICommandHandler<TCommand>`, `IQueryHandler<TQuery, TResult>`
- **Handler Registration**: Use dependency injection to register handlers with appropriate lifetimes
- **Single Responsibility**: Each handler should handle exactly one command or query type
- **Command Validation**: Validate commands before processing, return validation results
- **Query Optimization**: Optimize queries for read performance, use projections and specific DTOs

### Command Implementation
- **Command Definition**: Commands represent write operations and should not return data
- **Command Handlers**: Implement `ICommandHandler<TCommand>` for each command type
- **Result Pattern**: Return `Result<T>` or `CommandResult` to handle success/failure scenarios
- **Transactional Boundaries**: Ensure commands operate within proper transaction boundaries
- **Domain Events**: Trigger domain events from command handlers for side effects

### Query Implementation  
- **Query Definition**: Queries represent read operations and should be immutable
- **Query Handlers**: Implement `IQueryHandler<TQuery, TResult>` for each query type
- **Read Models**: Use specific DTOs/ViewModels optimized for UI consumption
- **Caching**: Implement caching strategies for frequently accessed queries
- **Pagination**: Support pagination for list queries with standardized parameters

### Dispatcher Pattern
- **Command Dispatcher**: Create `ICommandDispatcher` to route commands to appropriate handlers
- **Query Dispatcher**: Create `IQueryDispatcher` to route queries to appropriate handlers
- **Generic Resolution**: Use generic type resolution to find the correct handler
- **Error Handling**: Implement consistent error handling across all dispatchers
- **Logging**: Add logging and performance monitoring to dispatchers

### Validation and Error Handling
- **Command Validation**: Implement validation pipeline before command execution
- **Query Validation**: Validate query parameters and authorization
- **Exception Handling**: Use custom exceptions that map to appropriate HTTP status codes
- **Result Wrapping**: Wrap results in success/failure containers for consistent API responses