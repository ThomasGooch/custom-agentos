## unittest testing standards

- **Test Classes**: Inherit from `unittest.TestCase` and use descriptive class names
- **Setup/Teardown**: Use `setUp()` and `tearDown()` methods for test preparation and cleanup
- **Assertion Methods**: Use specific assertion methods (`assertEqual`, `assertIsNone`, `assertRaises`) over generic `assert`
- **Test Organization**: Group related tests in the same test class
- **Mock Integration**: Use `unittest.mock` for mocking dependencies and external services
- **Subtest Support**: Use `self.subTest()` for testing multiple related scenarios
- **Test Discovery**: Use `unittest.discover()` or `python -m unittest` for running tests
- **Skip Decorators**: Use `@unittest.skip`, `@unittest.skipIf`, `@unittest.skipUnless` with clear reasons
- **Context Managers**: Use `self.assertRaises()` as context manager for exception testing
- **Test Data**: Keep test data close to tests, use class attributes or external files for large datasets
- **Docstrings**: Include docstrings for complex test methods explaining what is being tested
- **Isolation**: Ensure tests are independent and can run in any order