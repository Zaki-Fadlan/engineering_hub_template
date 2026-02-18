# Coding Conventions

Standard rules for writing clean, maintainable code.

## General
- **Language**: English for code (variables, functions), Bahasa Indonesia/English for comments.
- **Formatting**: Use Prettier (JS/TS) or Black (Python).

## Naming
- **Variables**: `camelCase` (JS), `snake_case` (Python).
- **Classes**: `PascalCase`.
- **Constants**: `UPPER_SNAKE_CASE`.

## Logging
- Use standard logging libraries (e.g., Winston, Python logging), NOT `console.log` or `print` in production.
- Include context: Timestamp, Service Name, Error Level, Message.
- **Level Guide**:
  - `ERROR`: System failure, requires immediate attention.
  - `WARN`: Unexpected behavior, handled gracefully.
  - `INFO`: key lifecycle events (startup, job completion).
  - `DEBUG`: Detailed info for troubleshooting (disabled in prod).
