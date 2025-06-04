# Debugging

This guide covers debugging techniques and tools for troubleshooting Phantom during development and in production.

## Development Debugging

### VS Code Debugging

#### Setting Up the Debugger

1. **Create launch configuration** (`.vscode/launch.json`):
   ```json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "type": "node",
         "request": "launch",
         "name": "Debug Phantom Command",
         "program": "${workspaceFolder}/dist/bin/phantom.js",
         "args": ["create", "test-branch"],
         "outFiles": ["${workspaceFolder}/dist/**/*.js"],
         "sourceMaps": true,
         "preLaunchTask": "npm: build",
         "console": "integratedTerminal"
       },
       {
         "type": "node",
         "request": "launch",
         "name": "Debug Current Test",
         "program": "${workspaceFolder}/node_modules/.bin/tsx",
         "args": ["--test", "${file}"],
         "cwd": "${workspaceFolder}",
         "console": "integratedTerminal",
         "skipFiles": ["<node_internals>/**"]
       }
     ]
   }
   ```

2. **Create build task** (`.vscode/tasks.json`):
   ```json
   {
     "version": "2.0.0",
     "tasks": [
       {
         "type": "npm",
         "script": "build",
         "group": "build",
         "problemMatcher": ["$tsc"],
         "label": "npm: build"
       }
     ]
   }
   ```

#### Using the Debugger

1. **Set breakpoints** in TypeScript source files
2. **Select debug configuration** from dropdown
3. **Press F5** to start debugging
4. **Use debug console** for evaluation

#### Debugging Tips

- Set breakpoints in both CLI handlers and core logic
- Use conditional breakpoints for specific cases
- Watch expressions for variable tracking
- Step through async code with "Step Over" (F10)

### Command Line Debugging

#### Node.js Inspector

```bash
# Debug phantom command
node --inspect-brk dist/bin/phantom.js create test

# Debug with Chrome DevTools
# Open chrome://inspect in Chrome
# Click "inspect" on the phantom process
```

#### Environment Variables

```bash
# Enable debug output
DEBUG=1 phantom create test-branch

# Node.js debugging flags
NODE_OPTIONS="--trace-warnings" phantom list
NODE_OPTIONS="--trace-uncaught" phantom exec test npm run
```

### Console Debugging

#### Strategic Logging

```typescript
// Temporary debug logging
export async function createWorktree(name: string): Promise<Result<string>> {
  console.log("[DEBUG] Creating worktree:", { name });
  
  const validation = validateWorktreeName(name);
  console.log("[DEBUG] Validation result:", validation);
  
  if (!validation.ok) {
    console.log("[DEBUG] Validation failed:", validation.error);
    return validation;
  }
  
  // Rest of implementation
}
```

#### Debug Utility

Create a debug utility for conditional logging:

```typescript
// src/core/debug.ts
const DEBUG = process.env.DEBUG === "1";

export function debug(category: string, ...args: any[]) {
  if (DEBUG) {
    console.log(`[${category}]`, ...args);
  }
}

// Usage
import { debug } from "../debug.js";

export async function createWorktree(name: string) {
  debug("worktree", "Creating:", name);
  // ...
}
```

## Testing Debugging

### Debugging Failing Tests

#### Run Single Test

```bash
# Run specific test file
pnpm test src/core/worktree/create.test.ts

# Run test matching pattern
pnpm test -- --test-name-pattern="validates name"

# Verbose output
pnpm test -- --test-reporter=spec
```

#### Test Timeout Issues

```typescript
test("slow operation", async (t) => {
  // Increase timeout for debugging
  t.timeout(30000); // 30 seconds
  
  // Add debug output
  console.log("Starting slow operation");
  const result = await slowOperation();
  console.log("Result:", result);
  
  assert.ok(result.ok);
});
```

#### Mock Debugging

```typescript
test("debug mock behavior", async (t) => {
  const mockExec = t.mock.fn((args: string[]) => {
    console.log("Mock called with:", args);
    return Promise.resolve(Result.ok("mocked"));
  });
  
  t.mock.method(gitExecutor, "exec", mockExec);
  
  await someOperation();
  
  console.log("Mock call count:", mockExec.mock.calls.length);
  console.log("Mock calls:", mockExec.mock.calls);
});
```

## Production Debugging

### Error Diagnosis

#### Verbose Error Output

```typescript
// Enhanced error handling for debugging
export function handleError(error: unknown): never {
  if (process.env.DEBUG) {
    console.error("Full error object:", error);
    if (error instanceof Error) {
      console.error("Stack trace:", error.stack);
    }
  }
  
  // Normal error handling
  const message = error instanceof Error ? error.message : String(error);
  output.error(message);
  process.exit(1);
}
```

#### Git Command Debugging

```typescript
// Add git command logging
export class GitExecutor {
  async exec(args: string[]): Promise<Result<string>> {
    if (process.env.DEBUG_GIT) {
      console.log("Git command:", "git", args.join(" "));
    }
    
    try {
      const { stdout, stderr } = await execFile("git", args);
      
      if (process.env.DEBUG_GIT) {
        console.log("Git stdout:", stdout);
        console.log("Git stderr:", stderr);
      }
      
      return Result.ok(stdout.trim());
    } catch (error) {
      if (process.env.DEBUG_GIT) {
        console.error("Git error:", error);
      }
      return Result.err(error as Error);
    }
  }
}
```

### User Debugging

Help users debug issues:

