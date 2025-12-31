# Security Guidelines

## OWASP Top 10 Awareness

Be aware of and prevent common vulnerabilities:

1. **Injection** - Validate and sanitize all input
2. **Broken Authentication** - Use secure session management
3. **Sensitive Data Exposure** - Encrypt data at rest and in transit
4. **XML External Entities** - Disable XXE processing
5. **Broken Access Control** - Verify permissions on every request
6. **Security Misconfiguration** - Use secure defaults
7. **Cross-Site Scripting (XSS)** - Escape output, use CSP
8. **Insecure Deserialization** - Validate serialized data
9. **Using Components with Known Vulnerabilities** - Keep dependencies updated
10. **Insufficient Logging** - Log security events

## Secret Management

### Do NOT:
- Commit secrets to version control
- Log sensitive data
- Include secrets in error messages
- Hardcode credentials in code

### DO:
- Use environment variables
- Use secret management services
- Rotate secrets regularly
- Audit secret access

## Input Validation

- Validate on both client and server
- Use allowlists over denylists
- Sanitize before database queries
- Limit input length

## Authentication

- Use strong password policies
- Implement account lockout
- Use secure session tokens
- Consider multi-factor authentication

## Authorization

- Check permissions on every request
- Use principle of least privilege
- Validate user can access requested resources
- Log authorization failures

## Data Protection

- Encrypt sensitive data at rest
- Use HTTPS for all connections
- Implement proper CORS policies
- Set secure cookie flags

## Dependency Security

- Regularly update dependencies
- Use `npm audit` / `pip audit`
- Review new dependencies before adding
- Remove unused dependencies
