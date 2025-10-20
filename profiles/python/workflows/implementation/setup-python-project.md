## Python project setup workflow

### 1. Initialize Project Structure
- Create main package directory with `__init__.py`
- Set up `pyproject.toml` with project metadata
- Create `src/` directory structure for source code
- Add `tests/` directory with test structure
- Create `.gitignore` for Python projects

### 2. Configure Development Environment
- Initialize project with `uv init` for proper structure
- Create virtual environment with `uv venv`
- Install development dependencies with `uv add --dev pytest black mypy ruff pre-commit`
- Configure Black formatter with 88 character line length
- Set up mypy for static type checking
- Install and configure pre-commit hooks

### 3. Setup Package Management
- Use `uv add` for runtime dependencies, `uv add --dev` for development
- Commit `uv.lock` file for reproducible builds
- Configure build system in `pyproject.toml`
- Set up entry points for CLI tools if needed
- Use `uv sync` for clean environment setup

### 4. Configure Quality Tools
- Add `.pre-commit-config.yaml` with formatting and linting hooks
- Configure pytest in `pyproject.toml` under `[tool.pytest.ini_options]`
- Set up coverage reporting with `uv add --dev pytest-cov`
- Configure mypy strict mode in `pyproject.toml`
- Use ruff for fast linting and formatting (already added)

### 5. Documentation Setup
- Create `README.md` with project description and usage
- Set up Sphinx documentation if needed
- Add docstring templates for functions and classes
- Include code examples and API documentation
- Configure automatic documentation generation

### 6. CI/CD Configuration
- Create GitHub Actions or similar CI pipeline
- Run tests on multiple Python versions
- Include linting and formatting checks
- Add coverage reporting and badge
- Configure automated dependency updates