```bash
# Check phantom version
phantom version

# Verify git setup
git --version
git worktree list

# Check phantom worktrees
ls -la .git/phantom/worktrees/

# Verbose git operations
GIT_TRACE=1 phantom create test-branch

# Debug specific phantom
phantom where test-branch
cd $(phantom where test-branch)
git status
```

## Common Issues and Solutions

### Issue: "Worktree not found"

```typescript
// Add debugging to where.ts
export async function whereWorktree(name: string): Promise<Result<string>> {
  debug("where", "Looking for worktree:", name);
  
  const listResult = await listWorktrees();
  debug("where", "Available worktrees:", listResult);
  
  if (!listResult.ok) {
    debug("where", "Failed to list worktrees:", listResult.error);
    return listResult;
  }
  
  const worktree = listResult.value.find(w => w.name === name);
  debug("where", "Found worktree:", worktree);
  
  if (!worktree) {
    return Result.err(new Error(`Worktree '${name}' not found`));
  }
  
  return Result.ok(worktree.path);
}
```

### Issue: "Git command failed"

```bash
# Debug git execution
DEBUG_GIT=1 phantom create test-branch

# Check git configuration
git config --list
git config core.worktree

# Verify repository state
git status
git rev-parse --git-dir
```

### Issue: "Permission denied"

```typescript
// Enhanced error messages for permissions
if (error.code === "EACCES") {
  return Result.err(new Error(
    `Permission denied accessing ${path}. ` +
    `Check file permissions and try again.`
  ));
}
```

## Performance Debugging

### Timing Operations

```typescript
// Simple performance measurement
export async function timedOperation<T>(
  name: string,
  operation: () => Promise<T>
): Promise<T> {
  const start = performance.now();
  try {
    const result = await operation();
    const duration = performance.now() - start;
    debug("perf", `${name} took ${duration.toFixed(2)}ms`);
    return result;
  } catch (error) {
    const duration = performance.now() - start;
    debug("perf", `${name} failed after ${duration.toFixed(2)}ms`);
    throw error;
  }
}

// Usage
const result = await timedOperation("createWorktree", () =>
  createWorktree("test-branch")
);
```

### Memory Profiling

```bash
# Run with memory profiling
node --inspect dist/bin/phantom.js list

# Generate heap snapshot
# In Chrome DevTools: Memory -> Take Heap Snapshot
```

## Debugging Tools

### Built-in Node.js Tools

```bash
# Trace warnings
node --trace-warnings dist/bin/phantom.js

# Trace deprecations
node --trace-deprecation dist/bin/phantom.js

# Async stack traces
node --async-stack-traces dist/bin/phantom.js
```

### Third-party Tools

For complex debugging scenarios:

```bash
# Install debug utility (dev only)
pnpm add -D debug

# Use in code
import createDebug from "debug";
const debug = createDebug("phantom:worktree");

debug("Creating worktree %s", name);
```

## Test Debugging Strategies

### Isolating Test Failures

```typescript
// Skip other tests to focus
test.only("specific failing test", async () => {
  // Test implementation
});

// Or skip problematic tests temporarily
test.skip("flaky test", async () => {
  // Test implementation
});
```

### Mock State Inspection

```typescript
// Inspect mock state during test
test("verify mock behavior", async (t) => {
  const mockGit = {
    calls: [] as string[][],
    exec: async (args: string[]) => {
      mockGit.calls.push(args);
      console.log("Git mock called:", args);
      return Result.ok("success");
    }
  };
  
  mock.module("../git/executor", {
    gitExecutor: mockGit
  });
  
  await someOperation();
  
  console.log("All git calls:", mockGit.calls);
  assert.equal(mockGit.calls.length, 2);
});
```

## Debug Output Formatting

### Structured Debug Output

```typescript
// Pretty print complex objects
function debugObject(label: string, obj: unknown) {
  if (process.env.DEBUG) {
    console.log(`[${label}]`, JSON.stringify(obj, null, 2));
  }
}

// Color-coded debug output
const colors = {
  reset: "\x1b[0m",
  red: "\x1b[31m",
  green: "\x1b[32m",
  yellow: "\x1b[33m",
  blue: "\x1b[34m"
};

function debugColored(category: string, level: "info" | "warn" | "error", message: string) {
  if (!process.env.DEBUG) return;
  
  const color = level === "error" ? colors.red 
    : level === "warn" ? colors.yellow 
    : colors.blue;
    
  console.log(`${color}[${category}]${colors.reset} ${message}`);
}
```

## Production Error Reporting

### Enhanced Error Context

```typescript
// Capture more context for errors
export class PhantomError extends Error {
  constructor(
    message: string,
    public code: string,
    public context?: Record<string, unknown>
  ) {
    super(message);
    this.name = "PhantomError";
  }
  
  toDebugString(): string {
    return JSON.stringify({
      name: this.name,
      message: this.message,
      code: this.code,
      context: this.context,
      stack: this.stack
    }, null, 2);
  }
}

// Usage
throw new PhantomError(
  "Failed to create worktree",
  "WORKTREE_CREATE_FAILED",
  { name, path: attemptedPath, gitError: error.message }
);
```

## Summary

Effective debugging involves:
- **Right tools**: VS Code debugger, Node.js inspector
- **Strategic logging**: Debug utilities, conditional output
- **Test isolation**: Focus on failing tests
- **Error context**: Capture relevant information
- **Performance tracking**: Measure slow operations

Remember to remove debug code before committing:
```bash
# Check for debug code
grep -r "console.log" src/
grep -r "debugger" src/
```