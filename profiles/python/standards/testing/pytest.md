## Advanced pytest patterns and best practices

- **Fixture Scopes**: Use appropriate fixture scopes (function, class, module, session) for optimal performance
- **Fixture Dependencies**: Chain fixtures together for complex setup scenarios
- **Conftest Files**: Use `conftest.py` for shared fixtures across multiple test modules
- **Parametrized Fixtures**: Combine `@pytest.fixture` with `@pytest.mark.parametrize` for flexible test data
- **Request Object**: Use the `request` fixture to access test metadata and configuration
- **Temporary Directories**: Use `tmp_path` and `tmp_path_factory` fixtures for file system tests
- **Monkeypatch**: Use the `monkeypatch` fixture for safe environment variable and attribute modifications
- **Custom Markers**: Define custom markers in `pyproject.toml` and use for test categorization
- **Plugin Integration**: Use pytest plugins like `pytest-django`, `pytest-flask` for framework-specific testing
- **Test Reports**: Configure custom test reports with `--html` or `--json-report` plugins
- **Debugging**: Use `pytest --pdb` for interactive debugging of failed tests
- **Benchmark Integration**: Use `pytest-benchmark` for performance regression testing