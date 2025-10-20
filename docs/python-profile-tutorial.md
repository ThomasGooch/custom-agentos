# Python Profile Tutorial: Building a Bookstore API with FastAPI

This tutorial demonstrates how to use AgentOS with the **Python profile** to build a sophisticated bookstore API using FastAPI, SQLAlchemy, and modern Python development practices.

## Prerequisites

- Python 3.8+ installed
- Basic knowledge of Python and web APIs
- AgentOS installed and configured
- Familiarity with virtual environments

## What is the Python Profile?

The Python profile extends the default profile with:
- **Python-specific standards**: PEP 8, type hints, docstrings
- **Framework expertise**: FastAPI, Django, Flask patterns
- **Database integration**: SQLAlchemy, Alembic migrations
- **Testing frameworks**: pytest, unittest patterns
- **Package management**: Poetry, pip, virtual environments
- **Code quality tools**: Black, flake8, mypy integration

## Step 1: Project Setup with Python Profile

### Install AgentOS with Python Profile

```bash
# Navigate to your bookstore project
cd bookstore-api

# Install AgentOS with Python profile
~/agent-os/scripts/project-install.sh --profile python

# Verify Python-specific configurations
ls -la .agent-os/profiles/python/
```

### Initialize Python Environment

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # or `venv\Scripts\activate` on Windows

# Initialize project structure
mkdir -p {app,tests,migrations,docs}
touch requirements.txt pyproject.toml
```

### Product Planning for Python API

```bash
/plan-product
```

Example responses optimized for Python:
- **Product Mission**: "A high-performance bookstore API using FastAPI with async support and PostgreSQL"
- **Technology Stack**: FastAPI, SQLAlchemy 2.0, PostgreSQL, Redis, pytest
- **Architecture**: Hexagonal architecture with dependency injection
- **Performance**: Async/await patterns, connection pooling, caching

## Step 2: Python-Specific Development Workflow

### Feature 1: Project Foundation and Dependencies

```bash
/new-spec
```

Specify:
- **Feature**: "Python Project Foundation"
- **Requirements**: 
  - FastAPI application setup
  - SQLAlchemy models with async support
  - Database connection management
  - Environment configuration
  - Logging setup
  - Project structure following Python best practices

```bash
/create-spec
```

The Python profile will generate specifications including:
- `pyproject.toml` with proper dependencies
- Async FastAPI application structure
- SQLAlchemy models with proper typing
- Alembic migration setup
- Environment variable management
- Logging configuration

```bash
/implement-spec
```

This creates a professional Python project structure:

```
bookstore-api/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI application
│   ├── config.py            # Configuration management
│   ├── database.py          # Database connection
│   ├── models/              # SQLAlchemy models
│   ├── schemas/             # Pydantic models
│   ├── routers/             # API route handlers
│   ├── services/            # Business logic
│   └── utils/               # Utility functions
├── tests/                   # Test suite
├── migrations/              # Alembic migrations
├── requirements.txt
├── pyproject.toml
└── .env.example
```

### Feature 2: Book Management with Python Best Practices

```bash
/new-spec
```

Specify:
- **Feature**: "Book CRUD with SQLAlchemy"
- **Requirements**:
  - Async SQLAlchemy models
  - Pydantic schemas for validation
  - Type hints throughout
  - Proper error handling
  - Database transactions
  - Input validation and sanitization

The Python profile ensures:

#### Models (`app/models/book.py`)
```python
from sqlalchemy import Column, Integer, String, Decimal, DateTime
from sqlalchemy.ext.declarative import declarative_base
from typing import Optional
import datetime

class Book(Base):
    """Book model with proper typing and validation."""
    __tablename__ = "books"
    
    id: int = Column(Integer, primary_key=True, index=True)
    title: str = Column(String, nullable=False, index=True)
    isbn: str = Column(String, unique=True, index=True, nullable=False)
    price: Decimal = Column(Decimal(10, 2), nullable=False)
    created_at: datetime.datetime = Column(DateTime, default=datetime.datetime.utcnow)
