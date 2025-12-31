# Node API Project Guidelines

When scaffolding a Node API project, apply these additional considerations:

## Tech Stack Assumptions
- Runtime: Node.js (v18+)
- Framework: Express, Fastify, Koa, or Hono
- Database: PostgreSQL, MongoDB, MySQL, or SQLite
- ORM: Prisma, Drizzle, Sequelize, or Mongoose

## Key Directories
```
src/
├── routes/         # API route definitions
├── controllers/    # Request handlers
├── services/       # Business logic
├── models/         # Database models/schemas
├── middleware/     # Express/Fastify middleware
├── utils/          # Utility functions
├── config/         # Configuration files
└── types/          # TypeScript types (if using TS)
```

## Common Commands
```bash
npm run dev         # Start with hot reload (nodemon)
npm run start       # Production start
npm run test        # Run tests
npm run migrate     # Run database migrations
```

## Development Rules
- Separate route handlers from business logic
- Use middleware for cross-cutting concerns
- Validate all input (Zod, Joi, or class-validator)
- Handle errors consistently
- Never expose internal errors to clients

## Security Considerations
- Validate and sanitize all user input
- Use parameterized queries (prevent SQL injection)
- Implement rate limiting
- Use helmet for security headers
- Keep secrets in environment variables

## Testing Approach
- Unit tests for services and utilities
- Integration tests for API endpoints
- Use test database for isolation
