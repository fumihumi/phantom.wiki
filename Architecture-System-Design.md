# System Design

This document explores Phantom's overall system architecture and the design patterns employed throughout the codebase.

## Design Philosophy

### Principles

1. **Simplicity First**: Choose simple solutions over complex ones
2. **User Experience**: Optimize for developer productivity
3. **Reliability**: Fail gracefully with clear error messages
4. **Performance**: Fast startup and execution
5. **Maintainability**: Clean, readable, testable code

### Constraints

- Zero runtime dependencies
- Node.js built-ins only
- Cross-platform compatibility
- Git worktree feature availability

## System Architecture

### Three-Layer Architecture

```mermaid
graph TB
    subgraph "Presentation Layer"
        CLI[CLI Interface]
        Output[Console Output]
    end
    
    subgraph "Business Logic Layer"
        Core[Core Operations]
        Validation[Input Validation]
        Transform[Data Transformation]
    end
    
    subgraph "Data Access Layer"
        Git[Git Commands]
        FileSystem[File System]
        Process[Process Spawning]
    end
    
    CLI --> Core
    Core --> Validation
    Core --> Transform
    Transform --> Git
    Transform --> FileSystem
    Transform --> Process
```

### Layer Responsibilities

#### Presentation Layer
- Parse command-line arguments
- Format output for users
- Handle user interactions
- Exit with appropriate codes

#### Business Logic Layer
- Implement phantom operations
- Validate inputs
- Transform data between layers
- Enforce business rules

#### Data Access Layer
- Execute Git commands
- Manage file system operations
- Spawn child processes
- Abstract system interactions

## Design Patterns

### 1. Result Type Pattern

**Problem**: JavaScript's exception-based error handling makes it easy to miss error cases.

**Solution**: A Result<T, E> type that makes errors explicit.

```typescript
type Result<T, E = Error> = 
  | { ok: true; value: T }
  | { ok: false; error: E };
```

**Benefits**:
- Forced error handling
- Type-safe error propagation
- Self-documenting APIs
- Easier testing

