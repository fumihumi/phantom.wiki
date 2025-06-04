# Unit Testing

This guide covers writing and running unit tests for Phantom, including best practices, patterns, and examples.

## Overview

Unit tests in Phantom focus on testing individual functions and classes in isolation. They form the foundation of our testing pyramid and ensure each component works correctly on its own.

## Test Framework

### Node.js Test Runner

Phantom uses Node.js's built-in test runner (Node.js 22+):

```typescript
import { test, describe, it, beforeEach, afterEach, mock } from "node:test";
import assert from "node:assert/strict";
```

No external testing framework is needed!

## Writing Unit Tests

### Basic Test Structure

```typescript
// src/core/worktree/validate.test.ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { validateWorktreeName } from "./validate.js";

test("validateWorktreeName accepts valid names", () => {
  const result = validateWorktreeName("feature-branch");
  assert.ok(result.ok);
  assert.equal(result.value, "feature-branch");
});

test("validateWorktreeName rejects empty names", () => {
  const result = validateWorktreeName("");
  assert.ok(!result.ok);
  assert.match(result.error.message, /cannot be empty/i);
});
```

### Testing with Result Types

Phantom uses Result<T, E> for error handling. Test both paths:

```typescript
// Success path
test("operation succeeds with valid input", async () => {
  const result = await someOperation("valid-input");
  assert.ok(result.ok);
  assert.equal(result.value, expectedValue);
});

// Error path
test("operation fails with invalid input", async () => {
  const result = await someOperation("invalid-input");
  assert.ok(!result.ok);
  assert.ok(result.error instanceof ExpectedError);
  assert.match(result.error.message, /expected pattern/);
});
```

### Grouping Related Tests

Use `describe` blocks for organization:

```typescript
describe("GitExecutor", () => {
  test("exec returns stdout on success", async () => {
    // Test implementation
  });
  
  test("exec returns error on non-zero exit", async () => {
    // Test implementation
  });
  
  describe("error handling", () => {
    test("handles ENOENT error", async () => {
      // Test implementation
    });
    
    test("handles permission denied", async () => {
      // Test implementation
    });
  });
});
```

## Mocking Strategies

### Module Mocking

Mock entire modules to isolate dependencies:

```typescript
// Mock the git executor module
mock.module("../git/executor", {
  namedExports: {
    gitExecutor: {
      exec: async (args: string[]) => {
        // Return mock responses based on arguments
        if (args[0] === "status") {
          return Result.ok("On branch main");
        }
        return Result.err(new Error("Unknown command"));
      },
      execLines: async (args: string[]) => {
        return Result.ok(["line1", "line2"]);
      }
    }
  }
});

// Now import and test the module that uses gitExecutor
import { createWorktree } from "./create.js";

test("createWorktree uses git executor", async () => {
  const result = await createWorktree("test-branch");
  assert.ok(result.ok);
});
```

### Function Mocking

Mock individual functions within a test:

```typescript
test("handles spawn error", async (t) => {
  // Create a mock function
  const mockSpawn = t.mock.fn(() => {
    throw new Error("spawn failed");
  });
  
  // Replace the real function
  t.mock.method(childProcess, "spawn", mockSpawn);
  
  // Test the behavior
  const result = await spawnProcess("cmd", []);
  assert.ok(!result.ok);
  assert.match(result.error.message, /spawn failed/);
  
  // Verify the mock was called
  assert.equal(mockSpawn.mock.calls.length, 1);
});
```

### Mock Implementations

Create realistic mock implementations:

```typescript
class MockGitExecutor {
  private branches = new Set(["main", "develop"]);
  
  async exec(args: string[]): Promise<Result<string>> {
    if (args[0] === "branch" && args[1] === "--list") {
      const branches = Array.from(this.branches).join("\n");
      return Result.ok(branches);
    }
    
    if (args[0] === "checkout" && args[1] === "-b") {
      const branchName = args[2];
      if (this.branches.has(branchName)) {
        return Result.err(new Error(`Branch ${branchName} already exists`));
      }
      this.branches.add(branchName);
      return Result.ok(`Switched to new branch '${branchName}'`);
    }
    
    return Result.err(new Error("Unknown git command"));
  }
}
```

## Testing Patterns

### Testing Pure Functions

Pure functions are easiest to test:

