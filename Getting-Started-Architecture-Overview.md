# Architecture Overview

Phantom follows a clean, layered architecture designed for maintainability, testability, and extensibility. This document provides a high-level overview of the system design.

## Design Principles

### 1. Single Responsibility Principle
Each module has one clear, well-defined responsibility. This makes the codebase easier to understand, test, and modify.

### 2. Separation of Concerns
Clear boundaries between:
- **CLI Layer**: User interaction and command handling
- **Core Layer**: Business logic and Git operations
- **Type Layer**: Shared type definitions and utilities

### 3. Zero Dependencies
Phantom has no runtime dependencies, using only Node.js built-in modules. This ensures:
- Fast installation
- Reduced security vulnerabilities
- Predictable behavior
- Easy distribution

### 4. Type Safety
Uses TypeScript with strict mode and a Result<T, E> pattern for error handling, inspired by Rust.

## High-Level Architecture

```mermaid
graph TB
    subgraph "User Interface"
        CLI[CLI Commands]
    end
    
    subgraph "CLI Layer"
        Handlers[Command Handlers]
        Output[Output Formatter]
        Errors[Error Handler]
    end
    
    subgraph "Core Layer"
        Worktree[Worktree Operations]
        Process[Process Execution]
        Git[Git Operations]
        Paths[Path Management]
        Types[Type System]
    end
    
    subgraph "System"
        FS[File System]
        GitBin[Git Binary]
        Shell[User Shell]
    end
    
    CLI --> Handlers
    Handlers --> Output
    Handlers --> Errors
    Handlers --> Worktree
    Handlers --> Process
    Worktree --> Git
    Worktree --> Paths
    Process --> Paths
    Git --> GitBin
    Process --> Shell
    Paths --> FS
```

## Layer Responsibilities

### CLI Layer (`src/cli/`)
Handles all user-facing interactions:
- **Command Handlers** (`handlers/`): Orchestrate business logic
- **Output Formatting** (`output.ts`): Consistent console output
- **Error Handling** (`errors.ts`): User-friendly error messages

### Core Layer (`src/core/`)
Contains all business logic:
- **Worktree Operations** (`worktree/`): Core worktree management
- **Process Execution** (`process/`): Command and shell spawning
- **Git Operations** (`git/`): Git command abstractions
- **Path Management** (`paths.ts`): Centralized path handling
- **Type System** (`types/`): Shared types and Result pattern

## Key Architectural Decisions

### 1. Result Type Pattern
Instead of throwing exceptions, Phantom uses a Result<T, E> type:

```typescript
type Result<T, E = Error> = 
  | { ok: true; value: T }
  | { ok: false; error: E };
```

Benefits:
- Explicit error handling
- Type-safe error propagation
- Easier testing
- Better documentation

Source: [src/core/types/result.ts](https://github.com/aku11i/phantom/blob/main/src/core/types/result.ts)

### 2. Centralized Git Executor
All Git commands go through a single executor:

```typescript
class GitExecutor {
  async exec(args: string[]): Promise<Result<string>>
}
```

Benefits:
- Consistent error handling
- Easy to mock for testing
- Single point for Git configuration

Source: [src/core/git/executor.ts](https://github.com/aku11i/phantom/blob/main/src/core/git/executor.ts)

### 3. Path Abstraction
All path operations use centralized management:

```typescript
const paths = {
  gitRoot: () => Result<string>,
  phantomDir: () => Result<string>,
  worktreeDir: (name: string) => Result<string>
}
```

Benefits:
- Consistent path resolution
- Platform independence
- Easy to test with mocks

Source: [src/core/paths.ts](https://github.com/aku11i/phantom/blob/main/src/core/paths.ts)

## Module Structure

```
src/
├── bin/
│   └── phantom.ts          # Entry point
├── cli/
│   ├── handlers/           # Command implementations
│   │   ├── create.ts      # Create command
│   │   ├── delete.ts      # Delete command
│   │   ├── exec.ts        # Exec command
│   │   ├── list.ts        # List command
│   │   ├── shell.ts       # Shell command
│   │   └── where.ts       # Where command
│   ├── output.ts          # Console formatting
│   └── errors.ts          # Error handling
└── core/
    ├── worktree/          # Worktree logic
    │   ├── create.ts      # Creation logic
    │   ├── delete.ts      # Deletion logic
    │   ├── list.ts        # Listing logic
    │   └── validate.ts    # Validation
    ├── process/           # Process handling
    │   ├── exec.ts        # Command execution
    │   ├── shell.ts       # Shell spawning
    │   └── spawn.ts       # Shared spawning
    ├── git/               # Git operations
    │   ├── executor.ts    # Git executor
    │   └── libs/          # Git helpers
    ├── paths.ts           # Path management
    └── types/             # Type definitions
        └── result.ts      # Result type
```

## Error Handling Strategy

Errors are handled at appropriate levels:

1. **Core Layer**: Returns Result types with detailed errors
2. **CLI Layer**: Transforms errors into user-friendly messages
3. **Exit Codes**: Consistent exit codes for scripting

Example flow:
```typescript
// Core layer
function createWorktree(name: string): Result<string> {
  if (!isValidName(name)) {
    return Result.err(new ValidationError("Invalid name"));
  }
  // ...
}

// CLI layer
const result = createWorktree(name);
if (!result.ok) {
  output.error(formatError(result.error));
  process.exit(1);
}
```

## Testing Architecture

The architecture supports comprehensive testing:

1. **Unit Tests**: Test individual functions with mocked dependencies
2. **Integration Tests**: Test module interactions
3. **Mock Strategy**: Use Node.js built-in `mock.module()`

Example:
```typescript
mock.module("../git/executor", {
  namedExports: {
    GitExecutor: class {
      async exec() {
        return Result.ok("mocked output");
      }
    }
  }
});
```

## Security Considerations

1. **Input Validation**: All user inputs validated before use
2. **Path Traversal Protection**: Names cannot contain path separators
3. **Command Injection Prevention**: No shell interpolation in Git commands
4. **Privilege Separation**: Runs with user privileges only

## Performance Characteristics

1. **Startup Time**: Minimal due to zero dependencies
2. **Memory Usage**: Low footprint, no persistent processes
3. **Disk Usage**: Worktrees stored in `.git/phantom/worktrees/`
4. **Scalability**: Handles hundreds of worktrees efficiently

## Future Extensibility

The architecture supports future enhancements:

1. **Plugin System**: Command handlers can be extended
2. **Alternative VCS**: Git operations are abstracted
3. **UI Additions**: Core logic is UI-agnostic
4. **Configuration**: Path management supports config files

## Next Steps

- Explore [Module Structure](https://github.com/aku11i/phantom/wiki/Module-Structure) for detailed component documentation
- Read [System Design](https://github.com/aku11i/phantom/wiki/System-Design) for design patterns
- Check [Data Flow](https://github.com/aku11i/phantom/wiki/Data-Flow) for operation sequences