# Development Setup

This guide covers setting up your development environment for working with Phantom.

## Prerequisites

### Required Software

1. **Node.js** (v22.0.0 or higher)
   - Download from [nodejs.org](https://nodejs.org)
   - Verify installation: `node --version`
   - Source: [package.json#L36](https://github.com/aku11i/phantom/blob/8013bb9e5b64f2cf3a892b3b8bdcdab6733d3d85/package.json#L36)

2. **Git** (v2.15.0 or higher for worktree support)
   - Download from [git-scm.com](https://git-scm.com)
   - Verify installation: `git --version`

3. **pnpm** (v9.0.0 or higher)
   - Install: `npm install -g pnpm`
   - Verify installation: `pnpm --version`
   - Source: [package.json#L37](https://github.com/aku11i/phantom/blob/8013bb9e5b64f2cf3a892b3b8bdcdab6733d3d85/package.json#L37)

### Recommended Tools

- **VS Code** with TypeScript extension
- **GitHub CLI** for PR/issue management
- **tmux** for enhanced terminal management

## Setting Up the Development Environment

### 1. Clone the Repository

```bash
git clone https://github.com/aku11i/phantom.git
cd phantom
```

### 2. Install Dependencies

```bash
pnpm install
```

This installs all development dependencies. Note that Phantom has zero runtime dependencies.

### 3. Build the Project

```bash
pnpm build
```

This runs the TypeScript compiler and creates the distribution files.
Source: [build.ts](https://github.com/aku11i/phantom/blob/main/build.ts)

### 4. Run Tests

```bash
pnpm test
```

Ensures everything is working correctly with the Node.js built-in test runner.
Source: [package.json#L11](https://github.com/aku11i/phantom/blob/8013bb9e5b64f2cf3a892b3b8bdcdab6733d3d85/package.json#L11)

### 5. Link for Local Development

To use your development version globally:

```bash
pnpm link --global
```

Now you can use `phantom` commands anywhere on your system.

## Development Scripts

Available npm scripts for development:

```bash
pnpm typecheck   # Run TypeScript type checking
pnpm lint        # Run Biome linter
pnpm test        # Run all tests
pnpm ready       # Run all checks (lint, typecheck, test)
pnpm build       # Build the project
```

Source: [package.json#L7-L13](https://github.com/aku11i/phantom/blob/8013bb9e5b64f2cf3a892b3b8bdcdab6733d3d85/package.json#L7-L13)

## IDE Configuration

### VS Code Settings

Create `.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "biomejs.biome",
  "typescript.tsdk": "node_modules/typescript/lib"
}
```

### Biome Configuration

The project uses Biome for linting and formatting. Configuration is in [biome.json](https://github.com/aku11i/phantom/blob/main/biome.json).

Key settings:
- Indentation: tabs
- Line width: 120
- Quote style: single quotes

## Environment Variables

During development, you may want to set:

```bash
export NODE_ENV=development
```

For testing phantom shells:
- `PHANTOM=1` - Set automatically in phantom shells
- `PHANTOM_NAME` - Current worktree name
- `PHANTOM_PATH` - Absolute path to worktree

## Troubleshooting

### Common Issues

1. **Node version mismatch**
   - Use Node.js v22 or higher
   - Consider using [nvm](https://github.com/nvm-sh/nvm) for version management

2. **pnpm not found**
   - Install globally: `npm install -g pnpm`

3. **Type errors**
   - Run `pnpm typecheck` to see detailed errors
   - Ensure all dependencies are installed

4. **Test failures**
   - Check Node.js version compatibility
   - Run `pnpm ready` to ensure all checks pass

## Next Steps

- Read the [Architecture Overview](https://github.com/aku11i/phantom/wiki/Architecture-Overview) to understand the codebase structure
- Check out [Core Concepts](https://github.com/aku11i/phantom/wiki/Core-Concepts) for key terminology
- See [Quick Start](https://github.com/aku11i/phantom/wiki/Quick-Start) to start using Phantom