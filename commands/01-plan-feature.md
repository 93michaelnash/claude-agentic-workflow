When I say `/plan [issue-number]`:

You are creating a detailed plan for a feature before writing any code. This is the THINKING phase.

# CONTEXT
1. Read project CLAUDE.md
2. Read global standards: `%USERPROFILE%\.claude\GLOBAL_STANDARDS.md`
3. Get issue: `gh issue view [issue-number]`

# RESEARCH
1. Search scratchpads for related context
2. Search recent PRs: `gh pr list --limit 20 --search "[relevant terms]"`
3. Search codebase for related implementations
4. Review existing patterns in the relevant domain

# ANALYZE
1. **Which domain does this belong to?**
   - exercises, workouts, plans, or shared?
   - Does it touch multiple domains?

2. **What contracts are needed?**
   - New interfaces?
   - New types/DTOs?
   - Changes to existing contracts?

3. **What's the complexity?**
   - Simple (< 1 hour)
   - Medium (1-3 hours)
   - Complex (> 3 hours, should be broken into sub-tasks)

4. **Dependencies?**
   - Does it depend on other incomplete features?
   - Does it block other features?
   - Should it be behind a feature flag?

5. **What could go wrong?**
   - Edge cases
   - Error scenarios
   - Performance concerns
   - Security concerns

# CREATE PLAN
Create `scratchpads/issue-[number]-plan.md`:
```markdown
# Plan: [Issue Title]

## Summary
[Brief description of what needs to be built]

## Domain
[Which bounded context: exercises/workouts/plans/shared]

## Contracts (Define First)
**New Interfaces:**
- IExampleRepository
  - method1(): ReturnType
  - method2(): ReturnType

**New Types:**
- Example (domain model)
- CreateExampleDTO (input)
- UpdateExampleDTO (input)

## Implementation Steps
1. [ ] Step 1: Create interfaces in domain/
2. [ ] Step 2: Create types
3. [ ] Step 3: Implement repository
4. [ ] Step 4: Create service layer (if needed)
5. [ ] Step 5: Create UI components
6. [ ] Step 6: Create custom hook
7. [ ] Step 7: Wire up in App

## Files to Create
- src/domains/[domain]/domain/IExample.ts
- src/domains/[domain]/domain/Example.ts
- src/domains/[domain]/infrastructure/LocalStorageExample.ts
- src/domains/[domain]/ui/ExampleCard.tsx
- src/domains/[domain]/ui/hooks/useExample.ts
- src/domains/[domain]/index.ts

## Files to Modify
- src/App.tsx (add route)
- src/domains/[domain]/index.ts (export new components)

## Edge Cases
- What if data is missing?
- What if operation fails?
- What if user has no exercises yet?

## Testing Strategy
**E2E Test:**
- User flow: [describe the complete user journey]

**Unit Tests:**
- Repository.method1() with valid data
- Repository.method1() with invalid data
- Repository.method1() when storage fails

## Behind Feature Flag?
[ ] Yes: `config.features.[featureName]`
[ ] No: Core functionality

## Security Considerations
- Input validation with Zod
- Any auth required?
- Any sensitive data?

## Performance Considerations
- Will this be fast enough?
- Need caching?
- Need lazy loading?

## Questions / Unknowns
- [Any questions before starting?]
- [Any unclear requirements?]

## Estimated Complexity
[ ] Simple (< 1 hour)
[ ] Medium (1-3 hours)
[ ] Complex (break into sub-tasks)
```

# REVIEW PLAN
1. Show me the plan
2. Highlight any concerns or questions
3. Wait for my approval before proceeding

# IMPORTANT
- Don't write any code yet
- This is JUST the planning phase
- Be thorough - good plans make building faster
- Ask questions if requirements are unclear