# Code Style Guidelines

## General Principles

- Write readable, self-documenting code
- Prefer clarity over cleverness
- Keep functions small and focused (single responsibility)
- Use meaningful names for variables, functions, and classes

## Formatting

- Use consistent indentation (2 spaces for JS/TS, 4 spaces for Python)
- Keep lines under 100 characters when possible
- Use blank lines to separate logical sections
- Remove trailing whitespace

## Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Variables | camelCase | `userName`, `isActive` |
| Functions | camelCase | `getUserData`, `calculateTotal` |
| Classes | PascalCase | `UserService`, `DataProcessor` |
| Constants | UPPER_SNAKE | `MAX_RETRIES`, `API_URL` |
| Files | kebab-case | `user-service.js`, `data-utils.ts` |

## Comments

- Write comments for "why", not "what"
- Keep comments up-to-date with code changes
- Use JSDoc/docstrings for public APIs
- Avoid commented-out code (use version control)

## Imports

- Group imports logically (external, internal, relative)
- Sort imports alphabetically within groups
- Remove unused imports

## Error Handling

- Always handle errors explicitly
- Use try/catch for async operations
- Provide meaningful error messages
- Log errors with context
