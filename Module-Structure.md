# Module Structure

This document provides a detailed overview of Phantom's code organization and the responsibilities of each module.

## Directory Structure Overview

```
phantom/
├── src/
│   ├── bin/              # Executable entry points
│   ├── cli/              # CLI layer (user interaction)
│   └── core/             # Business logic layer
├── build.ts              # Build script
├── package.json          # Package configuration
├── tsconfig.json         # TypeScript configuration
└── biome.json           # Code formatting/linting
```

## Module Dependency Graph

```mermaid
graph TD
    bin[bin/phantom.ts] --> cli[cli/handlers]
    cli --> output[cli/output.ts]
    cli --> errors[cli/errors.ts]
    cli --> core_worktree[core/worktree]
    cli --> core_process[core/process]
    core_worktree --> core_git[core/git]
    core_worktree --> core_paths[core/paths.ts]
    core_worktree --> core_validate[core/worktree/validate.ts]
    core_process --> core_paths
    core_git --> git_libs[core/git/libs]
    all[All Modules] --> types[core/types]
```

## Detailed Module Documentation

### Entry Points (`src/bin/`)

#### `phantom.ts`
- **Purpose**: Main CLI entry point
- **Responsibilities**:
  - Parse command-line arguments
  - Route to appropriate command handler
  - Handle top-level errors
  - Display version information