```

#### Schemas (`app/schemas/book.py`)
```python
from pydantic import BaseModel, Field, validator
from decimal import Decimal
from typing import Optional
import datetime

class BookBase(BaseModel):
    """Base book schema with validation."""
    title: str = Field(..., min_length=1, max_length=200)
    isbn: str = Field(..., regex=r'^\d{13}$')
    price: Decimal = Field(..., gt=0, decimal_places=2)
    
    @validator('isbn')
    def validate_isbn(cls, v):
        # ISBN-13 validation logic
        return v
```

#### Routes (`app/routers/books.py`)
```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.ext.asyncio import AsyncSession
from typing import List

router = APIRouter(prefix="/api/books", tags=["books"])

@router.get("/", response_model=List[BookResponse])
async def get_books(
    skip: int = 0,
    limit: int = 100,
    db: AsyncSession = Depends(get_db)
) -> List[BookResponse]:
    """Retrieve books with pagination."""
    # Implementation with proper async patterns
```

### Feature 3: Advanced Python Patterns

```bash
/new-spec
```

Specify:
- **Feature**: "Advanced Search with Async Patterns"
- **Requirements**:
  - Full-text search with PostgreSQL
  - Async database operations
  - Connection pooling
  - Redis caching
  - Background tasks
  - Comprehensive error handling

## Step 3: Python Profile Standards

### Code Quality Standards

The Python profile enforces:

#### Type Safety
```python
from typing import List, Optional, Dict, Any
from pydantic import BaseModel

def search_books(
    query: str,
    filters: Optional[Dict[str, Any]] = None
) -> List[BookResponse]:
    """Type-annotated function with proper documentation."""
    pass
```

#### Async/Await Patterns
```python
async def create_book(
    book_data: BookCreate,
    db: AsyncSession
) -> BookResponse:
    """Async function following Python async best practices."""
    async with db.begin():
        # Proper transaction handling
        pass
```

#### Error Handling
```python
from fastapi import HTTPException, status

class BookNotFoundError(Exception):
    """Custom exception for book operations."""
    pass

@router.get("/{book_id}")
async def get_book(book_id: int, db: AsyncSession = Depends(get_db)):
    try:
        book = await book_service.get_by_id(book_id, db)
        return book
    except BookNotFoundError:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Book not found"
        )
```

### Testing Standards

#### Pytest Configuration
```python
# tests/conftest.py
import pytest
from httpx import AsyncClient
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession

@pytest.fixture
async def client():
    """Test client fixture."""
    async with AsyncClient(app=app, base_url="http://test") as ac:
        yield ac

@pytest.fixture
async def db_session():
    """Database session fixture for testing."""
    # Test database setup
```

#### Test Structure
```python
# tests/test_books.py
import pytest
from httpx import AsyncClient

class TestBookAPI:
    """Test class following Python testing standards."""
    
    @pytest.mark.asyncio
    async def test_create_book(self, client: AsyncClient):
        """Test book creation with proper async testing."""
        response = await client.post("/api/books/", json={
            "title": "Test Book",
            "isbn": "1234567890123",
            "price": 29.99
        })
        assert response.status_code == 201
```

## Step 4: Database Migrations with Alembic

The Python profile includes Alembic migration management:

### Initialize Migrations
```bash
# Generated automatically in /implement-spec
alembic init migrations
```

### Create Migrations
```bash
# Add new migration
alembic revision --autogenerate -m "Add books table"
```

### Migration Files
```python
# migrations/versions/001_add_books_table.py
def upgrade():
    """Create books table with proper constraints."""
    op.create_table(
        'books',
        sa.Column('id', sa.Integer(), primary_key=True),
        sa.Column('title', sa.String(200), nullable=False),
        sa.Column('isbn', sa.String(13), unique=True, nullable=False),
        # ... other columns
    )
