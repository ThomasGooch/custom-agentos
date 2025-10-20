# .NET Profile Tutorial: Building a Bookstore API with ASP.NET Core

This comprehensive tutorial shows how to use AgentOS with the **.NET profile** to build a professional bookstore API using ASP.NET Core, Entity Framework Core, and modern .NET development practices.

## Prerequisites

- .NET 8.0+ SDK installed
- Basic knowledge of C# and web APIs
- AgentOS installed and configured
- Understanding of REST API principles

## What is the .NET Profile?

The .NET profile extends the default profile with:
- **C# language standards**: Coding conventions, nullable reference types, modern C# features
- **ASP.NET Core patterns**: Controllers, middleware, dependency injection, configuration
- **Entity Framework Core**: Code-first migrations, DbContext patterns, LINQ
- **Testing frameworks**: xUnit, NUnit, integration testing patterns
- **Package management**: NuGet, project references, solution structure
- **Enterprise patterns**: Clean Architecture, CQRS, repository patterns

## Step 1: Project Setup with .NET Profile

### Install AgentOS with .NET Profile

```bash
# Navigate to your bookstore project
cd BookstoreApi

# Install AgentOS with .NET profile
~/agent-os/scripts/project-install.sh --profile dotnet

# Verify .NET-specific configurations
ls -la .agent-os/profiles/dotnet/
```

### Initialize .NET Solution

```bash
# Create solution and project structure
dotnet new sln -n BookstoreApi
dotnet new webapi -n BookstoreApi.Api -o src/BookstoreApi.Api
dotnet new classlib -n BookstoreApi.Core -o src/BookstoreApi.Core
dotnet new classlib -n BookstoreApi.Infrastructure -o src/BookstoreApi.Infrastructure
dotnet new xunit -n BookstoreApi.Tests -o tests/BookstoreApi.Tests

# Add projects to solution
dotnet sln add src/BookstoreApi.Api/BookstoreApi.Api.csproj
dotnet sln add src/BookstoreApi.Core/BookstoreApi.Core.csproj
dotnet sln add src/BookstoreApi.Infrastructure/BookstoreApi.Infrastructure.csproj
dotnet sln add tests/BookstoreApi.Tests/BookstoreApi.Tests.csproj
```

### Product Planning for .NET API

```bash
/plan-product
```

Example responses optimized for .NET:
- **Product Mission**: "A scalable bookstore API using ASP.NET Core with Clean Architecture"
- **Technology Stack**: ASP.NET Core 8, Entity Framework Core, SQL Server, AutoMapper, FluentValidation
- **Architecture**: Clean Architecture with CQRS pattern
- **Features**: RESTful API, JWT authentication, comprehensive logging, health checks

## Step 2: .NET-Specific Development Workflow

### Feature 1: Clean Architecture Foundation

```bash
/new-spec
```

Specify:
- **Feature**: ".NET Clean Architecture Setup"
- **Requirements**:
  - Clean Architecture project structure
  - Dependency injection configuration
  - Entity Framework Core setup
  - API versioning
  - Global error handling
  - Logging with Serilog
  - Health checks implementation

```bash
/create-spec
```

The .NET profile generates specifications including:
- Clean Architecture folder structure
- Proper project dependencies
- Entity Framework context configuration
- API controllers with proper routing
- Middleware pipeline setup
- Configuration management

```bash
/implement-spec
```

This creates a professional .NET solution structure:

```
BookstoreApi/
├── src/
│   ├── BookstoreApi.Api/          # Presentation layer
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   ├── Extensions/
│   │   ├── Program.cs
│   │   └── appsettings.json
│   ├── BookstoreApi.Core/         # Domain layer
│   │   ├── Entities/
│   │   ├── Interfaces/
│   │   ├── Services/
│   │   └── DTOs/
│   └── BookstoreApi.Infrastructure/ # Infrastructure layer
│       ├── Data/
│       ├── Repositories/
│       └── Services/
├── tests/
│   ├── BookstoreApi.Tests/        # Unit tests
│   └── BookstoreApi.IntegrationTests/ # Integration tests
├── BookstoreApi.sln
└── global.json
```

