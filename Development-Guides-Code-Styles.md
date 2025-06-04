# Code Styles

This document defines the coding conventions and style guidelines for the Phantom project. Following these guidelines ensures consistency across the codebase and makes the code easier to read and maintain.

## Overview

Phantom uses:
- **TypeScript** with strict mode enabled
- **Biome** for linting and formatting
- **Conventional Commits** for git messages
- **ESM** (ES Modules) throughout

## Formatting Rules

### Biome Configuration

Phantom uses Biome for consistent formatting. The configuration is in [biome.json](https://github.com/aku11i/phantom/blob/main/biome.json):

```json
{
  "formatter": {
    "enabled": true,
    "formatWithErrors": false,
    "indentStyle": "tab",
    "indentWidth": 2,
    "lineEnding": "lf",
    "lineWidth": 120,
    "attributePosition": "auto"
  },
  "javascript": {
    "formatter": {
      "quoteStyle": "single",
      "trailingCommas": "all",
      "semicolons": "always",
      "arrowParentheses": "always",
      "bracketSpacing": true,
      "quoteProperties": "asNeeded"
    }
  }
}
```

### Key Formatting Rules

1. **Indentation**: Use tabs (not spaces)
2. **Line width**: Maximum 120 characters
3. **Quotes**: Single quotes for strings
4. **Semicolons**: Always use semicolons
5. **Trailing commas**: Use in multiline arrays/objects
6. **Line endings**: LF (Unix-style)

### Running the Formatter

```bash
# Format all files
pnpm lint

# Check formatting without fixing
pnpm lint --check
```

## TypeScript Guidelines

### Compiler Settings

From [tsconfig.json](https://github.com/aku11i/phantom/blob/main/tsconfig.json):

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "allowJs": false,
    "noEmit": false,
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true
  }
}
```

### Type Annotations

1. **Explicit return types** for public functions:
   ```typescript
   // Good
   export function validateName(name: string): Result<string> {
     // ...
   }
   
   // Avoid (for public APIs)
   export function validateName(name: string) {
     // ...
   }
   ```

2. **Type inference** for local variables:
   ```typescript
   // Good
   const result = await someOperation();
   
   // Unnecessary
   const result: Result<string> = await someOperation();
   ```

3. **Interface over type** for object shapes:
   ```typescript
   // Preferred
   interface User {
     id: string;
     name: string;
   }
   
   // Use type for unions/intersections
   type Result<T> = Ok<T> | Err;
   ```

### Import/Export Style

1. **Use named exports**:
   ```typescript
   // Good
   export function createWorktree() {}
   export function deleteWorktree() {}
   
   // Avoid default exports
   export default function() {}
   ```

2. **Import with .js extension**:
   ```typescript
   // Correct (for ESM)
   import { Result } from "../types/result.js";
   
   // Wrong
   import { Result } from "../types/result";
   ```

3. **Group imports**:
   ```typescript
   // Node.js built-ins first
   import { spawn } from "node:child_process";
   import { readFile } from "node:fs/promises";
   
   // External dependencies (if any)
   import { Command } from "commander";
   
   // Internal imports
   import { Result } from "../types/result.js";
   import { gitExecutor } from "../git/executor.js";
   ```

## Naming Conventions

### Files and Directories

1. **Use kebab-case** for files:
   ```
   ✓ create-worktree.ts
   ✓ git-executor.ts
   ✗ createWorktree.ts
   ✗ GitExecutor.ts
   ```

2. **Test files** use `.test.ts` suffix:
   ```
   ✓ create.test.ts
   ✗ create-test.ts
   ✗ test-create.ts
   ```

### Variables and Functions

1. **camelCase** for variables and functions:
   ```typescript
   const worktreeName = "feature";
   function createWorktree() {}
   ```

2. **PascalCase** for classes and types:
   ```typescript
   class GitExecutor {}
   interface WorktreeOptions {}
   type Result<T> = Ok<T> | Err;
   ```

3. **UPPER_SNAKE_CASE** for constants:
   ```typescript
   const MAX_PATH_LENGTH = 255;
   const DEFAULT_SHELL = "/bin/bash";
   ```

### Descriptive Names

```typescript
// Good: Clear and descriptive
function validateWorktreeName(name: string): Result<string> {}
function sanitizeBranchName(branch: string): string {}

