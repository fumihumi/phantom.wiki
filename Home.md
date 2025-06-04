# Phantom Wiki

**Language:** [English](#) | [日本語](https://github.com/aku11i/phantom/wiki/JA-Home)

**Phantom** is a powerful CLI tool that simplifies Git worktree management for parallel development workflows. It provides an intuitive interface for creating, managing, and switching between Git worktrees, making it easier to work on multiple features, bug fixes, and code reviews simultaneously.

## Quick Navigation

### Getting Started
- [Development Setup](https://github.com/aku11i/phantom/wiki/Getting-Started-Development-Setup) - Setting up your development environment
- [Quick Start](https://github.com/aku11i/phantom/wiki/Getting-Started-Quick-Start) - Get phantom running in 5 minutes
- [Architecture Overview](https://github.com/aku11i/phantom/wiki/Getting-Started-Architecture-Overview) - High-level system design
- [Core Concepts](https://github.com/aku11i/phantom/wiki/Getting-Started-Core-Concepts) - Essential technical concepts and terminology

### Architecture
- [Technology Stack](https://github.com/aku11i/phantom/wiki/Architecture-Technology-Stack) - Languages, frameworks, and tools used
- [System Design](https://github.com/aku11i/phantom/wiki/Architecture-System-Design) - Overall architecture and design patterns
- [Module Structure](https://github.com/aku11i/phantom/wiki/Architecture-Module-Structure) - Code organization and dependencies
- [Data Flow](https://github.com/aku11i/phantom/wiki/Architecture-Data-Flow) - How data moves through the system

### Testing
- [Testing Strategy](https://github.com/aku11i/phantom/wiki/Testing-Testing-Strategy) - Overall testing approach
- [Unit Testing](https://github.com/aku11i/phantom/wiki/Testing-Unit-Testing) - Writing and running unit tests

### Development Guides
- [Local Development](https://github.com/aku11i/phantom/wiki/Development-Guides-Local-Development) - Running phantom locally
- [Code Styles](https://github.com/aku11i/phantom/wiki/Development-Guides-Code-Styles) - Coding conventions and style guide
- [Debugging](https://github.com/aku11i/phantom/wiki/Development-Guides-Debugging) - Debugging techniques and tools

### Deployment
- [Build Process](https://github.com/aku11i/phantom/wiki/Deployment-Build-Process) - How to build the project
- [CI/CD](https://github.com/aku11i/phantom/wiki/Deployment-CI-CD) - Continuous integration and deployment

## Key Developer Resources

- **Repository**: [github.com/aku11i/phantom](https://github.com/aku11i/phantom)
- **NPM Package**: [npmjs.com/package/@aku11i/phantom](https://www.npmjs.com/package/@aku11i/phantom)
- **Issue Tracker**: [GitHub Issues](https://github.com/aku11i/phantom/issues)
- **Pull Requests**: [GitHub PRs](https://github.com/aku11i/phantom/pulls)
- **CI/CD Pipeline**: [GitHub Actions](https://github.com/aku11i/phantom/actions)

## Technical Overview

Phantom is built with TypeScript and Node.js, featuring:

- **Zero Runtime Dependencies**: Lightweight and fast with no external dependencies
- **Type-Safe Architecture**: Uses Result<T, E> pattern for robust error handling
- **Clean Code Structure**: Follows Single Responsibility Principle with clear separation of concerns
- **Comprehensive Testing**: Full test coverage with Node.js built-in test runner
- **Developer-Friendly**: Intuitive CLI commands that simplify complex Git operations

### Core Features

1. **Worktree Management**
   - Create worktrees with matching branches in one command
   - Attach to existing branches as worktrees
   - List all worktrees with their status
   - Delete worktrees and optionally their branches

2. **Context Switching**
   - Execute commands in any worktree context
   - Open interactive shells in worktrees
   - Get absolute paths to worktrees for tool integration

3. **Integration Support**
   - Environment variables for scripting
   - Works seamlessly with tmux, VS Code, and other tools
   - Shell completion support (coming soon)

## Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/aku11i/phantom/blob/main/README.md#contributing) for details on:

- Code style and conventions
- Testing requirements
- Pull request process
- Development workflow

## License

Phantom is licensed under the [MIT License](https://github.com/aku11i/phantom/blob/main/LICENSE).