### Feature 2: Book Management with Entity Framework

```bash
/new-spec
```

Specify:
- **Feature**: "Book CRUD with Entity Framework Core"
- **Requirements**:
  - Book entity with proper validation
  - Repository pattern implementation
  - Entity Framework migrations
  - AutoMapper configuration
  - FluentValidation rules
  - Comprehensive error handling

The .NET profile ensures:

#### Entities (`src/BookstoreApi.Core/Entities/Book.cs`)
```csharp
using System.ComponentModel.DataAnnotations;

namespace BookstoreApi.Core.Entities
{
    public class Book : BaseEntity
    {
        [Required]
        [StringLength(200, MinimumLength = 1)]
        public string Title { get; set; } = string.Empty;

        [Required]
        [StringLength(13, MinimumLength = 10)]
        [RegularExpression(@"^\d{10}(\d{3})?$")]
        public string ISBN { get; set; } = string.Empty;

        [Required]
        [Range(0.01, double.MaxValue)]
        public decimal Price { get; set; }

        [StringLength(100)]
        public string? Author { get; set; }

        [StringLength(50)]
        public string? Category { get; set; }

        public DateTime PublishedDate { get; set; }
        public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
        public DateTime? UpdatedAt { get; set; }
    }

    public abstract class BaseEntity
    {
        public int Id { get; set; }
    }
}
```

#### DTOs (`src/BookstoreApi.Core/DTOs/BookDto.cs`)
```csharp
using FluentValidation;

namespace BookstoreApi.Core.DTOs
{
    public record CreateBookDto(
        string Title,
        string ISBN,
        decimal Price,
        string? Author = null,
        string? Category = null,
        DateTime? PublishedDate = null
    );

    public record UpdateBookDto(
        int Id,
        string Title,
        string ISBN,
        decimal Price,
        string? Author = null,
        string? Category = null,
        DateTime? PublishedDate = null
    );

    public record BookResponseDto(
        int Id,
        string Title,
        string ISBN,
        decimal Price,
        string? Author,
        string? Category,
        DateTime PublishedDate,
        DateTime CreatedAt,
        DateTime? UpdatedAt
    );

    public class CreateBookDtoValidator : AbstractValidator<CreateBookDto>
    {
        public CreateBookDtoValidator()
        {
            RuleFor(x => x.Title)
                .NotEmpty()
                .MaximumLength(200);

            RuleFor(x => x.ISBN)
                .NotEmpty()
                .Matches(@"^\d{10}(\d{3})?$")
                .WithMessage("ISBN must be 10 or 13 digits");

            RuleFor(x => x.Price)
                .GreaterThan(0)
                .ScalePrecision(2, 10);
        }
    }
}
```

#### Repository Pattern (`src/BookstoreApi.Infrastructure/Repositories/BookRepository.cs`)
```csharp
using BookstoreApi.Core.Entities;
using BookstoreApi.Core.Interfaces;
using BookstoreApi.Infrastructure.Data;
using Microsoft.EntityFrameworkCore;

namespace BookstoreApi.Infrastructure.Repositories
{
    public class BookRepository : IBookRepository
    {
        private readonly BookstoreDbContext _context;

        public BookRepository(BookstoreDbContext context)
        {
            _context = context;
        }

        public async Task<IEnumerable<Book>> GetAllAsync(
            int pageNumber = 1, 
            int pageSize = 10,
            CancellationToken cancellationToken = default)
        {
            return await _context.Books
                .AsNoTracking()
                .Skip((pageNumber - 1) * pageSize)
                .Take(pageSize)
                .ToListAsync(cancellationToken);
        }

        public async Task<Book?> GetByIdAsync(int id, CancellationToken cancellationToken = default)
        {
            return await _context.Books
                .AsNoTracking()
                .FirstOrDefaultAsync(b => b.Id == id, cancellationToken);
        }

        public async Task<Book> CreateAsync(Book book, CancellationToken cancellationToken = default)
        {
            _context.Books.Add(book);
            await _context.SaveChangesAsync(cancellationToken);
            return book;
        }

        public async Task<Book> UpdateAsync(Book book, CancellationToken cancellationToken = default)
        {
            book.UpdatedAt = DateTime.UtcNow;
            _context.Books.Update(book);
            await _context.SaveChangesAsync(cancellationToken);
            return book;
        }

        public async Task DeleteAsync(int id, CancellationToken cancellationToken = default)
        {
            var book = await _context.Books.FindAsync(id, cancellationToken);
            if (book != null)
            {
                _context.Books.Remove(book);
                await _context.SaveChangesAsync(cancellationToken);
            }
        }
    }
}
```

