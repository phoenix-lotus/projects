# CLAUDE.md

This file provides guidance for AI assistants (including Claude) working in this repository.

## Repository Overview

- **Repository**: `phoenix-lotus/projects`
- **Status**: Newly initialized repository

## Project Structure

```
/
├── CLAUDE.md          # AI assistant guidance (this file)
└── (additional project files to be added)
```

> **Note**: This repository is in its initial state. Update this section as the project structure evolves.

## Development Workflow

### Getting Started

1. Clone the repository
2. Check out or create your feature branch
3. Install dependencies (once a package manager is configured)
4. Make changes, test, and commit

### Branch Naming

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- Claude-assisted branches: `claude/<description>-<session-id>`

### Commit Messages

- Use clear, descriptive commit messages
- Start with a verb in imperative mood (e.g., "Add", "Fix", "Update", "Remove")
- Keep the subject line under 72 characters
- Add a body for non-trivial changes explaining the "why"

### Pull Requests

- Keep PRs focused on a single change
- Include a summary of what changed and why
- Reference related issues where applicable

## Conventions

### Code Style

- Follow the language-specific style guide once established
- Prefer readability over cleverness
- Keep functions and methods focused on a single responsibility

### File Organization

- Group related files together in directories
- Use clear, descriptive file and directory names
- Keep configuration files at the project root

### Documentation

- Update this CLAUDE.md as the project evolves
- Document public APIs and non-obvious behavior
- Keep README.md up to date with setup instructions

## AI Assistant Guidelines

When working in this repository, AI assistants should:

1. **Read before writing** - Always read existing files before proposing changes
2. **Minimize changes** - Make only the changes necessary to accomplish the task
3. **Respect existing patterns** - Follow conventions already established in the codebase
4. **Test changes** - Run available tests and linters before committing
5. **Update documentation** - Keep CLAUDE.md and other docs current when making structural changes
6. **Avoid over-engineering** - Prefer simple, direct solutions
7. **No unnecessary files** - Do not create files unless they are required for the task
8. **Security first** - Never commit secrets, credentials, or sensitive data
