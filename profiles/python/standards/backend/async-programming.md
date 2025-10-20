## Python async programming standards

- **Event Loop Management**: Use `asyncio.run()` for top-level entry points, avoid creating multiple event loops
- **Async Context Managers**: Use `async with` for resources that need async cleanup (database connections, HTTP sessions)
- **Concurrency Patterns**: Use `asyncio.gather()` for parallel execution, `asyncio.as_completed()` for processing results as they arrive
- **Error Handling**: Wrap async operations in try/except blocks and handle `asyncio.CancelledError` appropriately
- **Blocking I/O**: Use `asyncio.to_thread()` or `loop.run_in_executor()` for CPU-bound or blocking operations
- **Async Generators**: Use `async def` with `yield` for streaming data processing
- **Timeouts**: Apply timeouts using `asyncio.wait_for()` or `asyncio.timeout()` context managers
- **Task Management**: Create tasks with `asyncio.create_task()` and properly cancel them when needed
- **Queue Processing**: Use `asyncio.Queue` for producer-consumer patterns
- **Rate Limiting**: Implement semaphores (`asyncio.Semaphore`) to limit concurrent operations
- **Testing**: Use `pytest-asyncio` for testing async code with proper event loop isolation