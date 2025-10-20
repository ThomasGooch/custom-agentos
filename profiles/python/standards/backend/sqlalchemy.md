## SQLAlchemy development standards

- **Declarative Models**: Use declarative base classes for ORM models with proper table naming
- **Relationship Loading**: Use `lazy='select'` for most relationships, `lazy='joined'` for frequently accessed data
- **Query Optimization**: Use `joinedload()`, `selectinload()`, or `subqueryload()` to prevent N+1 queries
- **Session Management**: Use context managers or dependency injection for session lifecycle management
- **Connection Pooling**: Configure appropriate pool size and overflow settings for production
- **Migration Scripts**: Use Alembic for database migrations with descriptive migration messages
- **Raw SQL**: Use `text()` for raw SQL queries and bind parameters for safety
- **Index Strategy**: Add database indexes for frequently queried columns and foreign keys
- **Bulk Operations**: Use `bulk_insert_mappings()` and `bulk_update_mappings()` for large datasets
- **Event Listeners**: Use SQLAlchemy events for audit trails and automatic field updates
- **Type Hints**: Use SQLAlchemy 2.0 style with proper type annotations
- **Async Support**: Use async SQLAlchemy for high-concurrency applications