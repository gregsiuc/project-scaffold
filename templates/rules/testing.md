# Testing Guidelines

## Testing Philosophy

- Write tests for critical paths first
- Tests should be reliable and deterministic
- Test behavior, not implementation details
- Keep tests fast and independent

## Test Types

### Unit Tests
- Test individual functions/components in isolation
- Mock external dependencies
- Should run in milliseconds

### Integration Tests
- Test interactions between components
- Use real dependencies when possible
- May use test database/services

### End-to-End Tests
- Test complete user flows
- Run against a real or staging environment
- Focus on critical paths only

## Test Structure

Follow the Arrange-Act-Assert pattern:

```javascript
test('should calculate total with tax', () => {
  // Arrange
  const items = [{ price: 10 }, { price: 20 }];
  const taxRate = 0.1;

  // Act
  const total = calculateTotal(items, taxRate);

  // Assert
  expect(total).toBe(33);
});
```

## Naming Conventions

- Describe the expected behavior: `should return user when valid ID provided`
- Group related tests with `describe` blocks
- Use consistent naming: `test_functionName_scenario_expectedResult`

## Coverage Goals

| Type | Target |
|------|--------|
| Unit tests | 80%+ for business logic |
| Integration | Critical paths covered |
| E2E | Happy paths and key error cases |

## Best Practices

- Don't test external libraries
- Avoid testing private implementation
- Clean up test data after each test
- Use factories for test data
- Keep tests DRY but readable
