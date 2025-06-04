# Core Concepts

Understanding these core concepts will help you work effectively with Phantom and contribute to its development.

## Git Worktrees

### What are Git Worktrees?

Git worktrees allow you to have multiple working directories attached to a single Git repository. Each worktree can have a different branch checked out, enabling parallel development workflows.

Traditional Git workflow:
```bash
# Switch branches (loses current work state)
git stash
git checkout feature-b
# ... work ...
git checkout feature-a
git stash pop
```

With worktrees:
```bash
# Keep multiple branches checked out simultaneously
git worktree add ../project-feature-a feature-a
git worktree add ../project-feature-b feature-b
# Switch by changing directories
```

### Why Phantom?

Phantom simplifies worktree management by:
1. Combining worktree and branch creation
2. Managing worktree locations automatically
3. Providing intuitive commands for common operations
4. Handling the complexity of worktree paths

## Phantom Terminology

### Phantom
A "phantom" is a Git worktree managed by the Phantom tool. Each phantom represents a parallel workspace for development.

### Phantom Name
The identifier used to reference a worktree. This is typically the branch name but with path-unsafe characters replaced:
- `feature/new-api` → `feature-new-api`
- `fix/bug-123` → `fix-bug-123`

### Phantom Directory
The base directory where all phantoms are stored:
- Location: `.git/phantom/worktrees/`
- Managed automatically by Phantom
- Should not be modified manually

## Command Concepts

### Create vs Attach

**Create** (`phantom create <name>`):
- Creates a new branch
- Creates a worktree for that branch
- Equivalent to: `git checkout -b` + `git worktree add`

**Attach** (`phantom attach <branch>`):
- Attaches to an existing branch
- Creates a worktree for that branch
- Useful for checking out remote branches or existing local branches

### Shell vs Exec

**Shell** (`phantom shell <name>`):
- Opens an interactive shell in the worktree
- Sets environment variables
- Maintains shell state and history
- Use for interactive development

**Exec** (`phantom exec <name> <command>`):
- Runs a single command in the worktree
- Returns immediately after execution
- Use for automation and scripting

Example:
```bash
# Interactive development
phantom shell feature/api

# Automation
phantom exec feature/api npm test
phantom exec feature/api git status
```

## Environment Variables

Phantom sets these variables in phantom shells:

### PHANTOM
- Value: `"1"`
- Indicates you're in a phantom shell
- Use in scripts to detect phantom environment

### PHANTOM_NAME
- Value: The worktree name (e.g., `"feature-api"`)
- Identifies which phantom you're working in

### PHANTOM_PATH
- Value: Absolute path to the worktree
- Use for tool integration and scripting

Example usage:
```bash
# In .bashrc or .zshrc
if [ -n "$PHANTOM" ]; then
  PS1="[phantom:$PHANTOM_NAME] $PS1"
fi
```

## Path Management

### Path Conversion
Phantom converts branch names to filesystem-safe paths:
- `/` → `-` (slashes to dashes)
- Removes leading dots
- Ensures valid directory names

### Path Structure
```
repository/
├── .git/
│   ├── phantom/
│   │   └── worktrees/
│   │       ├── feature-api/     # Phantom worktree
│   │       ├── fix-bug-123/     # Another phantom
│   │       └── experiment-ml/   # And another
│   └── worktrees/               # Git's internal tracking
├── src/                         # Main worktree
└── ...
```

## Result Type Pattern

Phantom uses a Result type for error handling:

```typescript
type Result<T, E = Error> = 
  | { ok: true; value: T }
  | { ok: false; error: E };
```

### Why Result Types?

1. **Explicit Error Handling**: Forces consideration of failure cases
2. **Type Safety**: Compile-time guarantees about error handling
3. **Testability**: Easy to test both success and failure paths
4. **Documentation**: Self-documenting function signatures

### Usage Example

```typescript
function createWorktree(name: string): Result<string> {
  if (!isValidName(name)) {
    return { ok: false, error: new Error("Invalid name") };
  }
  
  const path = computePath(name);
  return { ok: true, value: path };
}

// Usage
const result = createWorktree("feature/new");
if (result.ok) {
  console.log("Created at:", result.value);
} else {
  console.error("Failed:", result.error.message);
}
```

Source: [src/core/types/result.ts](https://github.com/aku11i/phantom/blob/main/src/core/types/result.ts)

## Validation Rules

### Worktree Name Validation

Names must:
- Not be empty
- Not contain path separators (`/` on Unix, `\` on Windows)
- Not start with a dot (`.`)
- Be valid Git branch names (when creating)

Source: [src/core/worktree/validate.ts](https://github.com/aku11i/phantom/blob/main/src/core/worktree/validate.ts)

### Branch Validation

When creating branches:
- Must follow Git branch naming rules
- Cannot conflict with existing branches
- Remote branches use `origin/` prefix convention

## Lifecycle of a Phantom

1. **Creation**
   ```bash
   phantom create feature/new
   ```
   - Validates the name
   - Creates a new branch from current HEAD
   - Creates a worktree directory
   - Links worktree to branch

2. **Usage**
   ```bash
   phantom shell feature/new
   phantom exec feature/new npm test
   ```
   - Sets up environment
   - Executes in worktree context

3. **Deletion**
   ```bash
   phantom delete feature/new
   ```
   - Removes worktree
   - Optionally deletes branch
   - Cleans up Git metadata

## Integration Patterns

### Tool Integration

Phantom is designed to integrate with development tools:

1. **VS Code**
   ```bash
   code $(phantom where feature/new)
   ```

2. **tmux**
   ```bash
   phantom create feature/new --exec "tmux new -s feat-new"
   ```

3. **CI/CD Scripts**
   ```bash
   for branch in $(phantom list | awk '{print $1}'); do
     phantom exec "$branch" npm test
   done
   ```

### Scripting

Phantom commands are designed for scripting:
- Consistent exit codes
- Machine-readable output with `--format` (planned)
- Environment variables for context

## Best Practices

1. **Naming Conventions**
   - Use descriptive names: `feature/user-auth`, `fix/memory-leak`
   - Follow your team's branch naming standards

2. **Cleanup**
   - Delete phantoms when done: `phantom delete <name>`
   - Use `phantom list` to review active phantoms

3. **Integration**
   - Set up shell aliases for common operations
   - Use environment variables in prompts
   - Integrate with your development tools

## Next Steps

- Explore the [Architecture Overview](https://github.com/aku11i/phantom/wiki/Architecture-Overview)
- Learn about [Module Structure](https://github.com/aku11i/phantom/wiki/Module-Structure)
- Read the [Development Setup](https://github.com/aku11i/phantom/wiki/Development-Setup) guide