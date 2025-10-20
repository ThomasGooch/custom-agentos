## Django development standards

- **Class-Based Views**: Prefer class-based views over function-based views for better code organization and reusability
- **Model Best Practices**: Use `__str__` methods, Meta classes for ordering, and proper field choices
- **Form Validation**: Implement custom validation in Form classes rather than views
- **URL Patterns**: Use named URL patterns with `reverse()` instead of hardcoded URLs
- **Template Organization**: Organize templates in app-specific directories with consistent naming
- **Static Files**: Use `{% load static %}` and proper static file organization
- **Database Queries**: Use `select_related()` and `prefetch_related()` to avoid N+1 queries
- **Model Managers**: Create custom managers for common query patterns
- **Signals**: Use Django signals sparingly and only for cross-cutting concerns
- **Serializers**: Use Django REST Framework serializers for API responses
- **Permissions**: Implement proper permission classes for API endpoints
- **Pagination**: Use DRF's pagination for list endpoints