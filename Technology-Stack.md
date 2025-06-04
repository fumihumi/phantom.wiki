# Technology Stack

This document details the technologies, languages, frameworks, and tools used in Phantom's development.

## Core Technologies

### TypeScript (v5.7.2)
- **Purpose**: Primary development language
- **Features Used**:
  - Strict mode for maximum type safety
  - Modern ES2022 features
  - Type inference and generics
  - Discriminated unions for Result types
- **Configuration**: [tsconfig.json](https://github.com/aku11i/phantom/blob/main/tsconfig.json)

### Node.js (v22+)
- **Purpose**: Runtime environment
- **Features Used**:
  - Built-in test runner (no external test framework needed)
  - Native ES modules
  - Child process spawning
  - File system operations
  - Path manipulation
- **Minimum Version**: v22.0.0
- **Source**: [package.json#L36](https://github.com/aku11i/phantom/blob/8013bb9e5b64f2cf3a892b3b8bdcdab6733d3d85/package.json#L36)

### Zero Runtime Dependencies
- **Philosophy**: No external runtime dependencies
- **Benefits**:
  - Faster installation
  - Reduced security surface
  - Predictable behavior
  - Easier distribution

## Development Tools

### Package Manager

#### pnpm (v9.0.0+)
- **Purpose**: Package management and workspace handling
- **Why pnpm**:
  - Efficient disk space usage
  - Faster installations
  - Strict dependency resolution
- **Source**: [package.json#L37](https://github.com/aku11i/phantom/blob/8013bb9e5b64f2cf3a892b3b8bdcdab6733d3d85/package.json#L37)

### Code Quality Tools

#### Biome (v1.9.4)
- **Purpose**: Linting and formatting
- **Configuration**: [biome.json](https://github.com/aku11i/phantom/blob/main/biome.json)
- **Features**:
  - Fast performance
  - Opinionated formatting
  - Built-in linting rules
- **Key Settings**:
  - Indentation: tabs
  - Line width: 120
  - Quote style: single quotes

#### TypeScript Compiler
- **Purpose**: Type checking and compilation
- **Configuration**:
  ```json
  {
    "compilerOptions": {
      "target": "ES2022",
      "module": "NodeNext",
      "strict": true,
      "esModuleInterop": true,
      "skipLibCheck": true,
      "forceConsistentCasingInFileNames": true
    }
  }
  ```

### Testing Framework

#### Node.js Built-in Test Runner
- **Purpose**: Unit and integration testing
- **Features Used**:
  - Native test runner (no Jest/Mocha needed)
  - Built-in mocking with `mock.module()`
  - Assertion utilities
  - Test isolation
- **Test Pattern**: `*.test.ts` files
- **Example**:
  ```typescript
  import { test, mock } from "node:test";
  import assert from "node:assert";
  ```

### Build Tools

#### Custom Build Script
- **Purpose**: TypeScript compilation and distribution
- **Location**: [build.ts](https://github.com/aku11i/phantom/blob/main/build.ts)
- **Features**:
  - Cleans output directory
  - Compiles TypeScript
  - Preserves executable permissions
  - No bundling (keeps code debuggable)

## CLI Framework

### Commander.js (v12.1.0)
- **Purpose**: CLI argument parsing and command routing
- **Usage**: Development dependency only
- **Features Used**:
  - Subcommand support
  - Option parsing
  - Help generation
  - Version handling

### Design Decisions

#### No CLI Framework in Runtime
While Commander.js is used for development, the runtime uses:
- Native `process.argv` parsing where possible
- Minimal abstraction layers
- Direct command handling

## Version Control Integration

### Git
- **Minimum Version**: v2.15.0 (for worktree support)
- **Integration Method**: Child process spawning
- **Commands Used**:
  - `git worktree add/remove/list`
  - `git branch`
  - `git rev-parse`
  - `git status`

## System Requirements

### Supported Platforms
- **macOS**: Full support
- **Linux**: Full support  
- **Windows**: Full support (with Git for Windows)

### Shell Support
- **Bash**: Full support
- **Zsh**: Full support
- **Fish**: Full support
- **PowerShell**: Basic support
- **Default**: Uses `$SHELL` environment variable

## Development Environment

### Recommended IDE

#### Visual Studio Code
- **Extensions**:
  - TypeScript language support
  - Biome extension for formatting
  - GitLens for Git integration
- **Settings**: See [Development Setup](https://github.com/aku11i/phantom/wiki/Development-Setup)

### Alternative IDEs
- **WebStorm/IntelliJ**: Full TypeScript support
- **Neovim**: With TypeScript LSP
- **Sublime Text**: With TypeScript package

## CI/CD Tools

### GitHub Actions
- **Purpose**: Automated testing and releases
- **Workflows**:
  - Test on multiple Node.js versions
  - Lint and type check
  - Automated npm publishing
- **Configuration**: [.github/workflows/](https://github.com/aku11i/phantom/tree/main/.github/workflows)

## Package Registry

### npm Registry
- **Package Name**: `@aku11i/phantom`
- **Scope**: `@aku11i`
- **Registry URL**: https://registry.npmjs.org/
- **Package URL**: [npmjs.com/package/@aku11i/phantom](https://www.npmjs.com/package/@aku11i/phantom)

## Architecture Patterns

### Result Type Pattern
- **Inspiration**: Rust's Result<T, E>
- **Implementation**: Custom TypeScript implementation
- **Purpose**: Type-safe error handling
- **Source**: [src/core/types/result.ts](https://github.com/aku11i/phantom/blob/main/src/core/types/result.ts)

### Dependency Injection
- **Method**: Constructor injection
- **Testing**: Mock.module() for test doubles
- **No DI Framework**: Manual wiring for simplicity

## Security Tools

### npm Audit
- **Purpose**: Dependency vulnerability scanning
- **Frequency**: On each install
- **Policy**: Zero known vulnerabilities

### TypeScript Strict Mode
- **Purpose**: Compile-time safety
- **Features**:
  - No implicit any
  - Strict null checks
  - Strict function types

## Documentation Tools

### Markdown
- **Purpose**: All documentation
- **Flavor**: GitHub Flavored Markdown
- **Tools**: Any markdown editor

### Mermaid
- **Purpose**: Architecture diagrams
- **Usage**: Embedded in markdown
- **Support**: GitHub renders natively

## Future Considerations

### Potential Additions
1. **Bundling**: esbuild for single-file distribution
2. **Shell Completion**: Automatic completion generation
3. **Configuration**: TOML/YAML config file support
4. **Plugins**: Dynamic command loading

### Staying Minimal
The goal is to maintain the zero-dependency philosophy while adding features that provide significant value to users.

## Summary

Phantom's technology stack is intentionally minimal, focusing on:
- Modern TypeScript for type safety
- Node.js built-ins for functionality
- Zero runtime dependencies for simplicity
- Standard tools for development

This approach ensures Phantom remains fast, secure, and easy to maintain.