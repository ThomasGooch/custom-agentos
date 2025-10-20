## Python type hints standards

- **Function Annotations**: Add type hints to all function parameters and return types
- **Variable Annotations**: Use type hints for class attributes and complex variable assignments
- **Generic Types**: Use `List[str]`, `Dict[str, int]` from `typing` module (or built-ins for Python 3.9+)
- **Optional Types**: Use `Optional[Type]` or `Type | None` for nullable values
- **Union Types**: Use `Union[Type1, Type2]` or `Type1 | Type2` for multiple possible types
- **Protocol Classes**: Define protocols for structural subtyping instead of inheritance
- **Type Aliases**: Create type aliases for complex types to improve readability
- **Literal Types**: Use `Literal` for string/int constants that should be restricted to specific values
- **TypeVar**: Use `TypeVar` for generic functions and classes
- **Callable Types**: Specify callable types with `Callable[[param_types], return_type]`
- **Type Checking**: Use `mypy` for static type checking in CI/CD pipeline
- **Runtime Checks**: Use `typing.TYPE_CHECKING` for imports only needed during type checking