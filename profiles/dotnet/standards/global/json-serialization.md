## System.Text.Json serialization standards

- **Primary Library**: Use `System.Text.Json` for all JSON serialization, avoid Newtonsoft.Json
- **Naming Policy**: Use `JsonNamingPolicy.CamelCase` for consistent JavaScript-friendly property names
- **Property Naming**: Configure `PropertyNamingPolicy = JsonNamingPolicy.CamelCase` globally
- **Null Handling**: Use `DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull` to exclude null properties
- **Enum Serialization**: Use `JsonStringEnumConverter` for readable enum serialization
- **Custom Converters**: Create custom `JsonConverter<T>` for complex types that need special handling
- **Source Generators**: Use `JsonSourceGenerator` for AOT and performance optimization
- **Configuration**: Configure JSON options in `Program.cs` or through `IServiceCollection`

### Global Configuration
- **Web APIs**: Configure in `builder.Services.ConfigureHttpJsonOptions()` for minimal APIs
- **MVC Controllers**: Configure in `builder.Services.Configure<JsonOptions>()` for MVC
- **Consistency**: Ensure same JSON configuration across all entry points
- **Performance**: Use source generators for better performance in production

### Custom Converters
- **DateTime Handling**: Create converters for consistent date/time formatting
- **Decimal Precision**: Handle decimal precision for financial calculations
- **Complex Objects**: Use converters for objects that don't serialize naturally
- **Enum Extensions**: Create attribute-based enum converters for flexibility

### API Response Standards
- **Consistent Wrapping**: Use consistent response wrapper objects
- **Error Serialization**: Serialize errors with proper structure and details
- **Metadata**: Include metadata like pagination info in standardized format
- **Versioning**: Handle API versioning in JSON structure when needed

### Performance Considerations
- **Memory Usage**: Use `Utf8JsonWriter` for high-performance scenarios
- **Streaming**: Use streaming APIs for large JSON documents
- **Pooling**: Use `ArrayPool<byte>` for buffer management in hot paths
- **Caching**: Cache serialized responses when appropriate