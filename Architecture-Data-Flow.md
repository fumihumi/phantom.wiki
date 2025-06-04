# Data Flow

This document illustrates how data flows through Phantom during various operations, providing sequence diagrams and detailed explanations of each major command.

## Overview

Phantom follows a consistent data flow pattern:
1. **User Input** → CLI parses arguments
2. **CLI Handler** → Validates and transforms input
3. **Core Logic** → Executes business logic
4. **Git/System** → Interacts with external systems
5. **Result** → Propagates back through layers
6. **Output** → Formats for user display

## Command: Create Worktree

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant CreateHandler
    participant CreateCore
    participant Validate
    participant Paths
    participant Git
    participant FileSystem
    
    User->>CLI: phantom create feature/new-api
    CLI->>CreateHandler: { name: "feature/new-api", options }
    
    CreateHandler->>Validate: validateWorktreeName("feature/new-api")
    Validate-->>CreateHandler: Result.ok("feature/new-api")
    
    CreateHandler->>CreateCore: createWorktree("feature/new-api")
    
    CreateCore->>Paths: gitRoot()
    Paths->>Git: exec(["rev-parse", "--show-toplevel"])
    Git-->>Paths: "/path/to/repo"
    Paths-->>CreateCore: Result.ok("/path/to/repo")
    
    CreateCore->>Paths: worktreePath("feature/new-api")
    Paths-->>CreateCore: Result.ok("/.git/phantom/worktrees/feature-new-api")
    
    CreateCore->>Git: exec(["checkout", "-b", "feature/new-api"])
    Git-->>CreateCore: Result.ok("Switched to new branch")
    
    CreateCore->>Git: exec(["worktree", "add", path, "feature/new-api"])
    Git-->>CreateCore: Result.ok("Preparing worktree")
    
    CreateCore-->>CreateHandler: Result.ok(worktreePath)
    CreateHandler->>CLI: output.success("Created phantom")
    CLI-->>User: ✓ Created phantom 'feature/new-api'
```

### Data Transformations

1. **Input**: `"feature/new-api"` (string)
2. **Validation**: Ensures no path separators, not empty, valid Git branch name
3. **Path Generation**: `"feature/new-api"` → `"feature-new-api"` (directory safe)
4. **Full Path**: `"/.git/phantom/worktrees/feature-new-api"`
5. **Output**: Success message with created path

### Error Flows

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant Handler
    participant Core
    participant Git
    
    User->>CLI: phantom create existing-branch
    CLI->>Handler: { name: "existing-branch" }
    Handler->>Core: createWorktree("existing-branch")
    Core->>Git: exec(["checkout", "-b", "existing-branch"])
    Git-->>Core: Result.err("branch already exists")
    Core-->>Handler: Result.err(GitError)
    Handler->>CLI: handleError(GitError)
    CLI-->>User: ✗ Error: Branch 'existing-branch' already exists
```

## Command: List Worktrees

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant ListHandler
    participant ListCore
    participant Git
    participant Paths
    
    User->>CLI: phantom list
    CLI->>ListHandler: execute()
    
    ListHandler->>ListCore: listWorktrees()
    
    ListCore->>Git: execLines(["worktree", "list", "--porcelain"])
    Git-->>ListCore: ["worktree /path/to/repo", "HEAD abc123", "branch refs/heads/main", ...]
    
    ListCore->>ListCore: parseWorktreeOutput(lines)
    
    loop For each worktree
        ListCore->>Paths: extractPhantomName(path)
        Paths-->>ListCore: name or null
    end
    
    ListCore-->>ListHandler: Result.ok(worktrees[])
    
    ListHandler->>CLI: output.list(worktrees)
    CLI-->>User: feature/new-api → /path/to/.git/phantom/worktrees/feature-new-api
    CLI-->>User: • main → /path/to/repo
```

### Data Structure

Git worktree output (porcelain format):
```
worktree /path/to/repo
HEAD abc123def456
branch refs/heads/main

worktree /path/to/.git/phantom/worktrees/feature-new-api  
HEAD 789012345678
branch refs/heads/feature/new-api
```

Transformed to:
```typescript
[
  {
    name: "main",
    path: "/path/to/repo",
    branch: "main",
    current: true
  },
  {
    name: "feature/new-api",
    path: "/path/to/.git/phantom/worktrees/feature-new-api",
    branch: "feature/new-api",
    current: false
  }
]
```

## Command: Execute in Worktree

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant ExecHandler
    participant ExecCore
    participant WhereCore
    participant Process
    participant ChildProcess
    
    User->>CLI: phantom exec feature/api npm test
    CLI->>ExecHandler: { name: "feature/api", command: "npm", args: ["test"] }
    
    ExecHandler->>WhereCore: whereWorktree("feature/api")
    WhereCore->>WhereCore: listWorktrees()
    WhereCore->>WhereCore: find by name
    WhereCore-->>ExecHandler: Result.ok("/path/to/worktree")
    
    ExecHandler->>ExecCore: execInWorktree("feature/api", "npm", ["test"])
    
    ExecCore->>Process: spawnProcess("npm", ["test"], { cwd: path })
    Process->>ChildProcess: spawn("npm", ["test"])
    
    ChildProcess-->>Process: stdout/stderr streams
    Process-->>User: [live output from npm test]
    
    ChildProcess-->>Process: exit(0)
    Process-->>ExecCore: Result.ok()
    ExecCore-->>ExecHandler: Result.ok()
    ExecHandler->>CLI: exit(0)
```

