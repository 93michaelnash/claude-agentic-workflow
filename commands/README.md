# Claude Workflow Commands

## Development Workflow

### Planning & Building
1. `/plan [issue-number]` - Create detailed plan before coding
2. `/build [issue-number]` - Build feature according to plan
3. `/review [branch or PR]` - Review code for quality/security
4. `/fix [issue-number]` - Fix a bug
5. `/refactor [file-path]` - Improve code quality
6. `/test [file-path]` - Add tests to existing code

## Workflow Patterns

### New Feature (Complete Flow)
```
1. Create GitHub issue
2. /plan [issue-number]     → Review plan
3. /build [issue-number]    → Review implementation
4. /review [branch-name]    → Fix any issues
5. Create PR
6. Merge
```

### Bug Fix
```
1. Create GitHub issue
2. /fix [issue-number]      → Review fix
3. Create PR
4. Merge
```

### Code Improvement
```
1. /refactor [file-path]    → Review changes
2. Create PR
3. Merge
```

## Command Principles

All commands follow:
- SOLID principles
- Contract-first development
- AI-readable code
- Defensive programming
- Observable operations (logging)