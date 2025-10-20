## Clean Architecture standards for .NET

- **Layer Organization**: Organize code in 4 main layers: Domain, Application, Infrastructure, Presentation
- **Dependency Direction**: Dependencies flow inward - outer layers depend on inner layers, never the reverse
- **Domain Layer**: Contains entities, value objects, domain events, and domain services with no external dependencies
- **Application Layer**: Contains use cases, interfaces, DTOs, and application services
- **Infrastructure Layer**: Contains data access, external services, file systems, and framework-specific implementations
- **Presentation Layer**: Contains controllers, API endpoints, UI components, and external interfaces

### Domain Layer Principles
- **Rich Domain Models**: Entities contain business logic and invariants, not just data
- **Value Objects**: Use value objects for concepts without identity (Money, Email, Address)
- **Domain Events**: Implement domain events for cross-aggregate communication
- **Aggregates**: Design aggregates with clear boundaries and consistency rules
- **Domain Services**: Use domain services for business logic that doesn't belong to a single entity

### Application Layer Patterns
- **Use Cases**: Each use case represents a single business operation
- **Command/Query Separation**: Separate commands (write operations) from queries (read operations)
- **Interface Segregation**: Define focused interfaces for external dependencies
- **DTOs**: Use DTOs for data transfer between layers, never expose domain entities directly
- **Validation**: Implement input validation in application services before calling domain logic

### Dependency Injection
- **Constructor Injection**: Use constructor injection for required dependencies
- **Interface Abstractions**: Depend on interfaces, not concrete implementations
- **Service Lifetimes**: Use appropriate lifetimes (Transient, Scoped, Singleton)
- **Factory Pattern**: Use factories for complex object creation scenarios