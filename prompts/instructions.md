# Project Scaffold Instructions

When the user invokes `/project-scaffold`, follow these steps:

## Step 1: Gather Information

Ask the user for:
1. **Project name** - The name of the project (will be used in CLAUDE.md header)
2. **Project type** - One of: React, Node API, Python, or General

Use the AskUserQuestion tool to gather this information.

## Step 2: Create Directory Structure

Create the following directories in the current working directory:

```
.claude/
.claude/rules/
.claude/skills/
.claude/agents/
.claude/hooks/
```

## Step 3: Create Files

Based on the project type, create the appropriate files:

### Core Files (All Projects)
1. Read the template from `@templates/core/CLAUDE.md.template` (or use preset-specific version)
2. Replace `{{PROJECT_NAME}}` with the user's project name
3. Write to `./CLAUDE.md`

4. Read `@templates/core/PUNCH_LIST.md.template`
5. Replace `{{PROJECT_NAME}}` with the user's project name
6. Write to `./PUNCH_LIST.md`

7. Read `@templates/core/settings.json.template`
8. Write to `./.claude/settings.json`

9. Read `@templates/core/mcp.json.template`
10. Write to `./.mcp.json`

### Rule Files (All Projects)
Copy these files to `.claude/rules/`:
- `@templates/rules/code-style.md` → `.claude/rules/code-style.md`
- `@templates/rules/testing.md` → `.claude/rules/testing.md`
- `@templates/rules/security.md` → `.claude/rules/security.md`
- `@templates/rules/commits.md` → `.claude/rules/commits.md`

### Update .gitignore
Append the contents of `@templates/core/gitignore.template` to `.gitignore` (create if doesn't exist)

## Step 4: Preset-Specific Customization

If the user chose a specific preset, use the preset-specific CLAUDE.md template:

- **React**: Use `@templates/presets/react/CLAUDE.md.template`
- **Node API**: Use `@templates/presets/node-api/CLAUDE.md.template`
- **Python**: Use `@templates/presets/python/CLAUDE.md.template`
- **General**: Use the base `@templates/core/CLAUDE.md.template`

## Step 5: Confirm Completion

After creating all files, summarize what was created:

```
Project scaffolded successfully!

Created:
- CLAUDE.md (project context)
- PUNCH_LIST.md (task tracking)
- .claude/settings.json (permissions)
- .claude/rules/ (4 rule files)
- .mcp.json (MCP server config)
- Updated .gitignore

Next steps:
1. Review CLAUDE.md and add your project-specific details
2. Update PUNCH_LIST.md with your initial tasks
3. Customize .claude/settings.json permissions as needed
```

## Important Notes

- Always check if files already exist before overwriting
- If CLAUDE.md exists, ask user if they want to overwrite
- Preserve any existing .gitignore content when appending
