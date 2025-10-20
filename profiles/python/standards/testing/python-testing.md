## Python testing standards (pytest-first approach)

- **Primary Framework**: Use `pytest` as the default testing framework for all Python projects
- **Installation**: Add pytest via `uv add --dev pytest pytest-cov pytest-asyncio pytest-mock`
- **Test Discovery**: Use `test_*.py` or `*_test.py` naming convention for automatic test discovery
- **Test Structure**: Organize tests in a `tests/` directory mirroring your source structure
- **Fixtures**: Use pytest fixtures for setup/teardown, prefer function scope unless broader scope needed
- **Parametrization**: Use `@pytest.mark.parametrize` to test multiple scenarios efficiently
- **Assertion Style**: Use plain `assert` statements - pytest provides detailed failure information
- **Configuration**: Configure pytest in `pyproject.toml` under `[tool.pytest.ini_options]`
- **Coverage**: Use `pytest-cov` for coverage reporting with `--cov=src --cov-report=html`
- **Async Testing**: Use `pytest-asyncio` for testing async code with `@pytest.mark.asyncio`
- **Mocking**: Use `pytest-mock` (pytest wrapper for unittest.mock) for cleaner mock syntax
- **Markers**: Use custom markers to categorize tests (`@pytest.mark.slow`, `@pytest.mark.integration`)
- **Test Data**: Use fixtures for test data, consider `pytest-factoryboy` for complex data generation
- **Parallel Execution**: Use `pytest-xdist` for running tests in parallel during CI/CD