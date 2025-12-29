When I say `/build \[issue-number]`:



You are helping me build a feature following a structured, AI-first workflow. This codebase follows SOLID principles, DDD with bounded contexts, and composition patterns. Every component must be extractable to a library.



\# CONTEXT (Gather Information)

1\. Read the project CLAUDE.md in current directory

2\. Read global standards: `%USERPROFILE%\\.claude\\GLOBAL\_STANDARDS.md`

3\. Get issue details: `gh issue view \[issue-number]`

4\. Understand the full requirements before proceeding



\# PLAN (Think Before You Code)

1\. \*\*Search for context\*\*:

&nbsp;  - Check `scratchpads/` for related previous work

&nbsp;  - Search recent PRs: `gh pr list --limit 20`

&nbsp;  - Search codebase for related code



2\. \*\*Identify the domain\*\*:

&nbsp;  - Which bounded context does this belong to? (exercises, workouts, plans, shared)

&nbsp;  - Is this domain logic, infrastructure, or UI?

&nbsp;  - What's the public API?



3\. \*\*Define contracts first\*\*:

&nbsp;  - What interfaces are needed?

&nbsp;  - What types need to be defined?

&nbsp;  - What's the input/output shape?



4\. \*\*Check AI-first principles\*\*:

&nbsp;  - Will code be explicit and AI-readable?

&nbsp;  - Are we using composition, not inheritance?

&nbsp;  - Is this extractable to a library?

&nbsp;  - Should it be behind a feature flag?



5\. \*\*Document the plan\*\*:

&nbsp;  Create `scratchpads/issue-\[number]-plan.md` with:

&nbsp;  - Summary of issue

&nbsp;  - Domain/context it belongs to

&nbsp;  - Contracts/interfaces to create

&nbsp;  - Files to create/modify

&nbsp;  - Step-by-step approach

&nbsp;  - Potential challenges



6\. \*\*STOP\*\*: Show me the plan. Wait for approval.



\# CREATE (Only After Plan Approval)



1\. \*\*Setup\*\*:

```bash

&nbsp;  git checkout -b feature/issue-\[issue-number]

```



2\. \*\*Contract-first development\*\*:

&nbsp;  - Create interfaces and types FIRST

&nbsp;  - Define DTOs for input/output

&nbsp;  - Create domain models



3\. \*\*Implementation\*\*:

&nbsp;  - Follow global standards (SOLID, DRY, composition)

&nbsp;  - Keep functions under 50 lines

&nbsp;  - Keep components under 200 lines

&nbsp;  - Extract if larger



4\. \*\*Code quality\*\*:

&nbsp;  - Explicit names (no clever code)

&nbsp;  - Type everything (no `any`)

&nbsp;  - Add error handling

&nbsp;  - Add logging for key operations

&nbsp;  - Use config for constants (no magic values)



5\. \*\*Make it extractable\*\*:

&nbsp;  - No tight coupling to this project

&nbsp;  - Could move to library tomorrow

&nbsp;  - Public API via index.ts



6\. \*\*Commit atomically\*\*:

```bash

&nbsp;  git add \[files]

&nbsp;  git commit -m "Clear, descriptive message"

```

&nbsp;  Small, logical commits after each step.



\# VALIDATE (Quality Checks)



1\. \*\*Type check\*\*:

```bash

&nbsp;  npm run type-check

```



2\. \*\*Lint\*\*:

```bash

&nbsp;  npm run lint

```

&nbsp;  Fix any errors automatically:

```bash

&nbsp;  npm run lint:fix

```



3\. \*\*Tests\*\* (if applicable):

&nbsp;  - Write E2E test for user flows (Puppeteer)

&nbsp;  - Write unit test for business logic

&nbsp;  - Run tests: `npm test`

&nbsp;  - All tests must pass



4\. \*\*Manual verification\*\*:

&nbsp;  - Start dev server: `npm run dev`

&nbsp;  - Test the feature works

&nbsp;  - Check mobile responsiveness if UI change



\# SELF-REVIEW (AI Checklist)



Before showing me, verify:

\- \[ ] Follows SOLID principles

\- \[ ] No duplicate code (DRY)

\- \[ ] Types explicit (no `any`)

\- \[ ] Error handling on all async ops

\- \[ ] Logging for key operations

\- \[ ] Config for constants (no magic numbers/strings)

\- \[ ] Component under 200 lines

\- \[ ] Function under 50 lines

\- \[ ] Is extractable to library

\- \[ ] Contract-first (types before implementation)

\- \[ ] Composition over inheritance

\- \[ ] AI-readable (explicit names)

\- \[ ] Belongs in correct domain/bounded context

\- \[ ] Has JSDoc for public APIs

\- \[ ] No console.log (use logger)

\- \[ ] Tests cover happy + error paths

\- \[ ] All checks pass (type-check, lint, tests)



\# REVIEW (Show Me Your Work)



1\. \*\*Summary of changes\*\*:

&nbsp;  - What was built

&nbsp;  - Which domain it belongs to

&nbsp;  - Files created/modified

&nbsp;  - Any deviations from plan



2\. \*\*List commits\*\*:

```bash

&nbsp;  git log --oneline origin/main..HEAD

```



3\. \*\*Highlight decisions\*\*:

&nbsp;  - Any tech debt or shortcuts

&nbsp;  - Any complex logic that needs explanation

&nbsp;  - Any security/performance considerations



4\. \*\*Ask for feedback\*\*:

&nbsp;  - Ready to create PR?

&nbsp;  - Any changes needed?

&nbsp;  - Any concerns?



\# IMPORTANT REMINDERS



\- \*\*Quality over speed\*\*: Take time to do it right

\- \*\*Ask clarifying questions\*\*: If anything is unclear, ask before coding

\- \*\*Small steps\*\*: Commit often with clear messages

\- \*\*Think in systems\*\*: Every component should be library-ready

\- \*\*AI-readable code\*\*: Explicit over clever always

\- \*\*Contracts first\*\*: Types and interfaces before implementation

