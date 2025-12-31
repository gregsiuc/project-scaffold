# Claude Project Scaffold Skill

A Claude Code skill that scaffolds new projects with best practices.

## Installation

This skill is installed at `~/.claude/skills/project-scaffold/` and is automatically available in Claude Code.

## Usage

In any directory, run:

```
/project-scaffold
```

Claude will:
1. Ask for your project name
2. Ask for your project type (React, Node API, Python, or General)
3. Create the project structure with all necessary files

## What Gets Created

```
your-project/
├── CLAUDE.md                # Project context for Claude
├── PUNCH_LIST.md            # Task tracking template
├── .claude/
│   ├── settings.json        # Permissions config
│   └── rules/
│       ├── code-style.md    # Code style guidelines
│       ├── testing.md       # Testing guidelines
│       ├── security.md      # Security guidelines
│       └── commits.md       # Git commit guidelines
├── .mcp.json                # MCP server config
└── .gitignore               # Updated with Claude entries
```

## Project Presets

| Preset | Description |
|--------|-------------|
| **React** | Frontend React app with Vite, Tailwind, component structure |
| **Node API** | Backend REST API with Express/Fastify, Prisma, controller pattern |
| **Python** | Python app with FastAPI/Django, SQLAlchemy, pytest |
| **General** | Generic project structure |

## Customization

### Adding New Presets

1. Create a new folder in `templates/presets/`
2. Add a `CLAUDE.md.template` file
3. Add a prompt guide in `prompts/presets/`

### Modifying Templates

Edit files in `templates/` to change what gets generated.

### Updating Rules

Edit files in `templates/rules/` to change the default rules.

## Directory Structure

```
project-scaffold/
├── SKILL.md                 # Skill entry point
├── prompts/                 # AI context (instructions)
│   ├── instructions.md
│   ├── questions.md
│   └── presets/
├── templates/               # File templates
│   ├── core/
│   ├── rules/
│   └── presets/
└── scripts/                 # Helper scripts (optional)
```

## License

MIT
