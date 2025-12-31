# React Project Guidelines

When scaffolding a React project, apply these additional considerations:

## Tech Stack Assumptions
- Framework: React (possibly with Next.js, Vite, or Create React App)
- Styling: CSS, Tailwind, CSS-in-JS, or CSS Modules
- State: React hooks, Context API, Redux, or Zustand
- Build: Vite, webpack, or Next.js

## Key Directories
```
src/
├── components/     # Reusable UI components
├── pages/          # Page-level components
├── hooks/          # Custom React hooks
├── contexts/       # React Context providers
├── utils/          # Utility functions
├── styles/         # Global styles
└── assets/         # Static assets
```

## Common Commands
```bash
npm run dev         # Start development server
npm run build       # Production build
npm run test        # Run tests
npm run lint        # Lint code
```

## Development Rules
- Use functional components with hooks
- Keep components small and focused
- Extract reusable logic into custom hooks
- Use proper prop typing (PropTypes or TypeScript)
- Always use `/frontend-design` skill for UI work

## Testing Approach
- Unit tests with Jest + React Testing Library
- Component tests for critical UI flows
- E2E tests for user journeys (Playwright/Cypress)
