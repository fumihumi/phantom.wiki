# Build Process

This document explains how to build Phantom for development and distribution, including the build system architecture and configuration.

## Overview

Phantom uses a custom TypeScript build process that:
- Compiles TypeScript to JavaScript
- Generates type declarations
- Creates source maps for debugging
- Preserves executable permissions
- Outputs to the `dist/` directory

## Build Script

The build process is managed by a custom script at [build.ts](https://github.com/aku11i/phantom/blob/main/build.ts):

```typescript
// Simplified overview of build.ts
async function build() {
  // 1. Clean output directory
  await rm("dist", { recursive: true, force: true });
  
  // 2. Run TypeScript compiler
  await exec("tsc");
  
  // 3. Set executable permissions
  await chmod("dist/bin/phantom.js", 0o755);
}
```

## Build Commands

### Basic Build

```bash
# Standard build
pnpm build

# What it does:
# 1. Removes dist/ directory
# 2. Runs TypeScript compiler
# 3. Sets executable permissions on bin files
```

### Development Build

```bash
# Watch mode for development
pnpm build -- --watch

# Or use TypeScript directly
pnpm tsc --watch
```

### Production Build

```bash
# Full production build with checks
pnpm ready  # Runs lint, typecheck, test, then build
```

## TypeScript Configuration

### Compiler Options

From [tsconfig.json](https://github.com/aku11i/phantom/blob/main/tsconfig.json):

```json
{
  "compilerOptions": {
    // Output configuration
    "target": "ES2022",           // Modern JavaScript output
    "module": "NodeNext",         // Node.js ESM modules
    "outDir": "./dist",          // Output directory
    "rootDir": "./src",          // Source directory
    
    // Source maps and declarations
    "declaration": true,          // Generate .d.ts files
    "declarationMap": true,      // Generate .d.ts.map files
    "sourceMap": true,           // Generate .js.map files
    
    // Type checking
    "strict": true,              // Enable all strict checks
    "noUnusedLocals": true,      // Error on unused variables
    "noUnusedParameters": true,  // Error on unused parameters
    "noImplicitReturns": true,   // Error on missing returns
    
    // Module resolution
    "esModuleInterop": true,     // CommonJS interop
    "resolveJsonModule": true,   // Import JSON files
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["src/**/*.test.ts"]
}
```

### Build Output Structure

```
dist/
├── bin/
│   └── phantom.js          # Executable entry point
├── cli/
│   ├── handlers/           # Compiled command handlers
│   ├── output.js          # Console output utilities
│   └── errors.js          # Error handling
├── core/
│   ├── worktree/          # Worktree operations
│   ├── process/           # Process management
│   ├── git/               # Git integration
│   └── types/             # Type definitions
└── *.d.ts, *.js.map       # Type declarations and source maps
```

## Build System Architecture

### No Bundling

Phantom intentionally avoids bundling:
- **Preserves file structure** for debugging
- **Enables tree shaking** by consumers
- **Simplifies source maps**
- **Maintains readability**

### ESM Output

The build outputs ES modules:
```javascript
// Output example
import { Result } from "../types/result.js";
export async function createWorktree(name) {
  // Implementation
}
```

### Executable Configuration

The `bin/phantom.js` file includes a shebang:
```javascript
#!/usr/bin/env node
import { program } from "commander";
// Rest of CLI implementation
```

## Build Optimization

### Development Builds

For faster development builds:

```bash
# Skip type checking (faster)
pnpm tsc --transpileOnly

# Use incremental compilation
pnpm tsc --incremental
```

### Production Optimizations

1. **Type Stripping**: Only includes runtime code
2. **Dead Code Elimination**: Unused exports removed by consumers
3. **Minification**: Not applied (preserves debugging ability)

## Package Configuration

### package.json Build Settings

```json
{
  "name": "@aku11i/phantom",
  "type": "module",              // ESM package
  "main": "./dist/index.js",     // Main entry point
  "types": "./dist/index.d.ts",  // TypeScript types
  "bin": {
    "phantom": "./dist/bin/phantom.js"
  },
  "files": [
    "dist",                      // Include all built files
    "README.md",
    "LICENSE"
  ],
  "scripts": {
    "build": "tsx build.ts",
    "typecheck": "tsc --noEmit",
    "prebuild": "pnpm typecheck"
  }
}
```

### Files Included in Package

```bash
# Check what's included in the package
npm pack --dry-run

# Output:
# dist/bin/phantom.js
# dist/cli/**/*.js
# dist/cli/**/*.d.ts
# dist/core/**/*.js
# dist/core/**/*.d.ts
# package.json
# README.md
# LICENSE
```

## Build Troubleshooting

### Common Build Issues

#### 1. Module Resolution Errors

```bash
# Error: Cannot find module './foo'
# Solution: Ensure .js extension in imports
import { foo } from "./foo.js";  // ✓ Correct
import { foo } from "./foo";     // ✗ Wrong
```

#### 2. Type Declaration Issues

```bash
# Regenerate declarations
rm -rf dist
pnpm tsc --declaration

# Check for .d.ts files
find dist -name "*.d.ts"
```

#### 3. Permission Errors

```bash
# Error: EACCES: permission denied
# Solution: Ensure build script has execute permission
chmod +x build.ts

# Or run with explicit interpreter
tsx build.ts
```

### Clean Builds

When encountering issues:

```bash
# Full clean build
rm -rf dist node_modules
pnpm install
pnpm build

# Clean TypeScript cache
rm -rf tsconfig.tsbuildinfo
```

## Continuous Integration Builds

### GitHub Actions Build

The CI pipeline builds on multiple Node versions:

```yaml
# .github/workflows/test.yml
strategy:
  matrix:
    node-version: [22, 24]

steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: ${{ matrix.node-version }}
  - run: pnpm install
  - run: pnpm build
  - run: pnpm test
```

### Build Verification

```bash
# Verify build output
node dist/bin/phantom.js version

# Test as if installed
npm link
phantom version
npm unlink
```

## Development Tools Integration

### VS Code Build Task

```json
// .vscode/tasks.json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "npm",
      "script": "build",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": ["$tsc"],
      "label": "Build Phantom"
    }
  ]
}
```

### Watch Mode Setup

For development:

```json
// .vscode/tasks.json
{
  "label": "Watch TypeScript",
  "type": "npm",
  "script": "build -- --watch",
  "problemMatcher": ["$tsc-watch"],
  "isBackground": true
}
```

## Build Performance

### Measuring Build Time

```bash
# Time the build
time pnpm build

# Verbose TypeScript timing
pnpm tsc --diagnostics
```

### Optimizing Build Speed

1. **Use Project References** (for larger projects):
   ```json
   // tsconfig.json
   {
     "references": [
       { "path": "./src/core" },
       { "path": "./src/cli" }
     ]
   }
   ```

2. **Enable Incremental Compilation**:
   ```json
   {
     "compilerOptions": {
       "incremental": true,
       "tsBuildInfoFile": ".tsbuildinfo"
     }
   }
   ```

## Future Build Improvements

### Potential Enhancements

1. **Bundle Option**: Single-file distribution with esbuild
2. **Watch Mode**: Integrated file watching
3. **Source Maps**: Inline source maps option
4. **Minification**: Optional minification for size

### Maintaining Simplicity

Any build system changes must:
- Keep zero runtime dependencies
- Maintain debugging capability
- Support standard Node.js
- Work cross-platform

## Build Artifacts

### What Gets Built

```
src/                          dist/
├── bin/                      ├── bin/
│   └── phantom.ts      →     │   └── phantom.js + .d.ts + .js.map
├── cli/                      ├── cli/
│   ├── handlers/       →     │   ├── handlers/
│   │   └── *.ts              │   │   └── *.js + .d.ts + .js.map
│   └── *.ts            →     │   └── *.js + .d.ts + .js.map
└── core/               →     └── core/
    └── **/*.ts                   └── **/*.js + .d.ts + .js.map
```

### Verification

```bash
# Verify all source files have outputs
find src -name "*.ts" -not -name "*.test.ts" | while read src; do
  js="${src/src/dist}"
  js="${js/.ts/.js}"
  [ -f "$js" ] || echo "Missing: $js"
done
```

## Summary

The Phantom build process is intentionally simple:
- **TypeScript compilation** with strict checking
- **No bundling** for better debugging
- **ESM output** for modern Node.js
- **Type declarations** for TypeScript consumers
- **Source maps** for debugging support

This approach balances simplicity, performance, and developer experience.