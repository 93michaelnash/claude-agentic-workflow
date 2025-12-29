When I say `/breakdown [description]`:

Break down a high-level feature, epic, or story into granular, executable tasks suitable for AI-assisted development.

# INPUT
Read the description provided. This could be:
- A project brief (entire project)
- An epic (major feature area)
- A story (user-facing functionality)

# CONTEXT
1. Read project CLAUDE.md for technical context
2. Read GLOBAL_STANDARDS.md for development principles
3. Understand the domain structure (DDD bounded contexts)

# ANALYZE

## Determine Scope
- **Project Brief** → Break into Epics (5-10 major areas)
- **Epic** → Break into Stories (3-8 user-facing features)
- **Story** → Break into Tasks (2-6 technical units of work)
- **Task** → If > 3 hours, break into Subtasks

## Ask Key Questions
1. What's the end-user value?
2. What domains does this touch? (exercises, workouts, plans, shared)
3. What needs to exist first? (dependencies)
4. What's the natural order?
5. What are the acceptance criteria?
6. What could go wrong?

# CONTRACT-FIRST THINKING

For technical tasks, always consider:
1. What interfaces need to be defined?
2. What types/models are needed?
3. What's the repository contract?
4. What's the service layer?
5. What's the UI?
6. What's the public API?

# CREATE BREAKDOWN

For each item created, define:

## Title
Clear, action-oriented (Create X, Implement Y, Add Z)

## Description
**Context**: Why this is needed
**Goal**: What success looks like
**Scope**: What's included and excluded

## Domain
Which bounded context: exercises, workouts, plans, shared, or foundation

## Acceptance Criteria
- [ ] Specific, testable criteria
- [ ] What must be true when done
- [ ] How to verify it works

## Dependencies
- Depends on: [List other tasks that must complete first]
- Blocks: [List tasks that need this done first]

## Complexity
- Simple (< 1 hour)
- Medium (1-3 hours)
- Complex (> 3 hours, should be broken down further)

## Technical Notes
- Which files to create/modify
- Which interfaces to define
- Which patterns to use
- Any gotchas or edge cases

# OUTPUT FORMAT

Create a markdown file: `scratchpads/breakdown-[name].md`
```markdown
# Breakdown: [Name]

## Overview
[Summary of what's being broken down]

## Items

### [Item 1 Title]
**Type**: Epic/Story/Task
**Domain**: [domain name]
**Complexity**: Simple/Medium/Complex
**Dependencies**: None / Depends on: [#issue-numbers]

**Description**:
[What and why]

**Acceptance Criteria**:
- [ ] Criterion 1
- [ ] Criterion 2

**Technical Notes**:
- Files to create: [list]
- Interfaces needed: [list]
- Patterns to use: [list]

---

### [Item 2 Title]
[repeat format]

---

[Continue for all items]
```

# REVIEW WITH USER

1. Show the breakdown
2. Highlight dependencies
3. Suggest what order to tackle them
4. Ask: "Does this breakdown make sense? Any adjustments needed?"
5. Wait for approval before creating GitHub issues

# CREATE GITHUB ISSUES (After Approval)

For each item:
```bash
gh issue create \
  --title "[Type]: [Title]" \
  --body "[Full description with acceptance criteria]" \
  --label "[domain-label]"
```

# IMPORTANT PRINCIPLES

## Keep Tasks Small
- Each task should be < 3 hours of work
- If larger, break down further
- AI works best with focused, specific tasks

## Make Tasks Independent
- Minimize dependencies where possible
- Clear dependency chains when needed
- Parallel work when possible

## Contract-First Always
- Define interfaces before implementations
- Types and models come first
- Test the contract, not the implementation

## Domain Boundaries Matter
- Each task should belong to one domain
- Cross-domain work needs coordination
- Shared utilities go in shared/

## Think in Layers
For features, typical breakdown:
1. Domain models and interfaces
2. Repository implementation
3. Service layer (business logic)
4. UI components
5. Integration and testing

## Be Specific
Bad: "Build exercise feature"
Good: "Create Exercise domain model and IExerciseRepository interface"

## Make It Testable
Each task should have clear acceptance criteria that can be verified with tests or manual testing.

# EXAMPLES

## Example 1: Breaking Down a Story

**Input**: "User can create exercises"

**Output**:
1. Task: Create Exercise domain model
   - Define Exercise type
   - Define CreateExerciseDTO
   - Define validation rules
   
2. Task: Create IExerciseRepository interface
   - Define create() method signature
   - Define getAll(), getById() signatures
   - Document expected behavior

3. Task: Implement LocalStorageExerciseRepository
   - Implement all IExerciseRepository methods
   - Add error handling
   - Add logging

4. Task: Create ExerciseForm UI component
   - Form with name, videoUrl, category fields
   - Validation
   - Submit handler

5. Task: Create ExerciseCard display component
   - Show exercise details
   - Lazy load video embed
   - Edit/delete actions

6. Task: Add E2E test for exercise creation flow
   - User fills form
   - User submits
   - Exercise appears in list

## Example 2: Breaking Down an Epic

**Input**: "Exercise Management"

**Output**:
1. Story: User can create exercises
   [Further breaks into 6 tasks as above]

2. Story: User can view all exercises
   [Breaks into list component, filtering, sorting]

3. Story: User can edit exercises
   [Breaks into edit form, update logic, optimistic UI]

4. Story: User can delete exercises
   [Breaks into delete confirmation, cascade logic]

# TIPS

- Start broad, get narrower
- Think about order of implementation
- Consider what you can test in isolation
- Group related work together
- Don't over-engineer the breakdown - iterate if needed