#### API Controllers (`src/BookstoreApi.Api/Controllers/BooksController.cs`)
```csharp
using AutoMapper;
using BookstoreApi.Core.DTOs;
using BookstoreApi.Core.Interfaces;
using Microsoft.AspNetCore.Mvc;
using FluentValidation;

namespace BookstoreApi.Api.Controllers
{
    [ApiController]
    [Route("api/v{version:apiVersion}/[controller]")]
    [ApiVersion("1.0")]
    public class BooksController : ControllerBase
    {
        private readonly IBookRepository _bookRepository;
        private readonly IMapper _mapper;
        private readonly IValidator<CreateBookDto> _createValidator;
        private readonly ILogger<BooksController> _logger;

        public BooksController(
            IBookRepository bookRepository,
            IMapper mapper,
            IValidator<CreateBookDto> createValidator,
            ILogger<BooksController> logger)
        {
            _bookRepository = bookRepository;
            _mapper = mapper;
            _createValidator = createValidator;
            _logger = logger;
        }

        /// <summary>
        /// Get all books with pagination
        /// </summary>
        [HttpGet]
        [ProducesResponseType(typeof(IEnumerable<BookResponseDto>), StatusCodes.Status200OK)]
        public async Task<ActionResult<IEnumerable<BookResponseDto>>> GetBooks(
            [FromQuery] int pageNumber = 1,
            [FromQuery] int pageSize = 10,
            CancellationToken cancellationToken = default)
        {
            _logger.LogInformation("Retrieving books - Page: {PageNumber}, Size: {PageSize}", 
                pageNumber, pageSize);

            var books = await _bookRepository.GetAllAsync(pageNumber, pageSize, cancellationToken);
            var bookDtos = _mapper.Map<IEnumerable<BookResponseDto>>(books);

            return Ok(bookDtos);
        }

        /// <summary>
        /// Get a specific book by ID
        /// </summary>
        [HttpGet("{id:int}")]
        [ProducesResponseType(typeof(BookResponseDto), StatusCodes.Status200OK)]
        [ProducesResponseType(StatusCodes.Status404NotFound)]
        public async Task<ActionResult<BookResponseDto>> GetBook(
            int id, 
            CancellationToken cancellationToken = default)
        {
            var book = await _bookRepository.GetByIdAsync(id, cancellationToken);
            
            if (book == null)
            {
                _logger.LogWarning("Book with ID {BookId} not found", id);
                return NotFound($"Book with ID {id} not found");
            }

            var bookDto = _mapper.Map<BookResponseDto>(book);
            return Ok(bookDto);
        }

        /// <summary>
        /// Create a new book
        /// </summary>
        [HttpPost]
        [ProducesResponseType(typeof(BookResponseDto), StatusCodes.Status201Created)]
        [ProducesResponseType(StatusCodes.Status400BadRequest)]
        public async Task<ActionResult<BookResponseDto>> CreateBook(
            [FromBody] CreateBookDto createBookDto,
            CancellationToken cancellationToken = default)
        {
            var validationResult = await _createValidator.ValidateAsync(createBookDto, cancellationToken);
            if (!validationResult.IsValid)
            {
                return BadRequest(validationResult.Errors);
            }

            var book = _mapper.Map<Book>(createBookDto);
            var createdBook = await _bookRepository.CreateAsync(book, cancellationToken);
            var responseDto = _mapper.Map<BookResponseDto>(createdBook);

            _logger.LogInformation("Book created with ID {BookId}", createdBook.Id);

            return CreatedAtAction(
                nameof(GetBook),
                new { id = createdBook.Id },
                responseDto);
        }
    }
}
```

