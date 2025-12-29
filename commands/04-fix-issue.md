When I say `/fix [issue-number]`:

Fix a bug following best practices.

# UNDERSTAND THE BUG
1. Read issue: `gh issue view [issue-number]`
2. Reproduce the bug (if possible)
3. Identify root cause

# PLAN THE FIX
Create `scratchpads/bugfix-[number]-plan.md`:
- What's the root cause?
- What needs to change?
- What could break?
- How to test the fix?

Show me the plan, wait for approval.

# IMPLEMENT FIX
```bash
git checkout -b bugfix/issue-[issue-number]
```

1. Make the minimal change needed
2. Don't refactor unrelated code
3. Add test to prevent regression
4. Commit with clear message

# VERIFY
1. Bug is fixed
2. No new bugs introduced
3. Tests pass
4. Type check passes
5. Lint passes

# SHOW ME
- What was the bug?
- What was the root cause?
- What did you change?
- How did you verify the fix?