// Poor: Unclear abbreviations
function validate(n: string): Result<string> {}
function clean(b: string): string {}
```

## Code Organization

### Module Structure

1. **Single responsibility** per file
2. **Related functions** grouped together
3. **Clear exports** at appropriate level

Example structure:
```typescript
// src/core/worktree/create.ts

// Imports
import { Result } from "../types/result.js";
import { validateWorktreeName } from "./validate.js";

// Types (if module-specific)
interface CreateOptions {
  branch?: string;
}

// Main export
export async function createWorktree(
  name: string,
  options?: CreateOptions,
): Promise<Result<string>> {
  // Implementation
}

// Helper functions (not exported)
function generatePath(name: string): string {
  // ...
}
```

### Function Guidelines

1. **Small functions** with single purpose:
   ```typescript
   // Good: Single responsibility
   function isValidBranchName(name: string): boolean {
     return /^[a-zA-Z0-9/_-]+$/.test(name);
   }
   
   function createBranch(name: string): Promise<Result<void>> {
     return gitExecutor.exec(["checkout", "-b", name]);
   }
   ```

2. **Early returns** for clarity:
   ```typescript
   // Good
   function process(input: string): Result<string> {
     if (!input) {
       return Result.err(new Error("Empty input"));
     }
     
     if (!isValid(input)) {
       return Result.err(new Error("Invalid input"));
     }
     
     return Result.ok(transform(input));
   }
   ```

3. **Async/await** over promises:
   ```typescript
   // Good
   async function fetchData(): Promise<Result<Data>> {
     try {
       const response = await fetch(url);
       const data = await response.json();
       return Result.ok(data);
     } catch (error) {
       return Result.err(error);
     }
   }
   
   // Avoid
   function fetchData(): Promise<Result<Data>> {
     return fetch(url)
       .then(response => response.json())
       .then(data => Result.ok(data))
       .catch(error => Result.err(error));
   }
   ```

## Error Handling

### Result Type Pattern

Always use Result<T, E> for operations that can fail:

```typescript
// Good: Explicit error handling
export async function createWorktree(
  name: string
): Promise<Result<string>> {
  const validation = validateWorktreeName(name);
  if (!validation.ok) {
    return validation;
  }
  
  const gitResult = await gitExecutor.exec(["worktree", "add"]);
  if (!gitResult.ok) {
    return gitResult;
  }
  
  return Result.ok(worktreePath);
}