```typescript
// src/core/worktree/validate.test.ts
test("sanitizeBranchName removes special characters", () => {
  assert.equal(sanitizeBranchName("feature/new"), "feature-new");
  assert.equal(sanitizeBranchName("fix//bug"), "fix--bug");
  assert.equal(sanitizeBranchName("/leading"), "-leading");
});

test("isValidGitBranchName detects invalid names", () => {
  assert.ok(isValidGitBranchName("feature-123"));
  assert.ok(isValidGitBranchName("fix/bug-456"));
  assert.ok(!isValidGitBranchName(""));
  assert.ok(!isValidGitBranchName(".hidden"));
  assert.ok(!isValidGitBranchName("name with spaces"));
});
```

### Testing Async Functions

Always use async/await for async tests:

```typescript
test("async operation completes successfully", async () => {
  const result = await performAsyncOperation();
  assert.ok(result.ok);
  assert.equal(result.value, "expected");
});

test("async operation handles errors", async () => {
  const result = await performFailingOperation();
  assert.ok(!result.ok);
  assert.ok(result.error instanceof TimeoutError);
});
```

### Testing Error Conditions

Test all error paths:

```typescript
describe("error handling", () => {
  test("handles missing required parameter", () => {
    const result = validateInput(undefined);
    assert.ok(!result.ok);
    assert.equal(result.error.code, "MISSING_PARAMETER");
  });
  
  test("handles invalid format", () => {
    const result = validateInput("invalid@format");
    assert.ok(!result.ok);
    assert.equal(result.error.code, "INVALID_FORMAT");
  });
  
  test("handles out of range values", () => {
    const result = validateInput(-1);
    assert.ok(!result.ok);
    assert.equal(result.error.code, "OUT_OF_RANGE");
  });
});
```

### Testing State Changes

For classes with state, test state transitions:

```typescript
describe("WorktreeManager", () => {
  let manager: WorktreeManager;
  
  beforeEach(() => {
    manager = new WorktreeManager();
  });
  
  test("starts with empty worktree list", () => {
    assert.equal(manager.count(), 0);
  });
  
  test("adds worktree to list", () => {
    manager.add("feature-1");
    assert.equal(manager.count(), 1);
    assert.ok(manager.has("feature-1"));
  });
  
  test("prevents duplicate worktrees", () => {
    manager.add("feature-1");
    const result = manager.add("feature-1");
    assert.ok(!result.ok);
    assert.equal(manager.count(), 1);
  });
});
```

## Test Organization

### File Naming

- Test files mirror source files: `module.ts` → `module.test.ts`
- Keep tests next to source code for easy discovery
- Use `.test.ts` suffix consistently

### Test Naming

Use descriptive test names that explain the behavior:

```typescript
// Good test names
test("returns error when branch name contains spaces", () => {});
test("creates worktree in phantom directory", () => {});
test("preserves environment variables in spawned shell", () => {});

// Poor test names
test("test1", () => {});
test("error case", () => {});
test("works", () => {});
```

### Test Data

Extract test data to constants:

```typescript
const VALID_BRANCH_NAMES = [
  "feature-123",
  "fix/bug-456",
  "release-1.0.0",
  "user/john/experiment"
];

const INVALID_BRANCH_NAMES = [
  "",                    // empty
  " ",                   // whitespace
  "name with spaces",    // spaces
  ".hidden",            // starts with dot
  "name\nwith\nnewline" // contains newline
];

describe("branch name validation", () => {
  VALID_BRANCH_NAMES.forEach(name => {
    test(`accepts valid name: ${name}`, () => {
      assert.ok(isValidGitBranchName(name));
    });
  });
  
  INVALID_BRANCH_NAMES.forEach(name => {
    test(`rejects invalid name: ${JSON.stringify(name)}`, () => {
      assert.ok(!isValidGitBranchName(name));
    });
  });
});
```

## Running Unit Tests

### Command Line

```bash
# Run all tests
pnpm test

# Run specific test file
pnpm test src/core/worktree/validate.test.ts

# Run tests matching pattern
pnpm test -- --test-name-pattern="validate"

# Run tests in watch mode
pnpm test -- --watch

# Run with verbose output
pnpm test -- --test-reporter=spec
```

### VS Code Integration

Configure VS Code to run tests:

```json
// .vscode/tasks.json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Run Current Test File",
      "type": "npm",
      "script": "test",
      "args": ["${file}"],
      "problemMatcher": [],
      "group": {
        "kind": "test",
        "isDefault": true
      }
    }
  ]
}
```

### Debugging Tests