```

## Step 5: Single vs Multi-Agent Mode in Python

### Multi-Agent Mode Features

When using Claude Code or similar tools, the Python profile coordinates:

1. **Architecture Agent**: Designs proper Python project structure
2. **Implementation Agent**: Writes FastAPI routes and SQLAlchemy models
3. **Database Agent**: Creates migrations and database schemas
4. **Testing Agent**: Generates comprehensive pytest suites
5. **Documentation Agent**: Creates API documentation and docstrings

### Single-Agent Mode

For traditional tools, provides detailed Python-specific instructions:

- FastAPI application patterns
- SQLAlchemy relationship definitions
- Pydantic schema best practices
- Async/await implementation guidelines
- Testing strategies with pytest

## Step 6: Advanced Python Features

### Dependency Injection
```python
# app/dependencies.py
from functools import lru_cache
from app.config import Settings

@lru_cache()
def get_settings() -> Settings:
    """Cached settings dependency."""
    return Settings()

def get_db() -> AsyncSession:
    """Database session dependency."""
    # Implementation
```

### Background Tasks
```python
from fastapi import BackgroundTasks

@router.post("/books/", response_model=BookResponse)
async def create_book(
    book: BookCreate,
    background_tasks: BackgroundTasks,
    db: AsyncSession = Depends(get_db)
):
    """Create book with background processing."""
    new_book = await book_service.create(book, db)
    background_tasks.add_task(send_notification, new_book.id)
    return new_book
```

### Caching Integration
```python
import redis.asyncio as redis
from functools import wraps

async def cached_books_search(query: str) -> List[BookResponse]:
    """Cached search with Redis."""
    cache_key = f"search:{query}"
    # Redis caching implementation
```

## Step 7: Python Profile Commands

### Package Management
```bash
# Install dependencies
pip install -r requirements.txt

# Or with Poetry (if configured)
poetry install
```

### Code Quality
```bash
# Format code
black app/ tests/

# Type checking
mypy app/

# Linting
flake8 app/ tests/
```

### Testing
```bash
# Run tests
pytest tests/ -v

# With coverage
pytest tests/ --cov=app --cov-report=html
```

### Database Operations
```bash
# Run migrations
alembic upgrade head

# Create new migration
alembic revision --autogenerate -m "Description"
```

## Step 8: Production Considerations

The Python profile includes production-ready patterns:

### Configuration Management
```python
# app/config.py
from pydantic import BaseSettings

class Settings(BaseSettings):
    """Environment-based configuration."""
    database_url: str
    redis_url: str
    secret_key: str
    debug: bool = False
    
    class Config:
        env_file = ".env"
```

### Logging
```python
import logging
from app.config import get_settings

logging.basicConfig(
    level=logging.INFO if not get_settings().debug else logging.DEBUG,
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s"
)
```

### Health Checks
```python
@router.get("/health")
async def health_check(db: AsyncSession = Depends(get_db)):
    """Application health check."""
    try:
        await db.execute("SELECT 1")
        return {"status": "healthy"}
    except Exception:
        raise HTTPException(status_code=503, detail="Database unavailable")
```

## Advanced Tips for Python Profile

### Custom Python Standards
```yaml
# .agent-os/profiles/python/standards/custom-python.yml
standards:
  - Use dataclasses for simple data structures
  - Prefer async/await over sync code
  - Use type hints consistently
  - Document all public functions
  - Follow PEP 8 naming conventions
```

### Virtual Environment Management
```bash
# Automatically detected by Python profile
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Integration with IDEs
- VS Code Python extension compatibility
- PyCharm project configuration
- Type checking integration
- Test discovery setup

The Python profile provides comprehensive support for modern Python development, ensuring your bookstore API follows industry best practices while leveraging the full power of AgentOS's spec-driven development approach.