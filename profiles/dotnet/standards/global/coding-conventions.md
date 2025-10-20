## .NET coding conventions and style standards

- **C# Language Version**: Use latest stable C# language features (C# 12 for .NET 8)
- **File-Scoped Namespaces**: Use file-scoped namespace declarations for cleaner code
- **Global Using**: Define common global usings in `GlobalUsings.cs` file
- **Nullable Reference Types**: Enable nullable reference types project-wide
- **Record Types**: Use record types for DTOs and immutable data structures
- **Pattern Matching**: Leverage modern pattern matching for cleaner conditional logic
- **Expression-Bodied Members**: Use expression-bodied members for simple properties and methods

### Naming Conventions
- **PascalCase**: Use for classes, methods, properties, and public fields
- **camelCase**: Use for local variables, private fields, and parameters
- **Interface Prefix**: Start interface names with 'I' (IUserService)
- **Async Suffix**: Add 'Async' suffix to async method names
- **Generic Type Parameters**: Use single letters starting with 'T' (T, TKey, TValue)

### Code Organization
- **One Class Per File**: Keep one primary class per file with matching filename
- **Folder Structure**: Organize files in folders that reflect namespace hierarchy
- **Feature Folders**: Consider feature-based folder organization over technical layers
- **Constants**: Define constants in dedicated static classes or at class level
- **Extension Methods**: Place extension methods in dedicated static classes

### Modern C# Features
- **Init-Only Properties**: Use init-only properties for immutable objects
- **Primary Constructors**: Use primary constructors for simple classes (C# 12)
- **Required Properties**: Use required keyword for mandatory properties
- **Collection Expressions**: Use collection expressions for cleaner initialization
- **Using Declarations**: Prefer using declarations over using statements when appropriate

### Performance Considerations
- **Span<T> and Memory<T>**: Use for high-performance scenarios with arrays/strings
- **ValueTuple**: Use ValueTuple for multiple return values and temporary groupings
- **String Interpolation**: Use string interpolation with proper formatting
- **LINQ Optimization**: Be mindful of LINQ performance implications