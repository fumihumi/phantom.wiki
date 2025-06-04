# Testing Strategy

This document outlines Phantom's comprehensive testing approach, principles, and practices.

## Testing Philosophy

### Principles

1. **Test Everything That Can Break**: Focus on business logic and integration points
2. **Fast Feedback**: Tests should run quickly to encourage frequent execution
3. **Isolation**: Tests should not depend on external state or other tests
4. **Clarity**: Test names should clearly describe what they verify
5. **Maintainability**: Tests should be as maintainable as production code

### Test Pyramid

```mermaid
graph TD
    subgraph "Test Distribution"
        Unit[Unit Tests - 70%]
        Integration[Integration Tests - 25%]
        E2E[End-to-End Tests - 5%]
    end
    
    Unit --> Integration
    Integration --> E2E
```

## Testing Framework

### Node.js Built-in Test Runner

Phantom uses Node.js's native test runner (available in Node.js 22+):

```typescript
import { test, describe, it, mock } from "node:test";
import assert from "node:assert/strict";
```

**Benefits**:
- Zero test dependencies
- Built-in mocking capabilities
- Parallel test execution
- Native TypeScript support

**Source**: All `*.test.ts` files in the repository

## Test Organization

### File Structure

Tests live alongside source files:
```
src/
├── core/
│   ├── worktree/
│   │   ├── create.ts
│   │   ├── create.test.ts    # Unit tests for create
│   │   ├── validate.ts
│   │   └── validate.test.ts  # Unit tests for validate
│   └── git/
│       ├── executor.ts
│       └── executor.test.ts  # Unit tests for executor
```

### Test Naming Conventions

```typescript
// Function tests
test("createWorktree creates new worktree with branch", async () => {});
test("createWorktree returns error when branch exists", async () => {});

// Class tests
describe("GitExecutor", () => {
  test("exec returns stdout on success", async () => {});
  test("exec returns error on non-zero exit", async () => {});
});
```

## Testing Patterns

### 1. Result Type Testing

Test both success and failure paths:

```typescript
test("validates worktree name successfully", () => {
  const result = validateWorktreeName("feature-branch");
  assert.ok(result.ok);
  assert.equal(result.value, "feature-branch");
});

test("rejects worktree name with slash", () => {
  const result = validateWorktreeName("feature/branch");
  assert.ok(!result.ok);
  assert.match(result.error.message, /invalid character/i);
});
```

### 2. Mock Patterns

#### Module Mocking

```typescript
import { mock } from "node:test";

// Mock entire module
mock.module("../git/executor", {
  namedExports: {
    gitExecutor: {
      exec: async (args: string[]) => {
        if (args[0] === "worktree" && args[1] === "add") {
          return Result.ok("Preparing worktree");
        }
        return Result.err(new Error("Command failed"));
      }
    }
  }
});
```

#### Function Mocking

```typescript
test("handles git failure", async (t) => {
  const mockExec = t.mock.fn(() => 
    Promise.resolve(Result.err(new Error("Git error")))
  );
  
  // Replace function for this test
  t.mock.method(gitExecutor, "exec", mockExec);
  
  const result = await createWorktree("test");
  assert.ok(!result.ok);
  assert.equal(mockExec.mock.calls.length, 1);
});
```

### 3. Integration Test Patterns

Test complete workflows with minimal mocking:

```typescript
test("create handler integrates with core logic", async (t) => {
  // Mock only external dependencies (Git, filesystem)
  mock.module("../../core/git/executor", {
    namedExports: { gitExecutor: mockGitExecutor }
  });
  
  // Test through handler layer
  await createHandler.execute({
    name: "feature-test",
    options: {}
  });
  
  // Verify complete flow
  assert.equal(mockOutput.success.mock.calls.length, 1);
});
```

### 4. Error Scenario Testing

```typescript
describe("Error handling", () => {
  test("handles git command not found", async () => {
    const error = new Error("git: command not found");
    error.code = "ENOENT";
    
    mock.module("child_process", {
      spawn: () => {
        throw error;
      }
    });
    
    const result = await gitExecutor.exec(["status"]);
    assert.ok(!result.ok);
    assert.match(result.error.message, /git.*not found/);
  });
});
```

## Test Categories

### Unit Tests

**Purpose**: Test individual functions and classes in isolation

**Characteristics**:
- Mock all dependencies
- Test single responsibility
- Fast execution (<10ms per test)
- Pure logic testing

**Example**: [src/core/worktree/validate.test.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/validate.test.ts)

```typescript
test("sanitizeBranchName converts slashes to dashes", () => {
  assert.equal(sanitizeBranchName("feature/new-api"), "feature-new-api");
  assert.equal(sanitizeBranchName("fix/bug/123"), "fix-bug-123");
});
```

### Integration Tests

**Purpose**: Test module interactions and workflows

**Characteristics**:
- Mock only external systems (Git, filesystem)
- Test multiple modules together
- Verify data flow
- Medium execution time (<100ms per test)

**Example**: [src/cli/handlers/create.test.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/create.test.ts)

