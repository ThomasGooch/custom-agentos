## Python package management standards

- **Primary Tool**: Use `uv` as the primary package manager for fast dependency resolution and installation
- **Project Initialization**: Use `uv init` to create new projects with proper structure
- **Virtual Environments**: Use `uv venv` to create virtual environments, never install packages globally
- **Dependency Management**: Use `uv add` for adding dependencies, `uv remove` for removal
- **Lock Files**: Commit `uv.lock` files to ensure reproducible builds across environments
- **Development Dependencies**: Use `uv add --dev` for development-only dependencies (testing, linting, formatting)
- **Python Versions**: Use `uv python install` to manage multiple Python versions
- **Package Structure**: Follow standard Python package structure with `__init__.py` files
- **Setup Configuration**: Use `pyproject.toml` for modern package configuration over `setup.py`
- **Version Management**: Use semantic versioning (MAJOR.MINOR.PATCH) for package releases
- **Environment Variables**: Use `.env` files with `python-dotenv` for environment configuration
- **Entry Points**: Define console scripts in `pyproject.toml` for CLI tools
- **Security Scanning**: Use `uv audit` or tools like `bandit` to scan for known vulnerabilities
- **Performance**: Leverage uv's speed for CI/CD pipelines and development workflows