### Feature 3: Advanced .NET Patterns

```bash
/new-spec
```

Specify:
- **Feature**: "Advanced Search with CQRS Pattern"
- **Requirements**:
  - CQRS implementation with MediatR
  - Complex search queries
  - Caching with Redis
  - Background services
  - JWT authentication
  - Rate limiting

## Step 3: .NET Profile Standards

### Code Quality Standards

The .NET profile enforces:

#### Nullable Reference Types
```csharp
#nullable enable

public class BookService : IBookService
{
    public async Task<Book?> GetByIdAsync(int id)
    {
        // Proper nullable return type handling
    }

    public async Task<Book> CreateAsync(CreateBookDto dto)
    {
        ArgumentNullException.ThrowIfNull(dto);
        // Implementation
    }
}
```

#### Dependency Injection Patterns
```csharp
// Program.cs
using BookstoreApi.Core.Interfaces;
using BookstoreApi.Infrastructure.Repositories;

var builder = WebApplication.CreateBuilder(args);

// Register services
builder.Services.AddScoped<IBookRepository, BookRepository>();
builder.Services.AddScoped<IBookService, BookService>();

// Register validators
builder.Services.AddValidatorsFromAssemblyContaining<CreateBookDtoValidator>();

// Entity Framework
builder.Services.AddDbContext<BookstoreDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

// AutoMapper
builder.Services.AddAutoMapper(typeof(Program));

var app = builder.Build();
```

#### Configuration Management
```csharp
// appsettings.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=BookstoreDb;Trusted_Connection=true;MultipleActiveResultSets=true"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "ApiSettings": {
    "PageSize": 10,
    "MaxPageSize": 100
  }
}
```

### Testing Standards

#### Unit Tests with xUnit
```csharp
// tests/BookstoreApi.Tests/Controllers/BooksControllerTests.cs
using Xunit;
using Microsoft.AspNetCore.Mvc;
using Moq;
using AutoMapper;
using FluentValidation;

namespace BookstoreApi.Tests.Controllers
{
    public class BooksControllerTests
    {
        private readonly Mock<IBookRepository> _mockRepository;
        private readonly Mock<IMapper> _mockMapper;
        private readonly Mock<IValidator<CreateBookDto>> _mockValidator;
        private readonly Mock<ILogger<BooksController>> _mockLogger;
        private readonly BooksController _controller;

        public BooksControllerTests()
        {
            _mockRepository = new Mock<IBookRepository>();
            _mockMapper = new Mock<IMapper>();
            _mockValidator = new Mock<IValidator<CreateBookDto>>();
            _mockLogger = new Mock<ILogger<BooksController>>();
            
            _controller = new BooksController(
                _mockRepository.Object,
                _mockMapper.Object,
                _mockValidator.Object,
                _mockLogger.Object);
        }

        [Fact]
        public async Task GetBooks_ReturnsOkResult_WithBookDtos()
        {
            // Arrange
            var books = new List<Book>
            {
                new() { Id = 1, Title = "Test Book", ISBN = "1234567890123", Price = 29.99m }
            };
            var bookDtos = new List<BookResponseDto>
            {
                new(1, "Test Book", "1234567890123", 29.99m, null, null, 
                    DateTime.Now, DateTime.Now, null)
            };

            _mockRepository.Setup(r => r.GetAllAsync(1, 10, default))
                          .ReturnsAsync(books);
            _mockMapper.Setup(m => m.Map<IEnumerable<BookResponseDto>>(books))
                      .Returns(bookDtos);

            // Act
            var result = await _controller.GetBooks();

            // Assert
            var okResult = Assert.IsType<OkObjectResult>(result.Result);
            var returnedBooks = Assert.IsAssignableFrom<IEnumerable<BookResponseDto>>(okResult.Value);
            Assert.Single(returnedBooks);
        }

        [Fact]
        public async Task GetBook_WithInvalidId_ReturnsNotFound()
        {
            // Arrange
            _mockRepository.Setup(r => r.GetByIdAsync(999, default))
                          .ReturnsAsync((Book?)null);

            // Act
            var result = await _controller.GetBook(999);

            // Assert
            Assert.IsType<NotFoundObjectResult>(result.Result);
        }
    }
}
```

