# Phantom Wiki

<div align="right">
  <a href="https://github.com/aku11i/phantom/wiki/JA-Home">日本語</a> | English
</div>

## Technical Overview

**Phantom** is a powerful CLI tool for managing Git worktrees with an elegant, developer-friendly interface. Built with TypeScript and modern Node.js, it provides a streamlined workflow for parallel development, making it easy to work on multiple features, bug fixes, and code reviews simultaneously.

### Key Technical Features
- **Zero Runtime Dependencies** - Lightweight and fast execution
- **TypeScript** - Type-safe codebase with modern ES modules
- **Clean Architecture** - Separation of concerns with CLI, Core, and Git layers
- **Comprehensive Testing** - Unit tests with native Node.js test runner
- **Modern Tooling** - esbuild for fast builds, Biome for code quality

## Quick Navigation

### Getting Started
- [Development Setup](https://github.com/aku11i/phantom/wiki/Getting-Started-Development-Setup) - Set up your development environment
- [Quick Start](https://github.com/aku11i/phantom/wiki/Getting-Started-Quick-Start) - Get running in 5 minutes
- [Architecture Overview](https://github.com/aku11i/phantom/wiki/Getting-Started-Architecture-Overview) - High-level system design
- [Core Concepts](https://github.com/aku11i/phantom/wiki/Getting-Started-Core-Concepts) - Essential concepts and terminology

### Architecture
- [Technology Stack](https://github.com/aku11i/phantom/wiki/Architecture-Technology-Stack) - Languages, frameworks, and tools
- [System Design](https://github.com/aku11i/phantom/wiki/Architecture-System-Design) - Architecture patterns and principles
- [Module Structure](https://github.com/aku11i/phantom/wiki/Architecture-Module-Structure) - Code organization
- [Data Flow](https://github.com/aku11i/phantom/wiki/Architecture-Data-Flow) - How data moves through the system

### Testing
- [Testing Strategy](https://github.com/aku11i/phantom/wiki/Testing-Testing-Strategy) - Overall testing approach
- [Unit Testing](https://github.com/aku11i/phantom/wiki/Testing-Unit-Testing) - Writing and running tests

### Development Guides
- [Local Development](https://github.com/aku11i/phantom/wiki/Development-Guides-Local-Development) - Running locally
- [Debugging](https://github.com/aku11i/phantom/wiki/Development-Guides-Debugging) - Debugging techniques
- [Code Styles](https://github.com/aku11i/phantom/wiki/Development-Guides-Code-Styles) - Coding conventions

### Deployment
- [Build Process](https://github.com/aku11i/phantom/wiki/Deployment-Build-Process) - How to build the project
- [CI/CD](https://github.com/aku11i/phantom/wiki/Deployment-CI-CD) - Continuous integration and deployment

## Developer Resources

- **Repository**: [github.com/aku11i/phantom](https://github.com/aku11i/phantom)
- **npm Package**: [@aku11i/phantom](https://www.npmjs.com/package/@aku11i/phantom)
- **Issue Tracker**: [GitHub Issues](https://github.com/aku11i/phantom/issues)
- **CI/CD Pipeline**: [GitHub Actions](https://github.com/aku11i/phantom/actions)

## Technical Requirements

- **Node.js**: v22.0.0 or higher
- **Package Manager**: pnpm (recommended) or npm
- **Git**: Modern version with worktree support

## Quick Command Reference

```bash
# Install globally
npm install -g @aku11i/phantom

# Create a new phantom (worktree)
phantom create <name> [branch]

# List all phantoms
phantom list

# Execute command in phantom
phantom exec <name> <command>

# Enter phantom shell
phantom shell <name>

# Delete phantom
phantom delete <name>
```

For detailed documentation, explore the sections above or check out the [Quick Start Guide](https://github.com/aku11i/phantom/wiki/Getting-Started-Quick-Start).