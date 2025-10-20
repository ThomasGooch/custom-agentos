# Default Profile Tutorial: Building a Bookstore API with AgentOS

This tutorial will guide you through using AgentOS with the **default profile** to build a simple bookstore API from start to finish. You'll learn the core AgentOS workflow and understand how to leverage AI agents for spec-driven development.

## Prerequisites

- AgentOS installed and configured
- Basic understanding of API development concepts
- A code editor and terminal access

## What is the Default Profile?

The default profile provides the foundational AgentOS experience with:
- Language-agnostic development standards
- Core workflow commands (`/new-spec`, `/create-spec`, `/implement-spec`)
- Basic role definitions (implementers and verifiers)
- Universal coding practices and quality standards

## Step 1: Project Setup

### Install AgentOS in Your Project

```bash
# Navigate to your project directory
cd my-bookstore-api

# Install AgentOS with default profile
~/agent-os/scripts/project-install.sh

# Verify installation
ls -la  # Should see .agent-os/ directory
```

### Initial Product Planning

Start by defining your product vision:

```bash
/plan-product
```

When prompted, provide details like:
- **Product Mission**: "A simple RESTful API for managing a bookstore inventory with CRUD operations for books, authors, and categories"
- **Core Features**: Book management, author profiles, category organization, search functionality
- **Technology Stack**: Your preferred backend technology (Node.js, Python, Java, etc.)

## Step 2: Feature Development Workflow

### Create Your First Feature Specification

Initialize a new feature specification:

```bash
/new-spec
```

Example interaction:
- **Feature Name**: "Book Management API"
- **Description**: "CRUD operations for books with title, author, ISBN, price, and category"
- **Requirements**: RESTful endpoints, data validation, error handling

The system will create a dated folder in `.agent-os/specs/` and guide you through requirements gathering.

### Generate Detailed Specification

Transform your requirements into actionable specifications:

```bash
/create-spec
```

This command will:
- Analyze your requirements
- Create detailed technical specifications
- Break down tasks for implementation
- Generate API endpoint definitions
- Define data models and validation rules

### Implement the Feature

Execute the implementation based on your specification:

```bash
/implement-spec
```

The system will:
- Assign specialized agents to implementation tasks
- Apply coding standards and best practices
- Create API endpoints, models, and tests
- Verify implementation against specifications

## Step 3: Understanding Single vs Multi-Agent Mode

### Multi-Agent Mode (Recommended for Claude Code)
When using tools that support sub-agents (like Claude Code), AgentOS orchestrates multiple specialized agents:

- **Implementation Agents**: Write code following specifications
- **Verification Agents**: Review and test implementations
- **Standards Agents**: Enforce coding practices

### Single-Agent Mode (Traditional AI Tools)
For traditional AI coding assistants, AgentOS provides step-by-step prompts:

- Detailed implementation instructions
- Code templates and examples
- Testing and verification checklists

## Step 4: Building Your Bookstore API

Let's walk through implementing core bookstore features:

### Feature 1: Book Entity Management

```bash
/new-spec
```

Specify:
- **Feature**: "Book CRUD Operations"
- **Endpoints**: GET, POST, PUT, DELETE /api/books
- **Data Model**: id, title, author, isbn, price, category, publishedDate
- **Validation**: Required fields, ISBN format, positive pricing

### Feature 2: Author Management

```bash
/new-spec
```

Specify:
- **Feature**: "Author Management"
- **Endpoints**: CRUD operations for authors
- **Relationship**: Link authors to books
- **Data Model**: id, name, bio, birthDate

### Feature 3: Search and Filtering

```bash
/new-spec
```

Specify:
- **Feature**: "Book Search API"
- **Functionality**: Search by title, author, category
- **Parameters**: Query strings, pagination
- **Performance**: Efficient database queries

## Step 5: Quality Standards and Verification

The default profile includes standards for:

### Global Standards
- Code formatting and style consistency
- Error handling patterns
- Documentation requirements
- Security best practices

### API Standards
- RESTful design principles
- HTTP status code usage
- Request/response formats
- Authentication patterns

### Testing Standards
- Unit test coverage requirements
- Integration test patterns
- API endpoint testing
- Error case validation

## Step 6: Iterative Development

Continue the cycle for additional features:

1. **Plan**: Use `/new-spec` for new features
2. **Specify**: Use `/create-spec` to detail requirements
3. **Implement**: Use `/implement-spec` to build features
4. **Verify**: Automated verification ensures quality

## Common Commands Reference

| Command | Purpose | When to Use |
|---------|---------|-------------|
| `/plan-product` | Initial product planning | Once per project |
| `/new-spec` | Start feature specification | Each new feature |
| `/create-spec` | Generate detailed spec | After requirements gathering |
| `/implement-spec` | Execute implementation | When spec is complete |

## Advanced Tips

### Custom Roles
Create specialized roles for your project needs:

```bash
~/agent-os/scripts/create-role.sh
```

### Profile Customization
Extend the default profile with project-specific standards:

```yaml
# .agent-os/profiles/default/profile-config.yml
inherits_from: default
exclusions: []
custom_standards:
  - bookstore-specific-patterns
```

### Workflow Templates
Create reusable workflow templates for common patterns:

```bash
# .agent-os/workflows/api-endpoint.yml
# Template for creating new API endpoints
```

## Troubleshooting

### Common Issues
- **Spec folder not created**: Ensure you're in the project root directory
- **Implementation fails**: Check that your specification is detailed enough
- **Standards not applied**: Verify profile installation and inheritance

### Getting Help
- Check `.agent-os/logs/` for detailed execution logs
- Review generated specifications in `.agent-os/specs/`
- Examine role assignments in implementation outputs

## Next Steps

Once you've mastered the default profile workflow:

1. **Explore specialized profiles** (Python, .NET) for language-specific optimizations
2. **Create custom profiles** for your organization's standards
3. **Build workflow templates** for repeated patterns
4. **Integrate with CI/CD** for automated spec-driven development

The default profile provides a solid foundation for understanding AgentOS's spec-driven development approach. As you become comfortable with these workflows, you can leverage more specialized profiles and advanced features.