#### Integration Tests
```csharp
// tests/BookstoreApi.IntegrationTests/BooksControllerIntegrationTests.cs
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using System.Net.Http.Json;

namespace BookstoreApi.IntegrationTests
{
    public class BooksControllerIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
    {
        private readonly HttpClient _client;
        private readonly WebApplicationFactory<Program> _factory;

        public BooksControllerIntegrationTests(WebApplicationFactory<Program> factory)
        {
            _factory = factory;
            _client = _factory.WithWebHostBuilder(builder =>
            {
                builder.ConfigureServices(services =>
                {
                    // Replace with in-memory database
                    services.AddDbContext<BookstoreDbContext>(options =>
                        options.UseInMemoryDatabase("TestDb"));
                });
            }).CreateClient();
        }

        [Fact]
        public async Task GET_Books_ReturnsSuccessStatusCode()
        {
            // Act
            var response = await _client.GetAsync("/api/v1/books");

            // Assert
            response.EnsureSuccessStatusCode();
            
            var books = await response.Content.ReadFromJsonAsync<IEnumerable<BookResponseDto>>();
            Assert.NotNull(books);
        }

        [Fact]
        public async Task POST_Books_CreatesNewBook()
        {
            // Arrange
            var createBookDto = new CreateBookDto(
                "Integration Test Book",
                "1234567890123",
                29.99m,
                "Test Author",
                "Fiction",
                DateTime.Now.AddYears(-1)
            );

            // Act
            var response = await _client.PostAsJsonAsync("/api/v1/books", createBookDto);

            // Assert
            response.EnsureSuccessStatusCode();
            
            var createdBook = await response.Content.ReadFromJsonAsync<BookResponseDto>();
            Assert.NotNull(createdBook);
            Assert.Equal(createBookDto.Title, createdBook.Title);
        }
    }
}
```

## Step 4: Entity Framework Migrations

### Database Context
```csharp
// src/BookstoreApi.Infrastructure/Data/BookstoreDbContext.cs
using BookstoreApi.Core.Entities;
using Microsoft.EntityFrameworkCore;

namespace BookstoreApi.Infrastructure.Data
{
    public class BookstoreDbContext : DbContext
    {
        public BookstoreDbContext(DbContextOptions<BookstoreDbContext> options)
            : base(options)
        {
        }

        public DbSet<Book> Books { get; set; } = null!;

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            modelBuilder.Entity<Book>(entity =>
            {
                entity.HasKey(e => e.Id);
                entity.Property(e => e.Title).IsRequired().HasMaxLength(200);
                entity.Property(e => e.ISBN).IsRequired().HasMaxLength(13);
                entity.Property(e => e.Price).HasColumnType("decimal(18,2)");
                entity.HasIndex(e => e.ISBN).IsUnique();
                entity.HasIndex(e => e.Title);
            });

            base.OnModelCreating(modelBuilder);
        }
    }
}
```

### Migration Commands
```bash
# Add migration
dotnet ef migrations add InitialCreate --project src/BookstoreApi.Infrastructure --startup-project src/BookstoreApi.Api

# Update database
dotnet ef database update --project src/BookstoreApi.Infrastructure --startup-project src/BookstoreApi.Api

# Generate SQL script
dotnet ef migrations script --project src/BookstoreApi.Infrastructure --startup-project src/BookstoreApi.Api
```

## Step 5: Single vs Multi-Agent Mode in .NET

### Multi-Agent Mode Features

