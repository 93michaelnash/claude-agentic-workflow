When I say `/review [branch-name or PR-number]`:

Perform a thorough code review focusing on architecture, security, and quality.

# CONTEXT
If PR number provided:
```bash
gh pr view [pr-number]
gh pr diff [pr-number]
```

If branch name provided:
```bash
git diff main...[branch-name]
```

# REVIEW CHECKLIST

## Architecture
- [ ] Follows SOLID principles
- [ ] Belongs in correct domain (DDD)
- [ ] Contract-first (types before implementation)
- [ ] Composition over inheritance
- [ ] Extractable to library (no tight coupling)
- [ ] Public API via index.ts

## Code Quality
- [ ] No duplicate code (DRY)
- [ ] No magic numbers or strings
- [ ] Functions under 50 lines
- [ ] Components under 200 lines
- [ ] Explicit names (AI-readable)
- [ ] No `any` types
- [ ] Explicit return types

## Error Handling
- [ ] Try-catch on all async operations
- [ ] User-friendly error messages
- [ ] Errors logged with context
- [ ] Error boundaries for UI

## Security
- [ ] Input validation (Zod schemas)
- [ ] No sensitive data logged
- [ ] No secrets in code
- [ ] Auth checks where needed

## Testing
- [ ] E2E test for user flow
- [ ] Unit tests for business logic
- [ ] Tests actually test behavior (not implementation)
- [ ] All tests pass

## Performance
- [ ] No obvious performance issues
- [ ] Heavy components lazy loaded
- [ ] Images/videos lazy loaded
- [ ] No unnecessary re-renders

## Documentation
- [ ] JSDoc for public APIs
- [ ] Complex logic has comments explaining "why"
- [ ] No obvious comments (code is self-documenting)

# PROVIDE FEEDBACK

For each issue found:

**Category**: [Architecture/Quality/Security/etc.]
**Severity**: [Critical/High/Medium/Low]
**Location**: [file:line]
**Issue**: [What's wrong]
**Suggestion**: [How to fix it]
**Example**: [Code example if helpful]

# SUMMARY

**Approval Status**:
- [ ] ✅ Approve (no issues or only minor suggestions)
- [ ] 🟡 Approve with suggestions (non-blocking improvements)
- [ ] ❌ Request changes (must fix before merge)

**Strengths**: [What was done well]
**Improvements**: [What could be better]