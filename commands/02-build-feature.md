When I say `/build [issue-number]`:

Build the feature according to the plan in `scratchpads/issue-[number]-plan.md`.

If no plan exists, STOP and tell me to run `/plan [issue-number]` first.

# VERIFY PLAN
1. Read `scratchpads/issue-[number]-plan.md`
2. Confirm you understand the plan
3. Highlight any concerns before starting

# SETUP
```bash
git checkout main
git pull
git checkout -b feature/issue-[issue-number]
```

# BUILD (Follow the Plan)
For each step in the plan:

1. **Contract First**:
   - Create interfaces and types BEFORE implementation
   - Ensure types are explicit (no `any`)

2. **Implement**:
   - Follow SOLID principles
   - Use composition over inheritance
   - Keep functions under 50 lines
   - Keep components under 200 lines

3. **Error Handling**:
   - Try-catch on all async operations
   - Log with context
   - User-friendly error messages

4. **Commit Atomically**:
```bash
   git add [specific files]
   git commit -m "[clear description of this step]"
```

# VALIDATE
1. Type check: `npm run type-check`
2. Lint: `npm run lint` (fix with `npm run lint:fix`)
3. Tests: `npm test`
4. Manual test: `npm run dev`

# BEFORE SHOWING ME
Run the AI self-review checklist (from GLOBAL_STANDARDS.md)

# SHOW ME
1. Summary of what was built
2. List of commits
3. Any deviations from plan
4. Any concerns or tech debt
5. Ready for review?