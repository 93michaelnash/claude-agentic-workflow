When I say `/refactor [file-path or pattern]`:

Improve code quality without changing behavior.

# ANALYZE
1. Review the current implementation
2. Identify issues:
   - Violations of SOLID
   - Duplicate code (DRY violations)
   - Components too large
   - Functions too complex
   - Missing abstractions
   - Not extractable

# PLAN
Create `scratchpads/refactor-[name]-plan.md`:
- What needs improvement?
- What abstractions to add?
- What to extract?
- How to maintain behavior?
- What tests to add?

Show me the plan, wait for approval.

# REFACTOR
```bash
git checkout -b refactor/[description]
```

1. Ensure tests exist and pass BEFORE refactoring
2. Make one change at a time
3. Run tests after each change
4. Commit after each working state

# VERIFY
1. All tests still pass
2. Behavior unchanged
3. Code quality improved
4. Type check passes
5. Lint passes

# SHOW ME
- What was improved?
- What abstractions were added?
- What was extracted?
- How is it better?