// Avoid: Throwing exceptions
export async function createWorktree(name: string): Promise<string> {
  if (!isValid(name)) {
    throw new Error("Invalid name");
  }
  // ...
}
```

### Error Messages

1. **User-friendly** messages:
   ```typescript
   // Good
   return Result.err(new Error(
     `Worktree '${name}' already exists. Use a different name or delete the existing worktree.`
   ));
   
   // Poor
   return Result.err(new Error("EEXIST"));
   ```

2. **Include context**:
   ```typescript
   // Good
   return Result.err(new Error(
     `Failed to create branch '${branchName}': ${gitError.message}`
   ));
   ```

## Comments and Documentation

### When to Comment

1. **Why, not what**:
   ```typescript
   // Good: Explains why
   // Git requires branch names to not start with a dot
   // as they're considered hidden refs
   if (name.startsWith('.')) {
     return Result.err(new Error("Branch names cannot start with '.'"));
   }
   
   // Poor: Explains what (obvious from code)
   // Check if name starts with dot
   if (name.startsWith('.')) {
   ```

2. **Complex algorithms**:
   ```typescript
   // Convert branch name to filesystem-safe directory name
   // by replacing path separators with dashes
   function sanitizeBranchName(branch: string): string {
     return branch
       .replace(/\//g, '-')  // feature/new -> feature-new
       .replace(/^\./, '');  // .hidden -> hidden
   }
   ```

### JSDoc for Public APIs

```typescript
/**
 * Creates a new phantom worktree with a matching Git branch.
 * 
 * @param name - The name for both the worktree and branch
 * @param options - Optional creation options
 * @returns A Result containing the absolute path to the created worktree,
 *          or an error if creation failed
 * 
 * @example
 * const result = await createWorktree("feature/new-api");
 * if (result.ok) {
 *   console.log("Created at:", result.value);
 * }
 */
export async function createWorktree(
  name: string,
  options?: CreateOptions,
): Promise<Result<string>> {
  // Implementation
}
```

## Testing Style

### Test Organization

```typescript
import { test, describe } from "node:test";
import assert from "node:assert/strict";

describe("validateWorktreeName", () => {
  test("accepts valid names", () => {
    const result = validateWorktreeName("feature-123");
    assert.ok(result.ok);
  });
  
  test("rejects empty names", () => {
    const result = validateWorktreeName("");
    assert.ok(!result.ok);
    assert.match(result.error.message, /empty/);
  });
  
  describe("special characters", () => {
    test("rejects names with slashes", () => {
      const result = validateWorktreeName("feature/new");
      assert.ok(!result.ok);
    });
    
    test("rejects names starting with dot", () => {
      const result = validateWorktreeName(".hidden");
      assert.ok(!result.ok);
    });
  });
});
```

### Test Naming

```typescript
// Good: Descriptive test names
test("creates worktree in phantom directory", async () => {});
test("returns error when branch already exists", async () => {});
test("sanitizes branch names for filesystem compatibility", () => {});

// Poor: Vague test names
test("works", () => {});
test("error case", () => {});
test("test create", () => {});
```

## Git Commit Style

### Conventional Commits

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Test additions or corrections
- `build`: Build system changes
- `ci`: CI/CD changes
- `chore`: Other changes (dependencies, etc.)

### Examples

```bash
# Feature
feat: add status command to show worktree state

# Bug fix
fix: handle spaces in worktree names correctly

# Documentation
docs: add examples for shell integration

# Refactoring
refactor: extract validation logic to separate module

# With scope
feat(cli): add --json output format option

# Breaking change
feat!: change default worktree location to .git/phantom

BREAKING CHANGE: Worktrees are now stored in .git/phantom
instead of .git/worktrees/phantom
```

## Code Review Checklist

When reviewing code, check for:

1. **Functionality**
   - [ ] Code works as intended
   - [ ] Edge cases handled
   - [ ] Error cases handled with Result types

2. **Style**
   - [ ] Follows formatting rules (run `pnpm lint`)
   - [ ] Consistent naming conventions
   - [ ] Clear variable/function names

3. **Architecture**
   - [ ] Single responsibility principle
   - [ ] Proper layer separation (CLI vs Core)
   - [ ] No circular dependencies

4. **Testing**
   - [ ] Tests added for new functionality
   - [ ] Tests cover error cases
   - [ ] Tests are clear and focused

5. **Documentation**
   - [ ] Public APIs have JSDoc comments
   - [ ] Complex logic is explained
   - [ ] README updated if needed

## Tools and IDE Setup

### VS Code Settings

Recommended settings for `.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "biomejs.biome",
  "editor.codeActionsOnSave": {
    "quickfix.biome": "explicit"
  },
  "editor.rulers": [120],
  "typescript.preferences.importModuleSpecifierEnding": "js",
  "typescript.preferences.quoteStyle": "single"
}
```

### Pre-commit Checks

Run before committing:

```bash
# Single command to run all checks
pnpm ready

# Or individually:
pnpm lint      # Format and lint
pnpm typecheck # Type checking
pnpm test      # Run tests
```

## Anti-Patterns to Avoid

1. **Avoid any type**:
   ```typescript
   // Bad
   function process(data: any): any {}
   
   // Good
   function process(data: unknown): Result<ProcessedData> {}
   ```

2. **Avoid nested ternaries**:
   ```typescript
   // Bad
   const result = a ? b ? c : d : e;
   
   // Good
   if (a) {
     return b ? c : d;
   }
   return e;
   ```

3. **Avoid magic numbers/strings**:
   ```typescript
   // Bad
   if (path.length > 255) {}
   
   // Good
   const MAX_PATH_LENGTH = 255;
   if (path.length > MAX_PATH_LENGTH) {}
   ```

4. **Avoid premature optimization**:
   ```typescript
   // Focus on clarity first
   const names = worktrees
     .filter(w => w.active)
     .map(w => w.name);
   
   // Optimize only if proven necessary
   ```

## Summary

Consistent code style is achieved through:
- **Automated formatting** with Biome
- **Type safety** with TypeScript strict mode
- **Clear conventions** for naming and organization
- **Result types** for error handling
- **Comprehensive testing** with clear test names

Following these guidelines ensures that Phantom's codebase remains clean, maintainable, and welcoming to contributors.