- **Dependencies**: Commander.js, CLI handlers
- **Source**: [src/bin/phantom.ts](https://github.com/aku11i/phantom/blob/main/src/bin/phantom.ts)

### CLI Layer (`src/cli/`)

#### `output.ts`
- **Purpose**: Centralized console output formatting
- **Exports**:
  ```typescript
  export const output = {
    success(message: string): void
    error(message: string): void
    info(message: string): void
    list(items: Array<{ name: string; path: string; current?: boolean }>): void
  }
  ```
- **Features**:
  - Consistent formatting
  - Color support (when available)
  - List formatting with markers
- **Source**: [src/cli/output.ts](https://github.com/aku11i/phantom/blob/main/src/cli/output.ts)

#### `errors.ts`
- **Purpose**: CLI error handling and exit codes
- **Exports**:
  ```typescript
  export function handleError(error: unknown): never
  export const ExitCodes = {
    SUCCESS: 0,
    GENERAL_ERROR: 1,
    INVALID_ARGUMENTS: 2,
    GIT_ERROR: 3,
    FILE_SYSTEM_ERROR: 4,
    VALIDATION_ERROR: 5
  }
  ```
- **Source**: [src/cli/errors.ts](https://github.com/aku11i/phantom/blob/main/src/cli/errors.ts)

### Command Handlers (`src/cli/handlers/`)

Each handler follows a consistent pattern:
1. Parse and validate arguments
2. Call core business logic
3. Format output for user
4. Handle errors appropriately

#### `create.ts`
- **Command**: `phantom create <name> [options]`
- **Purpose**: Create new worktree and branch
- **Options**:
  - `--shell`: Open shell after creation
  - `--exec <cmd>`: Execute command after creation
- **Core Dependencies**: `core/worktree/create.ts`
- **Source**: [src/cli/handlers/create.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/create.ts)

#### `attach.ts`
- **Command**: `phantom attach <branch> [options]`
- **Purpose**: Attach to existing branch as worktree
- **Options**: Same as create
- **Core Dependencies**: `core/worktree/attach.ts`
- **Source**: [src/cli/handlers/attach.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/attach.ts)

#### `list.ts`
- **Command**: `phantom list`
- **Purpose**: List all active worktrees
- **Output Format**: Name → Path (with current marker)
- **Core Dependencies**: `core/worktree/list.ts`
- **Source**: [src/cli/handlers/list.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/list.ts)

#### `where.ts`
- **Command**: `phantom where <name>`
- **Purpose**: Get absolute path to worktree
- **Use Case**: Shell integration, scripting
- **Core Dependencies**: `core/worktree/where.ts`
- **Source**: [src/cli/handlers/where.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/where.ts)

#### `delete.ts`
- **Command**: `phantom delete <name> [options]`
- **Purpose**: Remove worktree and optionally branch
- **Options**:
  - `--force`: Force deletion with uncommitted changes
- **Core Dependencies**: `core/worktree/delete.ts`
- **Source**: [src/cli/handlers/delete.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/delete.ts)

#### `exec.ts`
- **Command**: `phantom exec <name> <command> [args...]`
- **Purpose**: Execute command in worktree context
- **Features**: Inherits stdio, sets working directory
- **Core Dependencies**: `core/process/exec.ts`
- **Source**: [src/cli/handlers/exec.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/exec.ts)

#### `shell.ts`
- **Command**: `phantom shell <name>`
- **Purpose**: Open interactive shell in worktree
- **Features**: Sets environment variables
- **Core Dependencies**: `core/process/shell.ts`
- **Source**: [src/cli/handlers/shell.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/shell.ts)

#### `version.ts`
- **Command**: `phantom version`
- **Purpose**: Display version information
- **Core Dependencies**: `core/version.ts`
- **Source**: [src/cli/handlers/version.ts](https://github.com/aku11i/phantom/blob/main/src/cli/handlers/version.ts)

### Core Business Logic (`src/core/`)

#### Path Management (`paths.ts`)
- **Purpose**: Centralized path resolution
- **Exports**:
  ```typescript
  export const paths = {
    gitRoot(): Result<string>
    phantomDir(): Result<string>
    worktreeDir(name: string): Result<string>
    worktreePath(name: string): Result<string>
  }
  ```
- **Features**:
  - Safe path construction
  - Platform independence
  - Validation included
- **Source**: [src/core/paths.ts](https://github.com/aku11i/phantom/blob/main/src/core/paths.ts)

#### Version Information (`version.ts`)
- **Purpose**: Package version access
- **Implementation**: Reads from package.json
- **Source**: [src/core/version.ts](https://github.com/aku11i/phantom/blob/main/src/core/version.ts)

### Worktree Operations (`src/core/worktree/`)

#### `create.ts`
- **Purpose**: Create new worktree with branch
- **Function**: `createWorktree(name: string): Promise<Result<string>>`
- **Process**:
  1. Validate name
  2. Create branch
  3. Add worktree
  4. Return path
- **Source**: [src/core/worktree/create.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/create.ts)

#### `attach.ts`
- **Purpose**: Attach to existing branch
- **Function**: `attachWorktree(branch: string): Promise<Result<string>>`
- **Process**:
  1. Check branch exists
  2. Generate safe name
  3. Add worktree
  4. Return path
- **Source**: [src/core/worktree/attach.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/attach.ts)

#### `list.ts`
- **Purpose**: List all worktrees
- **Function**: `listWorktrees(): Promise<Result<Worktree[]>>`
- **Data Structure**:
  ```typescript
  interface Worktree {
    name: string
    path: string
    branch: string
    current: boolean
  }
  ```
- **Source**: [src/core/worktree/list.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/list.ts)

#### `where.ts`
- **Purpose**: Get worktree path
- **Function**: `whereWorktree(name: string): Promise<Result<string>>`
- **Source**: [src/core/worktree/where.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/where.ts)

#### `delete.ts`
- **Purpose**: Remove worktree
- **Function**: `deleteWorktree(name: string, force?: boolean): Promise<Result<void>>`
- **Features**: Force flag for uncommitted changes
- **Source**: [src/core/worktree/delete.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/delete.ts)

#### `validate.ts`
- **Purpose**: Shared validation logic
- **Exports**:
  ```typescript
  export function validateWorktreeName(name: string): Result<string>
  export function sanitizeBranchName(branch: string): string
  ```
- **Rules**:
  - No empty names
  - No path separators
  - No leading dots
- **Source**: [src/core/worktree/validate.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/validate.ts)

### Process Management (`src/core/process/`)

#### `spawn.ts`
- **Purpose**: Shared process spawning logic
- **Function**: `spawnProcess(command: string, args: string[], options: SpawnOptions): Promise<Result<void>>`
- **Features**:
  - Error handling
  - Signal propagation
  - Exit code handling
- **Source**: [src/core/process/spawn.ts](https://github.com/aku11i/phantom/blob/main/src/core/process/spawn.ts)

#### `exec.ts`
- **Purpose**: Execute commands in worktree
- **Function**: `execInWorktree(name: string, command: string, args: string[]): Promise<Result<void>>`
- **Features**: Sets working directory
- **Source**: [src/core/process/exec.ts](https://github.com/aku11i/phantom/blob/main/src/core/process/exec.ts)

#### `shell.ts`
- **Purpose**: Spawn interactive shell
- **Function**: `spawnShell(name: string): Promise<Result<void>>`
- **Features**:
  - Sets PHANTOM environment variables
  - Uses user's preferred shell
  - Interactive mode
- **Source**: [src/core/process/shell.ts](https://github.com/aku11i/phantom/blob/main/src/core/process/shell.ts)

### Git Operations (`src/core/git/`)

#### `executor.ts`
- **Purpose**: Centralized Git command execution
- **Class**: `GitExecutor`
- **Methods**:
  ```typescript
  async exec(args: string[]): Promise<Result<string>>
  async execLines(args: string[]): Promise<Result<string[]>>
  ```
- **Features**:
  - Consistent error handling
  - Output parsing
  - Mockable for tests
- **Source**: [src/core/git/executor.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/executor.ts)

### Git Helper Libraries (`src/core/git/libs/`)

#### `add-worktree.ts`
- **Purpose**: Git worktree add wrapper
- **Function**: `addWorktree(path: string, branch: string): Promise<Result<void>>`
- **Source**: [src/core/git/libs/add-worktree.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/libs/add-worktree.ts)

#### `get-current-branch.ts`
- **Purpose**: Get current branch name
- **Function**: `getCurrentBranch(): Promise<Result<string>>`
- **Source**: [src/core/git/libs/get-current-branch.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/libs/get-current-branch.ts)

#### `get-git-root.ts`
- **Purpose**: Find Git repository root
- **Function**: `getGitRoot(): Promise<Result<string>>`
- **Source**: [src/core/git/libs/get-git-root.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/libs/get-git-root.ts)

#### `list-worktrees.ts`
- **Purpose**: Parse Git worktree list
- **Function**: `listGitWorktrees(): Promise<Result<GitWorktree[]>>`
- **Source**: [src/core/git/libs/list-worktrees.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/libs/list-worktrees.ts)

#### `branch-exists.ts`
- **Purpose**: Check if branch exists
- **Function**: `branchExists(branch: string): Promise<Result<boolean>>`
- **Source**: [src/core/git/libs/branch-exists.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/libs/branch-exists.ts)

### Type Definitions (`src/core/types/`)

#### `result.ts`
- **Purpose**: Result type for error handling
- **Type Definition**:
  ```typescript
  type Result<T, E = Error> = 
    | { ok: true; value: T }
    | { ok: false; error: E }
  ```
- **Helper Functions**:
  ```typescript
  namespace Result {
    function ok<T>(value: T): Result<T>
    function err<E>(error: E): Result<never, E>
    function isOk<T>(result: Result<T>): result is Ok<T>
    function isErr<T, E>(result: Result<T, E>): result is Err<E>
  }
  ```
- **Source**: [src/core/types/result.ts](https://github.com/aku11i/phantom/blob/main/src/core/types/result.ts)

## Module Guidelines

### Creating New Modules

1. **Single Responsibility**: Each module should have one clear purpose
2. **Explicit Dependencies**: Import only what you need
3. **Result Types**: Use Result<T> for operations that can fail
4. **Pure Functions**: Prefer pure functions where possible
5. **Testability**: Design with testing in mind

### Module Conventions

1. **Naming**:
   - Use descriptive names
   - Match file name to main export
   - Use index.ts for directories

2. **Exports**:
   - Export only public API
   - Use named exports
   - Document exports with JSDoc

3. **Dependencies**:
   - Core modules don't depend on CLI
   - Minimize cross-module dependencies
   - Use dependency injection for testing

## Testing Structure

Each module has a corresponding test file:
- `module.ts` → `module.test.ts`
- Tests live next to source files
- Use Node.js built-in test runner
- Mock external dependencies

Example test structure:
```typescript
import { test, mock } from "node:test";
import assert from "node:assert";

test("module functionality", async () => {
  // Test implementation
});
```

## Summary

Phantom's module structure follows clear principles:
- **Separation of Concerns**: CLI, business logic, and system interactions are separate
- **Dependency Direction**: Dependencies flow inward (CLI → Core → System)
- **Testability**: All modules designed for easy testing
- **Maintainability**: Clear responsibilities and minimal coupling

This structure supports future growth while maintaining code quality and simplicity.