### Process Options

```typescript
{
  cwd: "/path/to/worktree",      // Execute in worktree directory
  stdio: "inherit",               // Pass through all I/O
  env: process.env               // Inherit environment
}
```

## Command: Shell in Worktree

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant ShellHandler
    participant ShellCore
    participant Process
    participant Shell
    
    User->>CLI: phantom shell feature/api
    CLI->>ShellHandler: { name: "feature/api" }
    
    ShellHandler->>ShellCore: spawnShell("feature/api")
    
    ShellCore->>ShellCore: whereWorktree("feature/api")
    ShellCore->>ShellCore: getShellCommand()
    Note over ShellCore: Uses $SHELL or defaults
    
    ShellCore->>Process: spawnProcess(shell, [], options)
    
    Note over Process: Sets environment variables:<br/>PHANTOM=1<br/>PHANTOM_NAME=feature/api<br/>PHANTOM_PATH=/path/to/worktree
    
    Process->>Shell: spawn shell process
    Shell-->>User: [Interactive shell session]
    
    User->>Shell: exit
    Shell-->>Process: exit(0)
    Process-->>ShellCore: Result.ok()
    ShellCore-->>ShellHandler: Result.ok()
```

### Environment Setup

```typescript
{
  cwd: worktreePath,
  stdio: "inherit",
  env: {
    ...process.env,
    PHANTOM: "1",
    PHANTOM_NAME: "feature/api",
    PHANTOM_PATH: "/path/to/worktree"
  }
}
```

## Command: Delete Worktree

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant DeleteHandler
    participant DeleteCore
    participant Git
    
    User->>CLI: phantom delete feature/old --force
    CLI->>DeleteHandler: { name: "feature/old", force: true }
    
    DeleteHandler->>DeleteCore: deleteWorktree("feature/old", true)
    
    DeleteCore->>DeleteCore: whereWorktree("feature/old")
    DeleteCore->>Git: exec(["worktree", "remove", "--force", path])
    Git-->>DeleteCore: Result.ok()
    
    Note over DeleteCore: Optionally delete branch<br/>(future feature)
    
    DeleteCore-->>DeleteHandler: Result.ok()
    DeleteHandler->>CLI: output.success("Deleted phantom")
    CLI-->>User: ✓ Deleted phantom 'feature/old'
```

### Force Flag Behavior

- Without `--force`: Git checks for uncommitted changes
- With `--force`: Bypasses Git's safety checks
- Maps directly to Git's `--force` flag

## Error Handling Flow

### Consistent Error Propagation

```mermaid
graph TD
    A[Git Command Fails] -->|GitError| B[Core Returns Result.err]
    B -->|Result.err| C[Handler Receives Error]
    C -->|Determine Exit Code| D[CLI handleError]
    D -->|Format Message| E[output.error]
    E -->|Display| F[User Sees Error]
    D -->|Exit Code| G[Process Exits]
```

### Error Types to Exit Codes

```typescript
function getExitCode(error: Error): number {
  if (error instanceof ValidationError) return 5;
  if (error instanceof GitError) return 3;
  if (error instanceof FileSystemError) return 4;
  if (error.message.includes("not found")) return 2;
  return 1; // General error
}
```

## Performance Considerations

### Caching Strategy

Phantom doesn't cache data because:
1. Git worktree state can change externally
2. Operations are fast enough without caching
3. Avoids cache invalidation complexity
4. Ensures always-accurate information

### Optimization Points

1. **Batch Operations**: Git commands are minimized
2. **Early Validation**: Fail fast on invalid input
3. **Streaming Output**: Large outputs aren't buffered
4. **Lazy Loading**: Only load what's needed

## Integration Points

### Git Integration

All Git operations flow through `GitExecutor`:

```mermaid
graph LR
    A[Core Logic] -->|Command Array| B[GitExecutor]
    B -->|spawn| C[git process]
    C -->|stdout/stderr| B
    B -->|Result<string>| A
```

### File System Integration

Path operations are centralized:

```mermaid
graph LR
    A[Core Logic] -->|Name| B[Paths Module]
    B -->|Validate| C[Validation]
    B -->|Resolve| D[Path Resolution]
    D -->|Absolute Path| A
```

## State Management

### Stateless Design

Phantom maintains no internal state:
- All state comes from Git
- No configuration files
- No databases or caches
- Each command is independent

### State Sources

1. **Git Worktree List**: Current worktrees
2. **Git Branch List**: Available branches  
3. **File System**: Worktree directories
4. **Process Environment**: User's shell, PATH, etc.

## Summary

Phantom's data flow is characterized by:
- **Predictable Patterns**: Consistent flow through layers
- **Type Safety**: Result types ensure error handling
- **Clear Transformations**: Data shapes are well-defined
- **Minimal State**: Stateless operations for simplicity
- **Direct Integration**: Thin wrappers over Git commands

This design ensures reliability, testability, and maintainability while keeping the codebase simple and focused.