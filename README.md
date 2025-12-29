# Claude Agentic Workflow System

A systematic approach to building software with AI agents using Claude Code. This workflow enforces SOLID principles, Domain-Driven Design, and AI-first development patterns.

## What This Is

A complete workflow system for AI-assisted development that includes:
- **Global development standards** (SOLID, DRY, DDD, composition patterns)
- **Workflow commands** (plan, build, review, fix, refactor, test, breakdown)
- **Project templates** (for rapid, consistent project setup)
- **Documentation** (how to use the system effectively)

## Why This Exists

Most developers using AI assistants work ad-hoc: they paste code into ChatGPT, copy the response, and hope it works. This system provides:
- **Systematic planning** before coding
- **Enforced best practices** (linting, typing, testing)
- **Contract-first development** (interfaces before implementations)
- **Extractable, modular code** (every component can become a library)
- **Proper architecture** (DDD with bounded contexts)

## Quick Start

### 1. Install Global Standards
```cmd
REM Copy standards to your global Claude config
copy templates\GLOBAL_STANDARDS.md.template %USERPROFILE%\.claude\GLOBAL_STANDARDS.md

REM Copy workflow commands
copy commands\*.md %USERPROFILE%\.claude\commands\
```

### 2. Start a New Project
```cmd
REM Create your project (example with Vite + React)
npm create vite@latest my-project -- --template react-ts
cd my-project

REM Copy project template
copy path\to\templates\CLAUDE.md.template CLAUDE.md
REM Edit CLAUDE.md with your project details
```

### 3. Create Project Brief
```cmd
REM Copy template and fill it out
copy path\to\templates\PROJECT_BRIEF.md.template PROJECT_BRIEF.md
REM Edit with your project vision
```

### 4. Break Down the Work
```cmd
REM Start Claude Code
claude

REM In Claude Code, break down your project
/breakdown PROJECT_BRIEF.md
```

Claude will create epics, stories, and tasks as GitHub issues.

### 5. Build Systematically

For each task:
```
/plan [issue-number]   # Create detailed plan
/build [issue-number]  # Implement according to plan
/review                # Self-review before PR
```

## Workflow Commands

- `/breakdown` - Break project/epic/story into granular tasks
- `/plan` - Create implementation plan before coding
- `/build` - Build feature according to plan
- `/review` - Review code for quality, security, architecture
- `/fix` - Fix bugs systematically
- `/refactor` - Improve code quality
- `/test` - Add tests to existing code

## Core Principles

### SOLID + DRY + YAGNI
- Single Responsibility
- Open/Closed
- Liskov Substitution
- Interface Segregation
- Dependency Inversion
- Don't Repeat Yourself
- You Aren't Gonna Need It

### AI-First Development
- Write AI-readable code (explicit over clever)
- Composition over inheritance
- Contract-first (types before implementation)
- Defensive programming (errors everywhere)
- Observable operations (logging built-in)

### Domain-Driven Design
- Organize by bounded contexts
- Each domain is extractable
- Public API via index.ts
- Keep implementation details private

## Example: Exercise Tracker

See `examples/exercise-tracker/` for a complete reference implementation.

## Documentation

- [Setup Guide](docs/setup.md)
- [Usage Guide](docs/usage.md)
- [Best Practices](docs/best-practices.md)
- [Troubleshooting](docs/troubleshooting.md)

## License

MIT

## Contributing

This is a personal workflow system, but if you find it useful and want to suggest improvements, open an issue.