# Questions to Ask User

Use the AskUserQuestion tool to gather the following information:

## Question 1: Project Name

```
What is your project name?
```

This will be used:
- As the header in CLAUDE.md
- In PUNCH_LIST.md title
- In any placeholder replacements

## Question 2: Project Type

```
What type of project is this?
```

Options:
1. **React** - Frontend React application (Vite, Create React App, Next.js)
2. **Node API** - Backend Node.js API (Express, Fastify, Koa)
3. **Python** - Python application (Django, Flask, FastAPI, scripts)
4. **General** - Any other project type

Each preset provides:
- Tailored CLAUDE.md with relevant sections
- Appropriate default commands
- Tech-stack-specific guidance

## Optional Questions (If Needed)

### Package Manager (Node projects)
```
Which package manager do you use?
- npm
- yarn
- pnpm
```

### Python Environment (Python projects)
```
Which Python environment manager do you use?
- pip + venv
- poetry
- pipenv
- conda
```

Note: These optional questions can be asked if the preset needs more customization.
