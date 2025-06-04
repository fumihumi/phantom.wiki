# Quick Start

Get Phantom running in 5 minutes! This guide covers installation and basic usage.

## Installation

### Option 1: Install from npm (Recommended)

```bash
npm install -g @aku11i/phantom
```

Or with pnpm:

```bash
pnpm add -g @aku11i/phantom
```

### Option 2: Install from Source

```bash
git clone https://github.com/aku11i/phantom.git
cd phantom
pnpm install
pnpm build
pnpm link --global
```

### Verify Installation

```bash
phantom version
```

You should see the version information.

## Basic Usage

### 1. Create a New Feature Branch

Instead of the traditional Git workflow:
```bash
# Traditional approach (tedious)
git worktree add -b feature/new-feature ../project-feature/new-feature
cd ../project-feature/new-feature
```

With Phantom:
```bash
phantom create feature/new-feature
```

This creates a new worktree and branch in one command!

### 2. Open a Shell in the Worktree

```bash
phantom shell feature/new-feature
```

Or create and immediately open a shell:
```bash
phantom create feature/new-feature --shell
```

### 3. List All Worktrees

```bash
phantom list
```

Output example:
```
feature/new-feature → /path/to/repo/.git/phantom/worktrees/feature-new-feature
  • fix/bug-123     → /path/to/repo/.git/phantom/worktrees/fix-bug-123
  main              → /path/to/repo
```

### 4. Execute Commands in a Worktree

Run commands without changing directories:
```bash
phantom exec feature/new-feature npm test
phantom exec feature/new-feature git status
```

### 5. Get Worktree Path

Useful for scripting and tool integration:
```bash
cd $(phantom where feature/new-feature)
```

### 6. Delete a Worktree

```bash
phantom delete feature/new-feature
```

Force delete with uncommitted changes:
```bash
phantom delete feature/new-feature --force
```

## Common Workflows

### Parallel Development

Work on multiple features simultaneously:

```bash
# Create feature branches
phantom create feature/auth --shell
# Work on auth feature...

# Switch to another feature
phantom create feature/api --shell
# Work on API feature...

# Quick status check
phantom exec feature/auth git status
phantom exec feature/api npm test
```

### Emergency Hotfix

Handle urgent fixes without disrupting current work:

```bash
# Working on a feature...
# Urgent bug reported!

phantom create hotfix/critical-bug --shell
# Fix the bug...
git commit -m "Fix critical bug"
git push

# Return to feature work
phantom shell feature/current-work
```

### Code Review

Review PRs without affecting your working directory:

```bash
# Attach to an existing PR branch
phantom attach origin/pr/123 
phantom shell pr-123

# Or execute commands directly
phantom exec pr-123 npm test
phantom exec pr-123 npm run lint
```

## Shell Integration

### Environment Variables

In any phantom shell:
- `PHANTOM=1` - Indicates you're in a phantom shell
- `PHANTOM_NAME` - Current worktree name
- `PHANTOM_PATH` - Absolute path to worktree

Example usage in scripts:
```bash
if [ -n "$PHANTOM" ]; then
  echo "Working in phantom: $PHANTOM_NAME"
fi
```

### tmux Integration

Create a tmux session per worktree:
```bash
phantom create feature/new --exec "tmux new-session -d -s feature-new"
tmux attach -t feature-new
```

### VS Code Integration

Open VS Code in a worktree:
```bash
phantom exec feature/new code .
```

Or use the path:
```bash
code $(phantom where feature/new)
```

## Tips and Tricks

1. **Naming Convention**: Phantom converts branch names to safe directory names
   - `feature/new-api` → `feature-new-api`
   - `fix/bug-123` → `fix-bug-123`

2. **Tab Completion**: Use your shell's path completion
   ```bash
   phantom shell <TAB>  # Shows available worktrees
   ```

3. **Quick Switch**: Combine with shell aliases
   ```bash
   alias pw='phantom where'
   alias ps='phantom shell'
   
   # Usage
   cd $(pw feature)
   ps feature
   ```

4. **Cleanup**: List and remove old worktrees
   ```bash
   phantom list
   phantom delete old-feature --force
   ```

## Next Steps

- Learn more about [Core Concepts](https://github.com/aku11i/phantom/wiki/Core-Concepts)
- Explore [Architecture Overview](https://github.com/aku11i/phantom/wiki/Architecture-Overview)
- Read about [Local Development](https://github.com/aku11i/phantom/wiki/Local-Development)

## Getting Help

- Run `phantom --help` for command help
- Check [GitHub Issues](https://github.com/aku11i/phantom/issues) for known issues
- Read the [full documentation](https://github.com/aku11i/phantom/wiki)