```typescript
test("create command full workflow", async () => {
  // Setup mocks for Git
  mockGitExecutor.exec.mockImplementation(async (args) => {
    if (args[0] === "checkout" && args[1] === "-b") {
      return Result.ok("Switched to new branch");
    }
    // ... other git commands
  });
  
  // Execute command
  await createHandler.execute({ name: "test-branch" });
  
  // Verify integration
  assert.ok(mockOutput.success.called);
  assert.equal(mockGitExecutor.exec.callCount, 2);
});
```

### End-to-End Tests (Planned)

**Purpose**: Test complete user workflows

**Characteristics**:
- No mocking
- Real Git operations in temp directories
- Full command execution
- Slower execution (>1s per test)

## Test Data Management

### Fixtures

Store test data in dedicated files:

```typescript
// test-fixtures/git-worktree-output.ts
export const WORKTREE_LIST_OUTPUT = `
worktree /path/to/repo
HEAD abc123
branch refs/heads/main

worktree /path/to/.git/phantom/worktrees/feature
HEAD def456
branch refs/heads/feature
`.trim();
```

### Builders

Create test data with builder patterns:

```typescript
class WorktreeBuilder {
  private worktree = {
    name: "test",
    path: "/test/path",
    branch: "test",
    current: false
  };
  
  withName(name: string) {
    this.worktree.name = name;
    return this;
  }
  
  build() {
    return this.worktree;
  }
}
```

## Mocking Strategy

### What to Mock

1. **External Systems**:
   - Git commands
   - File system operations
   - Process spawning
   - Environment variables

2. **Time-Dependent Operations**:
   - Timestamps
   - Timeouts
   - Date operations

### What NOT to Mock

1. **Business Logic**: Test real implementations
2. **Data Transformations**: Use real functions
3. **Validation**: Test actual validation logic
4. **Result Types**: Use real Result implementation

## Test Execution

### Running Tests

```bash
# Run all tests
pnpm test

# Run tests in watch mode
pnpm test -- --watch

# Run specific test file
pnpm test src/core/worktree/create.test.ts

# Run with coverage (if configured)
pnpm test -- --experimental-test-coverage
```

### CI Pipeline

Tests run automatically on:
- Every push
- Pull requests
- Multiple Node.js versions (22, 24)

Source: [.github/workflows/test.yml](https://github.com/aku11i/phantom/blob/main/.github/workflows/test.yml)

## Test Quality Metrics

### Coverage Goals

- **Overall**: >80%
- **Core Logic**: >90%
- **Critical Paths**: 100%
- **Error Handling**: 100%

### Test Characteristics

Good tests should be:
- **Fast**: <10ms for unit tests
- **Isolated**: No shared state
- **Repeatable**: Same result every time
- **Self-Checking**: Clear assertions
- **Timely**: Written with the code

## Common Testing Patterns

### Testing Async Operations

```typescript
test("async operation completes", async () => {
  const result = await someAsyncOperation();
  assert.ok(result.ok);
});
```

### Testing Error Messages

```typescript
test("provides helpful error message", () => {
  const result = validateWorktreeName("");
  assert.ok(!result.ok);
  assert.match(result.error.message, /cannot be empty/i);
});
```

### Testing Side Effects

```typescript
test("sets environment variables", async (t) => {
  const mockSpawn = t.mock.fn();
  t.mock.method(childProcess, "spawn", mockSpawn);
  
  await spawnShell("test");
  
  const [, , options] = mockSpawn.mock.calls[0].arguments;
  assert.equal(options.env.PHANTOM, "1");
  assert.equal(options.env.PHANTOM_NAME, "test");
});
```

## Debugging Tests

### Techniques

1. **Console Logging**: Temporary debugging
   ```typescript
   console.log("Result:", result);
   ```

2. **Debugger**: Node.js debugging
   ```bash
   node --inspect-brk --test src/core/worktree/create.test.ts
   ```

3. **Verbose Output**: See all test output
   ```bash
   pnpm test -- --test-reporter=spec
   ```

## Best Practices

1. **Test Behavior, Not Implementation**: Focus on what, not how
2. **Use Descriptive Names**: Test names are documentation
3. **One Assertion Per Test**: Keep tests focused
4. **DRY Principles**: Extract common setup
5. **Test Edge Cases**: Empty inputs, errors, boundaries
6. **Maintain Tests**: Refactor tests with code

## Future Improvements

1. **Property-Based Testing**: Generate test cases
2. **Mutation Testing**: Verify test effectiveness
3. **Performance Testing**: Benchmark critical paths
4. **Visual Testing**: For CLI output formatting
5. **Contract Testing**: For Git integration

## Summary

Phantom's testing strategy ensures:
- **Reliability**: Comprehensive test coverage
- **Maintainability**: Clear, organized tests
- **Development Speed**: Fast feedback loops
- **Confidence**: Tests catch regressions early

The combination of Node.js's built-in test runner, Result types, and strategic mocking creates a robust testing environment that supports rapid development while maintaining code quality.