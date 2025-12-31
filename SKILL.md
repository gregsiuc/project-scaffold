---
name: project-scaffold
description: Initialize a new project with Claude Code best practices. Creates CLAUDE.md, PUNCH_LIST.md, .claude/ directory with settings, rules, and proper .gitignore entries. Supports React, Node API, Python, and General presets.
---

# Project Scaffold Skill

Use this skill to scaffold a new project with Claude Code best practices.

## How to Use

Run `/project-scaffold` in any directory to create a standardized project structure.

## What Gets Created

- **CLAUDE.md** - Project context for Claude
- **PUNCH_LIST.md** - Task tracking template
- **.claude/** directory with:
  - `settings.json` - Permissions config
  - `rules/` - Code style, testing, security, commit guidelines
- **.mcp.json** - MCP server config (empty)
- **.gitignore** additions for Claude-specific files

## Instructions

@prompts/instructions.md

## Questions to Ask User

@prompts/questions.md
