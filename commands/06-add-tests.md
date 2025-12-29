When I say `/test [file-path]`:

Add tests to existing code.

# ANALYZE CODE
1. Read the file
2. Identify what needs testing:
   - Public API (functions/methods)
   - Edge cases
   - Error scenarios

# PLAN TESTS
List test cases:
- Happy path
- Edge cases
- Error scenarios
- Invalid inputs

# WRITE TESTS
Create test file next to source:
- `Example.ts` → `Example.test.ts`

**For business logic (unit tests):**
```typescript
describe('ExerciseRepository', () => {
  it('creates exercise with valid data', async () => {
    // Test implementation
  });
  
  it('throws error with invalid data', async () => {
    // Test error handling
  });
});
```

**For user flows (E2E with Puppeteer):**
```typescript
describe('Create Exercise Flow', () => {
  it('user can create and view exercise', async () => {
    // Puppeteer test
  });
});
```

# VERIFY
1. All tests pass: `npm test`
2. Code coverage improved
3. Tests actually test behavior (not implementation)

# SHOW ME
- What was tested?
- What coverage was achieved?
- Any edge cases still untested?