## FastAPI development standards

- **Async by Default**: Use async/await for all endpoint handlers unless blocking I/O is specifically required
- **Pydantic Models**: Define request/response models using Pydantic for automatic validation and documentation
- **Dependency Injection**: Use FastAPI's dependency injection system for database connections, authentication, and shared logic
- **Router Organization**: Split endpoints into logical routers grouped by domain/resource (users, auth, products, etc.)
- **Status Code Constants**: Use `status` module constants instead of magic numbers (`status.HTTP_201_CREATED`)
- **Exception Handling**: Create custom HTTPException classes for consistent error responses
- **Background Tasks**: Use FastAPI's BackgroundTasks for non-blocking operations after request completion
- **Middleware**: Implement CORS, authentication, logging as middleware rather than per-endpoint decorators
- **OpenAPI Documentation**: Use docstrings and Pydantic model descriptions to generate comprehensive API docs
- **Path Parameters**: Validate path parameters with Pydantic models or Path() dependencies
- **Query Parameters**: Use Query() for complex query parameter validation and documentation