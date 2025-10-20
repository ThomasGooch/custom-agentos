## NSubstitute mocking standards

- **Primary Mocking Library**: Use NSubstitute for all mocking scenarios, avoid Moq or other alternatives
- **Substitute Creation**: Use `Substitute.For<T>()` to create mock instances of interfaces and abstract classes
- **Return Configuration**: Use `.Returns()` to configure return values for method calls
- **Argument Matching**: Use `Arg.Any<T>()`, `Arg.Is<T>()` for flexible argument matching
- **Verification**: Use `.Received()` and `.DidNotReceive()` to verify method calls
- **Exception Throwing**: Use `.Throws<TException>()` to configure methods to throw exceptions
- **Property Setup**: Configure properties using `.Returns()` or direct assignment

### Substitute Configuration
- **Method Returns**: Configure method return values with `.Returns(value)` or `.Returns(callInfo => ...)`
- **Async Methods**: Use `.Returns(Task.FromResult(value))` or `.Returns(async () => value)` for async methods
- **Multiple Returns**: Use `.Returns(first, second, third)` for subsequent calls
- **Conditional Returns**: Use `.Returns(callInfo => ...)` for conditional logic based on arguments
- **Void Methods**: Configure void methods with `.When(x => x.Method()).Do(callInfo => ...)`

### Argument Matching
- **Specific Values**: Use exact values for precise matching
- **Any Value**: Use `Arg.Any<T>()` when specific argument value doesn't matter
- **Conditional Matching**: Use `Arg.Is<T>(x => condition)` for custom argument conditions
- **Complex Objects**: Use `Arg.Is<T>(x => x.Property == value)` for property-based matching
- **Multiple Arguments**: Mix specific values and argument matchers as needed

### Verification Patterns
- **Received Calls**: Use `.Received()` to verify a method was called exactly once
- **Received Count**: Use `.Received(count)` to verify specific number of calls
- **Multiple Verifications**: Use `.Received(Quantity.Exactly(n))`, `.Received(Quantity.AtLeast(n))`
- **No Calls**: Use `.DidNotReceive()` to verify a method was never called
- **Argument Verification**: Combine with argument matchers to verify specific calls

### Best Practices
- **Interface Mocking**: Always mock interfaces, not concrete classes
- **Minimal Setup**: Only configure behavior that's actually used in the test
- **Clear Verification**: Verify only the interactions that matter for the specific test
- **Substitute Scope**: Create fresh substitutes for each test to avoid cross-test pollution
- **Readable Tests**: Use descriptive variable names for substitutes (mockUserService, stubRepository)