When using Claude Code, the .NET profile coordinates:

1. **Architecture Agent**: Designs Clean Architecture structure
2. **Entity Agent**: Creates Entity Framework models and relationships
3. **API Agent**: Implements controllers with proper HTTP semantics
4. **Validation Agent**: Sets up FluentValidation rules
5. **Testing Agent**: Creates comprehensive unit and integration tests
6. **Documentation Agent**: Generates XML documentation and API specs

### Single-Agent Mode

For traditional tools, provides detailed .NET-specific guidance:

- ASP.NET Core controller patterns
- Entity Framework configuration
- Dependency injection setup
- Testing strategies with xUnit
- Deployment configuration

## Step 6: Advanced .NET Features

### CQRS with MediatR
```csharp
// Commands
public record CreateBookCommand(CreateBookDto BookDto) : IRequest<BookResponseDto>;

public class CreateBookCommandHandler : IRequestHandler<CreateBookCommand, BookResponseDto>
{
    public async Task<BookResponseDto> Handle(CreateBookCommand request, CancellationToken cancellationToken)
    {
        // Implementation
    }
}

// Queries
public record GetBookQuery(int Id) : IRequest<BookResponseDto>;

public class GetBookQueryHandler : IRequestHandler<GetBookQuery, BookResponseDto>
{
    public async Task<BookResponseDto> Handle(GetBookQuery request, CancellationToken cancellationToken)
    {
        // Implementation
    }
}
```

### JWT Authentication
```csharp
// Program.cs
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!))
        };
    });

// Controller
[Authorize]
[HttpPost]
public async Task<ActionResult<BookResponseDto>> CreateBook(CreateBookDto createBookDto)
{
    // Implementation
}
```

### Health Checks
```csharp
// Program.cs
builder.Services.AddHealthChecks()
    .AddDbContext<BookstoreDbContext>()
    .AddSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")!)
    .AddRedis(builder.Configuration.GetConnectionString("Redis")!);

// Usage
app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});
```

## Step 7: Production Deployment

### Docker Support
```dockerfile
# Dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["src/BookstoreApi.Api/BookstoreApi.Api.csproj", "src/BookstoreApi.Api/"]
RUN dotnet restore "src/BookstoreApi.Api/BookstoreApi.Api.csproj"

COPY . .
WORKDIR "/src/src/BookstoreApi.Api"
RUN dotnet build "BookstoreApi.Api.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "BookstoreApi.Api.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "BookstoreApi.Api.dll"]
```

### Azure Deployment
```yaml
# azure-pipelines.yml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'

steps:
- task: DotNetCoreCLI@2
  displayName: 'Restore packages'
  inputs:
    command: 'restore'
    projects: '**/*.csproj'

- task: DotNetCoreCLI@2
  displayName: 'Build'
  inputs:
    command: 'build'
    projects: '**/*.csproj'
    arguments: '--configuration $(buildConfiguration)'

- task: DotNetCoreCLI@2
  displayName: 'Test'
  inputs:
    command: 'test'
    projects: '**/*Tests.csproj'
    arguments: '--configuration $(buildConfiguration) --collect "Code coverage"'
```

## Advanced Tips for .NET Profile

### Performance Optimization
- Use `AsNoTracking()` for read-only queries
- Implement proper pagination
- Configure connection pooling
- Use compiled queries for frequent operations

### Security Best Practices
- Enable nullable reference types
- Use parameterized queries (Entity Framework handles this)
- Implement proper input validation
- Configure CORS appropriately
- Use HTTPS in production

### Monitoring and Logging
```csharp
// Program.cs
builder.Host.UseSerilog((context, configuration) =>
    configuration.ReadFrom.Configuration(context.Configuration));

// Application Insights
builder.Services.AddApplicationInsightsTelemetry();
```

The .NET profile provides enterprise-grade support for building scalable, maintainable APIs with ASP.NET Core, ensuring your bookstore API follows Microsoft's recommended patterns while leveraging AgentOS's powerful spec-driven development capabilities.