# Git Commit Guidelines

## Commit Message Format

Use conventional commits format:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

## Types

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting, no code change |
| `refactor` | Code change that neither fixes nor adds |
| `perf` | Performance improvement |
| `test` | Adding or updating tests |
| `chore` | Maintenance tasks |
| `ci` | CI/CD changes |

## Examples

```
feat(auth): add Google OAuth login

fix(api): handle null response from external service

docs(readme): update installation instructions

refactor(utils): extract date formatting logic

test(user): add unit tests for registration flow
```

## Best Practices

- Keep subject line under 50 characters
- Use imperative mood ("add" not "added")
- Don't end subject with a period
- Separate subject from body with blank line
- Explain "what" and "why" in body, not "how"

## Commit Frequency

- Commit logical units of work
- Don't commit broken code
- Commit often, push regularly
- Squash WIP commits before merging

## Branch Naming

```
feature/description
fix/description
refactor/description
docs/description
```

Examples:
- `feature/user-authentication`
- `fix/login-validation`
- `refactor/api-client`

## Pull Request Guidelines

- Keep PRs focused and small
- Include summary of changes
- Reference related issues
- Request reviews from appropriate team members