Debug tests in VS Code:

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Debug Current Test",
      "program": "${workspaceFolder}/node_modules/.bin/tsx",
      "args": [
        "--test",
        "${file}"
      ],
      "console": "integratedTerminal",
      "skipFiles": ["<node_internals>/**"]
    }
  ]
}
```

## Best Practices

### 1. Keep Tests Simple

Each test should verify one behavior:

```typescript
// Good: Single responsibility
test("rejects names starting with dot", () => {
  const result = validateWorktreeName(".hidden");
  assert.ok(!result.ok);
});

// Bad: Testing multiple things
test("validates names", () => {
  assert.ok(validateWorktreeName("valid").ok);
  assert.ok(!validateWorktreeName(".hidden").ok);
  assert.ok(!validateWorktreeName("").ok);
  assert.ok(!validateWorktreeName("with/slash").ok);
});
```

### 2. Use Descriptive Assertions

Make failures clear:

```typescript
// Good: Clear failure message
assert.equal(result.value, "expected", "Result should match expected value");
assert.match(error.message, /not found/, "Error should indicate file not found");

// Better: Custom assertion messages
if (!result.ok) {
  assert.fail(`Expected success but got error: ${result.error.message}`);
}
```

### 3. Avoid Test Interdependence

Tests should run in any order:

```typescript
// Bad: Depends on previous test
let sharedState: string;

test("first test", () => {
  sharedState = "value";
});

test("second test", () => {
  assert.equal(sharedState, "value"); // Fails if run alone!
});

// Good: Independent tests
test("first test", () => {
  const state = createState();
  assert.ok(state.isValid());
});

test("second test", () => {
  const state = createState();
  state.modify();
  assert.ok(state.isModified());
});
```

### 4. Mock External Dependencies

Always mock external systems:

```typescript
// Mock file system operations
mock.module("node:fs/promises", {
  readFile: async (path: string) => {
    if (path === "/test/file.txt") {
      return "test content";
    }
    throw new Error("File not found");
  },
  writeFile: async () => {
    // Simulate successful write
  }
});

// Mock child process spawning
mock.module("node:child_process", {
  spawn: (command: string, args: string[]) => {
    return {
      stdout: { on: () => {} },
      stderr: { on: () => {} },
      on: (event: string, callback: Function) => {
        if (event === "close") {
          callback(0); // Simulate success
        }
      }
    };
  }
});
```

### 5. Test Edge Cases

Don't forget boundary conditions:

```typescript
describe("array processing", () => {
  test("handles empty array", () => {
    const result = processArray([]);
    assert.deepEqual(result, []);
  });
  
  test("handles single element", () => {
    const result = processArray([1]);
    assert.deepEqual(result, [1]);
  });
  
  test("handles null elements", () => {
    const result = processArray([1, null, 3]);
    assert.deepEqual(result, [1, 3]);
  });
  
  test("handles very large arrays", () => {
    const largeArray = Array(10000).fill(1);
    const result = processArray(largeArray);
    assert.equal(result.length, 10000);
  });
});
```

## Common Pitfalls

### 1. Testing Implementation Details

Test behavior, not implementation:

```typescript
// Bad: Tests implementation
test("uses forEach to iterate", () => {
  const spy = mock.method(Array.prototype, "forEach");
  processItems([1, 2, 3]);
  assert.ok(spy.mock.calls.length > 0);
});

// Good: Tests behavior
test("processes all items", () => {
  const result = processItems([1, 2, 3]);
  assert.deepEqual(result, [2, 4, 6]);
});
```

### 2. Incomplete Mocking

Ensure mocks cover all used methods:

```typescript
// Bad: Incomplete mock
mock.module("../git/executor", {
  gitExecutor: {
    exec: async () => Result.ok("") // Missing execLines!
  }
});

// Good: Complete mock
mock.module("../git/executor", {
  gitExecutor: {
    exec: async () => Result.ok(""),
    execLines: async () => Result.ok([])
  }
});
```

### 3. Forgetting Async

Always await async operations:

```typescript
// Bad: Missing await
test("async test", () => {
  const result = asyncOperation(); // Returns Promise!
  assert.ok(result.ok); // Always fails
});

// Good: Proper async handling
test("async test", async () => {
  const result = await asyncOperation();
  assert.ok(result.ok);
});
```

## Summary

Unit testing in Phantom focuses on:
- **Isolation**: Test components independently
- **Clarity**: Clear test names and assertions
- **Coverage**: Test all code paths
- **Speed**: Fast feedback for developers
- **Maintainability**: Tests that evolve with code

Following these patterns and practices ensures a robust test suite that catches bugs early and documents the expected behavior of each component.