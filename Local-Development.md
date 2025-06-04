# Local Development

This guide covers everything you need to develop Phantom locally, including setup, workflow, and common tasks.

## Prerequisites

Before starting local development, ensure you have:

1. **Node.js v22+** installed
2. **Git v2.15+** installed
3. **pnpm v9+** installed
4. **VS Code** or your preferred editor

See [Development Setup](https://github.com/aku11i/phantom/wiki/Development-Setup) for detailed installation instructions.

## Getting Started

### 1. Fork and Clone

```bash
# Fork the repository on GitHub first, then:
git clone https://github.com/YOUR_USERNAME/phantom.git
cd phantom
```

### 2. Install Dependencies

```bash
pnpm install
```

### 3. Build the Project

```bash
pnpm build
```

### 4. Link for Testing

To test your local changes globally:

```bash
pnpm link --global
```

Now `phantom` commands will use your development version.

## Development Workflow

### Standard Development Cycle

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature
   ```

2. **Make changes**
   - Edit source files in `src/`
   - Add tests for new functionality
   - Update documentation if needed

3. **Run checks**
   ```bash
   pnpm ready  # Runs lint, typecheck, and tests
   ```

4. **Test manually**
   ```bash
   # If linked globally
   phantom create test-feature
   
   # Or run directly
   node dist/bin/phantom.js create test-feature
   ```

5. **Commit changes**
   ```bash
   git add .
   git commit -m "feat: add new feature"
   ```

### Using Phantom for Phantom Development

You can use Phantom itself for development:

```bash
# Install phantom globally first
npm install -g @aku11i/phantom

# Create a phantom for your feature
phantom create feature/new-command

# Work in the phantom
phantom shell feature/new-command

# Run tests in the phantom
phantom exec feature/new-command pnpm test
```

## Development Commands

### Essential Scripts

```bash
# Type checking
pnpm typecheck

# Linting
pnpm lint

# Run all tests
pnpm test

# Run specific test
pnpm test src/core/worktree/create.test.ts

# Build the project
pnpm build

# Run all checks (before committing)
pnpm ready
```

### Watch Mode Development

For continuous development, run tests in watch mode:

```bash
# Terminal 1: Watch tests
pnpm test -- --watch

# Terminal 2: Watch TypeScript
pnpm typecheck -- --watch

# Terminal 3: Make changes and test
pnpm build && node dist/bin/phantom.js [command]
```

## Project Structure

Understanding the codebase structure:

```
phantom/
├── src/
│   ├── bin/          # Entry points
│   │   └── phantom.ts
│   ├── cli/          # CLI layer
│   │   ├── handlers/ # Command implementations
│   │   ├── output.ts # Console formatting
│   │   └── errors.ts # Error handling
│   └── core/         # Business logic
│       ├── worktree/ # Worktree operations
│       ├── process/  # Process management
│       ├── git/      # Git integration
│       └── types/    # Type definitions
├── dist/             # Built output (git ignored)
├── package.json      # Package configuration
├── tsconfig.json     # TypeScript config
└── biome.json       # Linter/formatter config
```

## Adding New Features

### 1. Adding a New Command

To add a new command like `phantom status`:

1. **Create handler file**
   ```typescript
   // src/cli/handlers/status.ts
   import { output } from "../output.js";
   import { handleError } from "../errors.js";
   import { getWorktreeStatus } from "../../core/worktree/status.js";
   
   export async function execute(args: { name: string }) {
     const result = await getWorktreeStatus(args.name);
     
     if (!result.ok) {
       handleError(result.error);
     }
     
     output.info(`Status: ${result.value}`);
   }
   ```

2. **Create core logic**
   ```typescript
   // src/core/worktree/status.ts
   import { Result } from "../types/result.js";
   import { gitExecutor } from "../git/executor.js";
   import { whereWorktree } from "./where.js";
   
   export async function getWorktreeStatus(
     name: string
   ): Promise<Result<string>> {
     const pathResult = await whereWorktree(name);
     if (!pathResult.ok) return pathResult;
     
     // Implementation
     return Result.ok("clean");
   }
   ```

3. **Add to CLI router**
   ```typescript
   // src/bin/phantom.ts
   program
     .command("status <name>")
     .description("Get worktree status")
     .action(async (name) => {
       const { execute } = await import("../cli/handlers/status.js");
       await execute({ name });
     });
   ```

4. **Add tests**
   ```typescript
   // src/cli/handlers/status.test.ts
   test("status shows clean worktree", async () => {
     // Test implementation
   });
   ```

### 2. Modifying Existing Commands

1. **Locate the handler**: Find in `src/cli/handlers/`
2. **Trace to core logic**: Follow imports to `src/core/`
3. **Update tests**: Modify corresponding `.test.ts` files
4. **Run checks**: Ensure `pnpm ready` passes

## Testing Your Changes

### Manual Testing

Create a test script for complex scenarios:

```bash
#!/bin/bash
# test-phantom.sh

# Setup
phantom create test-1
phantom create test-2

# Test your feature
phantom your-new-command test-1

# Cleanup
phantom delete test-1 --force
phantom delete test-2 --force
```

### Automated Testing

Write comprehensive tests:

```typescript
// Unit test
test("new feature works correctly", async () => {
  const result = await newFeature("input");
  assert.ok(result.ok);
  assert.equal(result.value, "expected");
});

// Integration test
test("new command integrates properly", async (t) => {
  // Mock external dependencies
  mock.module("../../core/git/executor", {
    gitExecutor: mockGitExecutor
  });
  
  // Test command execution
  await execute({ name: "test" });
  
  // Verify behavior
  assert.ok(mockOutput.success.called);
});
```

## Debugging

### VS Code Debugging

1. **Create launch configuration**:
   ```json
   // .vscode/launch.json
   {
     "version": "0.2.0",
     "configurations": [
       {
         "type": "node",
         "request": "launch",
         "name": "Debug Phantom",
         "program": "${workspaceFolder}/dist/bin/phantom.js",
         "args": ["create", "test-debug"],
         "outFiles": ["${workspaceFolder}/dist/**/*.js"],
         "sourceMaps": true,
         "preLaunchTask": "npm: build"
       }
     ]
   }
   ```

2. **Set breakpoints** in TypeScript source files
3. **Press F5** to start debugging

### Console Debugging

Add debug output:

```typescript
// Temporary debugging
console.log("Debug:", { name, options });

// Or use conditional debugging
if (process.env.DEBUG) {
  console.log("Git args:", args);
}
```

Run with debug flag:
```bash
DEBUG=1 phantom create test-feature
```

### Common Issues

1. **Module not found errors**
   - Ensure you've run `pnpm build`
   - Check import paths (use `.js` extension)

2. **Type errors**
   - Run `pnpm typecheck` for detailed errors
   - Check `tsconfig.json` settings

3. **Test failures**
   - Run single test for isolation
   - Check mock implementations
   - Verify async/await usage

## Code Style

### Formatting

Phantom uses Biome for consistent formatting:

```bash
# Format all files
pnpm lint

# Check formatting without fixing
pnpm lint --check
```

### Style Guidelines

1. **Use tabs** for indentation
2. **Use single quotes** for strings
3. **Add trailing commas** in multiline arrays/objects
4. **Keep lines under 120 characters**
5. **Use explicit return types** for public functions

Example:
```typescript
export async function createWorktree(
	name: string,
	options?: CreateOptions,
): Promise<Result<string>> {
	// Implementation
}
```

### Git Commit Messages

Follow conventional commits:

```
feat: add status command
fix: handle spaces in worktree names
docs: update installation guide
test: add tests for error cases
refactor: extract validation logic
chore: update dependencies
```

## Performance Considerations

### Measuring Performance

```typescript
// Simple timing
console.time("operation");
const result = await expensiveOperation();
console.timeEnd("operation");

// Or use performance API
const start = performance.now();
const result = await operation();
const duration = performance.now() - start;
console.log(`Operation took ${duration}ms`);
```

### Optimization Tips

1. **Minimize Git calls**: Batch operations when possible
2. **Avoid sync operations**: Use async/await throughout
3. **Stream large outputs**: Don't buffer entire outputs
4. **Cache when appropriate**: But prefer fresh data

## Documentation

When adding features, update:

1. **README.md**: If adding user-facing features
2. **Wiki pages**: For detailed documentation
3. **JSDoc comments**: For public APIs
4. **Test descriptions**: Clear test names

Example JSDoc:
```typescript
/**
 * Creates a new phantom worktree with a matching branch.
 * 
 * @param name - The name for the worktree and branch
 * @param options - Optional creation options
 * @returns Result containing the worktree path or error
 * 
 * @example
 * const result = await createWorktree("feature/new");
 * if (result.ok) {
 *   console.log("Created at:", result.value);
 * }
 */
export async function createWorktree(
  name: string,
  options?: CreateOptions
): Promise<Result<string>> {
  // Implementation
}
```

## Submitting Changes

### Before Submitting

1. **Run all checks**:
   ```bash
   pnpm ready
   ```

2. **Test edge cases manually**:
   - Empty inputs
   - Invalid characters
   - Concurrent operations
   - Error scenarios

3. **Update documentation**:
   - Add/update relevant wiki pages
   - Update README if needed
   - Add inline comments for complex logic

### Creating a Pull Request

1. **Push your branch**:
   ```bash
   git push origin feature/your-feature
   ```

2. **Create PR on GitHub** with:
   - Clear title following conventional commits
   - Description of changes
   - Link to related issues
   - Test instructions

3. **PR template example**:
   ```markdown
   ## Description
   Adds a new `status` command to show worktree status.
   
   ## Changes
   - Add status command handler
   - Implement core status logic
   - Add comprehensive tests
   
   ## Testing
   1. Run `phantom create test-status`
   2. Make changes in the worktree
   3. Run `phantom status test-status`
   4. Verify output shows correct status
   
   Fixes #123
   ```

## Troubleshooting

### Common Development Issues

1. **Build errors**
   ```bash
   # Clean and rebuild
   rm -rf dist
   pnpm build
   ```

2. **Link not working**
   ```bash
   # Unlink and relink
   pnpm unlink --global
   pnpm link --global
   ```

3. **Test timeouts**
   ```typescript
   // Increase timeout for slow operations
   test("slow operation", async (t) => {
     t.timeout(5000); // 5 seconds
     await slowOperation();
   });
   ```

## Resources

- [Architecture Overview](https://github.com/aku11i/phantom/wiki/Architecture-Overview)
- [Module Structure](https://github.com/aku11i/phantom/wiki/Module-Structure)
- [Testing Strategy](https://github.com/aku11i/phantom/wiki/Testing-Strategy)
- [Code Styles](https://github.com/aku11i/phantom/wiki/Code-Styles)

## Summary

Successful local development involves:
- Understanding the architecture
- Following established patterns
- Writing comprehensive tests
- Maintaining code quality
- Documenting changes

The development workflow is designed to be simple and efficient, allowing you to focus on building features rather than fighting tooling.