**Implementation**: [src/core/types/result.ts](https://github.com/aku11i/phantom/blob/main/src/core/types/result.ts)

### 2. Command Pattern

**Problem**: Multiple CLI commands with different behaviors need consistent handling.

**Solution**: Each command is a separate handler module with a standard interface.

```typescript
interface CommandHandler {
  execute(args: CommandArgs): Promise<void>;
}
```

**Benefits**:
- Easy to add new commands
- Consistent error handling
- Testable in isolation
- Clear separation of concerns

**Implementation**: [src/cli/handlers/](https://github.com/aku11i/phantom/tree/main/src/cli/handlers)

### 3. Factory Pattern

**Problem**: Creating complex objects (like Git executors) with proper initialization.

**Solution**: Factory functions that encapsulate object creation.

```typescript
function createGitExecutor(options?: GitOptions): GitExecutor {
  // Complex initialization logic
  return new GitExecutor(options);
}
```

**Benefits**:
- Encapsulates creation logic
- Enables easier testing
- Supports future extensions
- Hides implementation details

### 4. Strategy Pattern

**Problem**: Different commands need different execution strategies (shell vs exec).

**Solution**: Separate strategy implementations for different execution modes.

```typescript
interface ExecutionStrategy {
  execute(command: string, args: string[]): Promise<Result<void>>;
}

class ShellStrategy implements ExecutionStrategy { }
class ExecStrategy implements ExecutionStrategy { }
```

**Benefits**:
- Flexible execution modes
- Easy to add new strategies
- Reusable across commands
- Clear interfaces

### 5. Singleton Pattern (Modified)

**Problem**: Need consistent Git executor behavior across the application.

**Solution**: Module-level singleton for Git operations.

```typescript
// git/executor.ts
const executor = new GitExecutor();
export { executor as gitExecutor };
```

**Benefits**:
- Consistent Git handling
- Reduced object creation
- Easy to mock for tests
- Centralized configuration

## Error Handling Strategy

### Error Types

```typescript
// Validation errors
class ValidationError extends Error {
  constructor(message: string, public field?: string) {
    super(message);
  }
}

// Git operation errors  
class GitError extends Error {
  constructor(message: string, public exitCode: number) {
    super(message);
  }
}

// File system errors
class FileSystemError extends Error {
  constructor(message: string, public path: string) {
    super(message);
  }
}
```

### Error Flow

```mermaid
graph LR
    Operation[Core Operation] -->|Result.err| Handler[CLI Handler]
    Handler -->|Format| Output[Error Output]
    Output -->|Exit Code| Process[Process Exit]
```

### Exit Codes

- `0`: Success
- `1`: General error
- `2`: Invalid arguments
- `3`: Git operation failed
- `4`: File system error
- `5`: Validation error

Source: [src/cli/errors.ts](https://github.com/aku11i/phantom/blob/main/src/cli/errors.ts)

## Data Flow Patterns

### Command Execution Flow

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant Handler
    participant Core
    participant Git
    
    User->>CLI: phantom create feature
    CLI->>Handler: parseArgs()
    Handler->>Core: createWorktree()
    Core->>Git: exec(['worktree', 'add'])
    Git-->>Core: Result<output>
    Core-->>Handler: Result<path>
    Handler-->>CLI: formatOutput()
    CLI-->>User: Success message
```

### State Management

Phantom is stateless - all state is derived from:
1. Git repository state
2. File system state
3. Command arguments

No configuration files or databases are used.

## Concurrency Model

### Process Spawning

All Git operations are sequential to avoid conflicts:

```typescript
class GitExecutor {
  private queue: Promise<any> = Promise.resolve();
  
  async exec(args: string[]): Promise<Result<string>> {
    this.queue = this.queue.then(() => this.runGit(args));
    return this.queue;
  }
}
```

### Child Process Management

- Inherit stdio for interactive commands
- Capture output for non-interactive commands
- Proper signal handling for cleanup

## Security Design

### Input Validation

All user inputs are validated:

```typescript
function validateWorktreeName(name: string): Result<string> {
  if (!name) return Result.err("Name cannot be empty");
  if (name.includes('/')) return Result.err("Invalid character");
  if (name.startsWith('.')) return Result.err("Cannot start with dot");
  return Result.ok(name);
}
```

### Path Traversal Prevention

- No user input in paths without validation
- All paths resolved within repository
- Symbolic links handled safely

### Command Injection Prevention

- No shell interpretation of arguments
- Direct array passing to spawn
- Quoted arguments when necessary

## Performance Considerations

### Startup Performance

- Zero dependencies = fast startup
- Lazy loading where possible
- Minimal initialization

### Memory Usage

- Stateless operation
- No caching (rely on Git's caching)
- Streams for large outputs

### Optimization Strategies

1. **Batching**: Multiple Git operations combined
2. **Short-circuiting**: Early returns on errors
3. **Minimal I/O**: Read only what's needed

## Extensibility Points

### Adding New Commands

1. Create handler in `src/cli/handlers/`
2. Implement core logic in `src/core/`
3. Register in CLI router
4. Add tests

### Supporting New VCS

1. Abstract Git operations to interface
2. Implement alternative backends
3. Use strategy pattern for selection

### Plugin Architecture (Future)

```typescript
interface PhantomPlugin {
  name: string;
  commands: CommandDefinition[];
  hooks?: LifecycleHooks;
}
```

## Testing Strategy

### Unit Test Design

- Mock all external dependencies
- Test success and failure paths
- Use Result types for assertions

### Integration Test Design

- Test command handlers end-to-end
- Mock only Git and file system
- Verify user-facing behavior

### Mock Strategy

```typescript
mock.module("../git/executor", {
  namedExports: {
    gitExecutor: mockGitExecutor
  }
});
```

## Future Considerations

### Potential Improvements

1. **Async Operations**: Parallel worktree operations
2. **Caching**: Cache Git status for performance
3. **Hooks**: Pre/post command hooks
4. **Configuration**: User preferences

### Maintaining Simplicity

Any additions must:
- Justify complexity with user value
- Maintain zero-dependency goal
- Follow existing patterns
- Include comprehensive tests

## Summary

Phantom's system design prioritizes:
- **Simplicity**: Clean architecture, minimal dependencies
- **Reliability**: Explicit error handling, validation
- **Performance**: Fast startup, efficient operations
- **Maintainability**: Clear patterns, comprehensive tests

The design supports future growth while maintaining the core philosophy of being a lightweight, reliable tool for Git worktree management.