## Clean Architecture project setup workflow

### 1. Solution Structure Creation
- Create solution with `dotnet new sln -n {SolutionName}`
- Create Domain project: `dotnet new classlib -n {SolutionName}.Domain`
- Create Application project: `dotnet new classlib -n {SolutionName}.Application`
- Create Infrastructure project: `dotnet new classlib -n {SolutionName}.Infrastructure`
- Create Web API project: `dotnet new webapi -n {SolutionName}.Api`
- Create Test projects for each layer

### 2. Project Dependencies Setup
- Domain project: No external dependencies (pure business logic)
- Application project: Reference Domain only
- Infrastructure project: Reference Application and Domain
- API project: Reference Application and Infrastructure
- Test projects: Reference respective projects plus xUnit and NSubstitute

### 3. Domain Layer Implementation
- Create Entities folder with base Entity class
- Create ValueObjects folder with base ValueObject class
- Create DomainEvents folder with IDomainEvent interface
- Create Exceptions folder with domain-specific exceptions
- Add domain services and specifications as needed

### 4. Application Layer Setup
- Create Common folder with interfaces (IRepository, IUnitOfWork)
- Create Commands folder with command definitions and handlers
- Create Queries folder with query definitions and handlers
- Create DTOs folder for data transfer objects
- Create Exceptions folder for application-specific exceptions
- Add validation and mapping logic

### 5. Infrastructure Layer Configuration
- Create Persistence folder with DbContext and repositories
- Create Services folder for external service implementations
- Create Configuration folder for dependency injection setup
- Add Entity Framework Core with appropriate database provider
- Implement unit of work and repository patterns

### 6. API Layer Setup
- Configure dependency injection in Program.cs
- Set up middleware pipeline with error handling
- Configure JSON serialization with System.Text.Json
- Add authentication and authorization
- Set up OpenAPI/Swagger documentation
- Configure CORS and security headers