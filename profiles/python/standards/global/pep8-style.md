## Python PEP 8 style standards

- **Line Length**: Limit lines to 88 characters (Black formatter default) or 79 characters (PEP 8)
- **Indentation**: Use 4 spaces per indentation level, never mix tabs and spaces
- **Import Organization**: Group imports in order: standard library, third-party, local application
- **Import Style**: Use absolute imports, avoid wildcard imports (`from module import *`)
- **Naming Conventions**: 
  - Variables/functions: `snake_case`
  - Classes: `PascalCase`
  - Constants: `UPPER_SNAKE_CASE`
  - Private attributes: `_single_leading_underscore`
- **Blank Lines**: Two blank lines between top-level functions/classes, one blank line between methods
- **String Quotes**: Use double quotes for strings, single quotes for string literals in code
- **Whitespace**: No trailing whitespace, space around operators, no space inside brackets
- **Comments**: Use inline comments sparingly, prefer descriptive variable/function names
- **Docstrings**: Use triple double quotes, follow Google or NumPy docstring conventions
- **Code Formatting**: Use Black formatter for automatic PEP 8 compliance