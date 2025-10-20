## xUnit testing standards for .NET

- **Primary Framework**: Use xUnit as the primary testing framework for all .NET projects
- **Test Project Naming**: Use `{ProjectName}.Tests` or `{ProjectName}.UnitTests` convention
- **Test Class Naming**: Match test class names to the class under test with `Tests` suffix
- **Test Method Naming**: Use descriptive names following `MethodName_StateUnderTest_ExpectedBehavior` pattern
- **Async Tests**: Use `async Task` for async tests, never use `async void`
- **Test Categories**: Use `[Trait]` attribute to categorize tests (Unit, Integration, Performance)
- **Test Data**: Use `[Theory]` with `[InlineData]` or `[MemberData]` for parameterized tests
- **Fixtures**: Use `IClassFixture<T>` for shared setup across test class, `ICollectionFixture<T>` for shared setup across multiple classes

### Test Organization
- **Arrange-Act-Assert**: Structure tests using clear AAA pattern with blank lines between sections
- **One Assertion**: Focus on one logical assertion per test method
- **Test Setup**: Use constructor for test class setup, `IDisposable` for cleanup
- **Shared Context**: Use fixtures for expensive setup operations (database, web server)
- **Test Collections**: Group related test classes using `[Collection]` attribute when needed

### Assertion Patterns
- **xUnit Assertions**: Use xUnit's built-in assertions (`Assert.Equal`, `Assert.True`, etc.)
- **FluentAssertions**: Consider FluentAssertions for complex assertions and better error messages
- **Exception Testing**: Use `Assert.Throws<T>()` or `Assert.ThrowsAsync<T>()` for exception testing
- **Null Checks**: Use `Assert.NotNull()` and `Assert.Null()` explicitly
- **Collection Assertions**: Use collection-specific assertions (`Assert.Empty`, `Assert.Single`, `Assert.Contains`)

### Integration Testing
- **WebApplicationFactory**: Use `WebApplicationFactory<T>` for integration testing of web APIs
- **Test Database**: Use in-memory database or test containers for database integration tests
- **HTTP Client**: Create HTTP client through WebApplicationFactory for API testing
- **Configuration**: Override configuration settings for test environment
- **Test Data**: Use builders or factories for creating test data consistently

### Performance and Parallel Execution
- **Parallel Tests**: Design tests to run in parallel (xUnit default), avoid shared mutable state
- **Test Isolation**: Ensure tests are isolated and don't depend on execution order
- **Resource Management**: Properly dispose of resources to prevent test interference
- **Skip Long Tests**: Use `[Fact(Skip = "reason")]` for tests that should be temporarily disabled