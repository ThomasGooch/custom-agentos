## .NET testing project setup workflow

### 1. Test Project Structure
- Create test projects matching source project structure
- Use naming convention: `{ProjectName}.Tests` or `{ProjectName}.UnitTests`
- Add separate integration test projects: `{ProjectName}.IntegrationTests`
- Create shared test utilities project for common helpers
- Set up test data builders and object mothers

### 2. Testing Framework Configuration
- Add xUnit framework with test runner packages
- Add NSubstitute for mocking dependencies
- Add FluentAssertions for readable assertions (optional)
- Configure test project settings in .csproj file
- Set up code coverage tools and reporting

### 3. Unit Test Organization
- Create test classes matching source classes with `Tests` suffix
- Use descriptive test method names following conventions
- Organize tests with nested classes for different scenarios
- Create base test classes for common setup and utilities
- Implement proper test isolation and cleanup

### 4. Mock and Substitute Setup
- Create factory methods for common substitutes
- Set up extension methods for substitute configuration
- Implement builders for complex test data creation
- Create helper methods for common verification patterns
- Ensure proper substitute lifecycle management

### 5. Integration Test Configuration
- Set up WebApplicationFactory for API integration tests
- Configure test database with Entity Framework In-Memory or TestContainers
- Create test fixtures for expensive setup operations
- Implement test data seeding and cleanup strategies
- Configure test-specific application settings

### 6. Test Execution and Reporting
- Configure parallel test execution settings
- Set up continuous integration test automation
- Add code coverage measurement and reporting
- Configure test categorization with traits and collections
- Implement performance and load testing scenarios

### 7. Advanced Testing Patterns
- Create architectural tests to enforce design rules
- Implement property-based testing for complex scenarios
- Set up mutation testing for test quality validation
- Add benchmark tests for performance validation
- Create end-to-end tests for critical user journeys