# CLAUDE.md - AI Assistant Guide

> **Purpose**: This file provides AI assistants with essential context about the codebase structure, development workflows, and conventions to follow when working on this project.

**Last Updated**: 2025-12-10
**Repository**: cotasson/hello_world
**Current Status**: New/Empty Repository

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Testing Guidelines](#testing-guidelines)
6. [Git Workflow](#git-workflow)
7. [Common Tasks](#common-tasks)
8. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Project Overview

### Current State
This is a newly initialized repository. The project structure and purpose are yet to be defined.

### Technology Stack
*To be documented as the project evolves*

### Project Goals
*To be documented*

---

## Codebase Structure

```
hello_world/
├── .git/              # Git repository metadata
└── CLAUDE.md          # This file
```

### Directory Purposes
*To be documented as directories are created*

### Key Files
- **CLAUDE.md**: AI assistant guidance document (this file)

---

## Development Workflows

### Setting Up the Development Environment

```bash
# Clone the repository
git clone <repository-url>
cd hello_world

# Install dependencies (when applicable)
# TBD based on project type
```

### Build Process
*To be documented once build tools are configured*

### Running the Project
*To be documented*

---

## Key Conventions

### Code Style
*To be established based on project language and framework*

**General Principles**:
- Keep code simple and readable
- Follow DRY (Don't Repeat Yourself) principle
- Write self-documenting code with clear variable names
- Add comments only when logic isn't self-evident

### Naming Conventions
*To be documented based on project language*

### File Organization
*To be documented as patterns emerge*

---

## Testing Guidelines

### Test Structure
*To be documented when tests are added*

### Running Tests
```bash
# Command to run tests (TBD)
```

### Test Coverage
*To be documented*

---

## Git Workflow

### Branch Strategy

**Main Branches**:
- `main` (or `master`): Production-ready code
- Feature branches: `claude/claude-md-<session-id>` for AI-assisted development

### Commit Message Format

Follow conventional commit format:
```
<type>: <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, semicolons, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Example**:
```
feat: add user authentication

Implement JWT-based authentication with login and logout endpoints.
Includes middleware for protected routes.
```

### Pull Request Guidelines

1. Ensure all tests pass
2. Update documentation if needed
3. Provide clear PR description with:
   - Summary of changes
   - Motivation/context
   - Testing performed
   - Breaking changes (if any)

---

## Common Tasks

### Adding a New Feature

1. Create/checkout feature branch
2. Implement the feature
3. Write tests
4. Update documentation
5. Commit with clear message
6. Push and create PR

### Fixing a Bug

1. Identify the bug location
2. Write a test that reproduces the bug (if applicable)
3. Fix the bug
4. Verify the test passes
5. Commit with fix message

### Refactoring Code

1. Ensure existing tests pass
2. Make incremental changes
3. Run tests after each change
4. Commit when tests pass
5. Document significant architectural changes

---

## AI Assistant Guidelines

### Before Making Changes

1. **Read First**: Always read files before modifying them
2. **Understand Context**: Explore related files to understand the broader context
3. **Check Tests**: Look for existing tests that might be affected
4. **Review Conventions**: Follow established patterns in the codebase

### During Development

1. **Incremental Changes**: Make small, focused changes
2. **Test Frequently**: Run tests after significant changes
3. **Document Intent**: Use clear commit messages
4. **Avoid Over-Engineering**: Only implement what's requested
5. **Security First**: Watch for common vulnerabilities (XSS, SQL injection, etc.)

### Code Modification Principles

**DO**:
- Follow existing code style and patterns
- Keep changes minimal and focused
- Write self-documenting code
- Add comments for complex logic only
- Handle errors appropriately at system boundaries
- Delete unused code completely

**DON'T**:
- Make unnecessary refactoring
- Add features not requested
- Include backwards-compatibility hacks for unused code
- Add comments to unchanged code
- Over-engineer solutions
- Add error handling for impossible scenarios
- Create abstractions for one-time operations

### File Operations

- **Prefer editing** existing files over creating new ones
- **Don't create** documentation files unless explicitly requested
- **Read before writing** to understand existing structure
- **Use specialized tools**: Read/Edit/Write instead of bash commands

### Git Operations

**Critical Rules**:
- All branches must start with `claude/` and match the session ID
- Use `git push -u origin <branch-name>` for pushing
- Retry network failures up to 4 times with exponential backoff
- Never push to main/master without explicit permission
- Never skip hooks or force push without permission
- Only commit when explicitly requested

**Workflow**:
```bash
# Fetch updates
git fetch origin <branch-name>

# Make changes, then add
git add <files>

# Commit with clear message
git commit -m "type: clear description"

# Push to feature branch
git push -u origin <branch-name>
```

### Using Tools Effectively

1. **TodoWrite**: Use for multi-step tasks (3+ steps)
2. **Task Tool**: Use for code exploration and research
3. **Parallel Execution**: Make independent tool calls together
4. **Read Tool**: Always read files before editing
5. **Grep/Glob**: For finding files and patterns

### Communication

- Be concise and clear
- Avoid emojis unless requested
- Focus on facts over validation
- Provide objective technical guidance
- Include file references with line numbers: `file.ts:123`

---

## Project-Specific Notes

### Important Considerations
*To be added as the project develops*

### Known Issues
*To be documented*

### Future Plans
*To be documented*

---

## Resources

### Documentation
*Links to relevant documentation*

### Related Projects
*Links to related repositories or resources*

### Contact
*Project maintainer information*

---

## Updating This Document

This document should be updated when:
- Project structure changes significantly
- New conventions are established
- Development workflow changes
- New tools or frameworks are added
- Common pitfalls are discovered

**Update Frequency**: As needed, at minimum when major architectural changes occur.

---

**Note for AI Assistants**: This document is a living guide. If you notice it's outdated or missing important information based on your exploration of the codebase, suggest updates or add them directly if appropriate.
