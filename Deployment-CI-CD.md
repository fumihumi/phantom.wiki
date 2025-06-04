# CI/CD

This document covers Phantom's continuous integration and deployment pipeline, including automated testing, releases, and npm publishing.

## Overview

Phantom uses GitHub Actions for CI/CD with:
- Automated testing on every push
- Multi-version Node.js testing
- Automated npm publishing on tags
- Parallel job execution for speed
- Zero-downtime deployments

## GitHub Actions Workflow

### Main Test Workflow

Located at [.github/workflows/test.yml](https://github.com/aku11i/phantom/blob/main/.github/workflows/test.yml):

```yaml
name: Test

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm lint

  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm typecheck

  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [22, 24]
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'pnpm'
      - run: pnpm install
      - run: pnpm test
```

### Key Features

1. **Parallel Jobs**: Lint, typecheck, and test run simultaneously
2. **Matrix Testing**: Tests on Node.js 22 and 24
3. **Caching**: pnpm cache for faster installations
4. **Branch Protection**: Runs on main and PRs

## Release Workflow

### Automated npm Publishing

Located at [.github/workflows/publish.yml](https://github.com/aku11i/phantom/blob/main/.github/workflows/publish.yml):

```yaml
name: Publish to npm

on:
  push:
    tags:
      - 'v*'

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write  # For npm provenance
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: 'pnpm'
          registry-url: 'https://registry.npmjs.org'
      
      - run: pnpm install
      - run: pnpm ready  # Run all checks
      - run: pnpm build
      
      - run: npm publish --access public
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

### Release Process

1. **Version Bump**:
   ```bash
   npm version patch  # or minor, major
   ```

2. **Push with Tags**:
   ```bash
   git push origin main --tags
   ```

3. **Automated Publishing**:
   - GitHub Actions detects tag
   - Runs full test suite
   - Builds project
   - Publishes to npm

## Branch Protection

### Main Branch Rules

Configure in GitHub Settings → Branches:

1. **Require PR Reviews**:
   - At least 1 approval
   - Dismiss stale reviews
   - Review from CODEOWNERS

2. **Require Status Checks**:
   - `lint` must pass
   - `typecheck` must pass
   - `test (22)` must pass
   - `test (24)` must pass

3. **Additional Rules**:
   - Include administrators
   - Restrict force pushes
   - Require up-to-date branches

## Development Workflow

### Feature Development

```mermaid
graph LR
    A[Create Branch] --> B[Develop Feature]
    B --> C[Push Branch]
    C --> D[Open PR]
    D --> E{CI Checks}
    E -->|Pass| F[Code Review]
    E -->|Fail| B
    F -->|Approved| G[Merge to Main]
    F -->|Changes Requested| B
    G --> H[Deploy to npm]
```

### Pull Request Flow

1. **Create Feature Branch**:
   ```bash
   git checkout -b feature/new-command
   ```

2. **Develop and Test Locally**:
   ```bash
   pnpm ready  # Ensure all checks pass
   ```

3. **Push and Create PR**:
   ```bash
   git push origin feature/new-command
   # Create PR on GitHub
   ```

4. **CI Validates**:
   - Linting passes
   - Type checking passes
   - Tests pass on all Node versions

5. **Review and Merge**:
   - Code review approval
   - All checks green
   - Merge to main

## Deployment Strategy

### npm Publishing

1. **Version Management**:
   ```json
   {
     "version": "1.2.3",
     "publishConfig": {
       "access": "public",
       "registry": "https://registry.npmjs.org/"
     }
   }
   ```

2. **Pre-publish Checks**:
   ```json
   {
     "scripts": {
       "prepublishOnly": "pnpm ready"
     }
   }
   ```

3. **Package Contents**:
   ```json
   {
     "files": [
       "dist",
       "README.md",
       "LICENSE"
     ]
   }
   ```

### Semantic Versioning

Follow [SemVer](https://semver.org/):

- **Patch** (1.0.x): Bug fixes
- **Minor** (1.x.0): New features (backward compatible)
- **Major** (x.0.0): Breaking changes

Examples:
```bash
# Bug fix
npm version patch -m "fix: handle empty worktree names"

# New feature
npm version minor -m "feat: add status command"

# Breaking change
npm version major -m "feat!: change default worktree location"
```

## Environment Configuration

### Secrets Management

Required GitHub Secrets:

1. **NPM_TOKEN**:
   - Generate at npmjs.com
   - Permissions: Publish
   - Add to repo secrets

### Environment Variables

CI environment variables:

```yaml
env:
  CI: true                    # Indicates CI environment
  NODE_ENV: test             # Test environment
  FORCE_COLOR: 1             # Colored output in CI
```

## Monitoring and Notifications

### Build Status

1. **Badge in README**:
   ```markdown
   [![Test](https://github.com/aku11i/phantom/actions/workflows/test.yml/badge.svg)](https://github.com/aku11i/phantom/actions/workflows/test.yml)
   ```

2. **GitHub Status Checks**:
   - Shows on PRs
   - Shows on commits
   - Email notifications

### Failure Handling

When CI fails:

1. **Check Logs**:
   - Click failing check
   - Expand failed step
   - Review error output

2. **Common Fixes**:
   ```bash
   # Lint failures
   pnpm lint
   
   # Type errors
   pnpm typecheck
   
   # Test failures
   pnpm test -- --test-name-pattern="failing test"
   ```

3. **Re-run Jobs**:
   - Click "Re-run jobs"
   - Or push new commit

## Performance Optimization

### CI Speed Improvements

1. **Dependency Caching**:
   ```yaml
   - uses: actions/setup-node@v4
     with:
       cache: 'pnpm'
   ```

2. **Parallel Jobs**:
   - Lint, typecheck, test run simultaneously
   - Matrix strategy for Node versions

3. **Selective Testing** (future):
   ```yaml
   # Only run affected tests
   - run: pnpm test --changed
   ```

## Security Considerations

### Dependency Scanning

1. **npm Audit**:
   ```yaml
   - run: npm audit --production
   ```

2. **Dependabot**:
   ```yaml
   # .github/dependabot.yml
   version: 2
   updates:
     - package-ecosystem: "npm"
       directory: "/"
       schedule:
         interval: "weekly"
   ```

### Token Security

1. **Minimal Permissions**:
   - NPM_TOKEN: Publish only
   - GITHUB_TOKEN: Read + write PRs

2. **Token Rotation**:
   - Rotate npm tokens quarterly
   - Use short-lived tokens

## Debugging CI Issues

### Local CI Reproduction

```bash
# Run CI steps locally
act push  # Requires act tool

# Or manually:
pnpm install
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

### Common CI Problems

1. **Node Version Mismatch**:
   ```bash
   # Use same version as CI
   nvm use 24
   ```

2. **Platform Differences**:
   ```bash
   # Test on Ubuntu Docker
   docker run -it ubuntu:latest
   ```

3. **Timeout Issues**:
   ```yaml
   - run: pnpm test
     timeout-minutes: 10
   ```

## Future Improvements

### Planned Enhancements

1. **Release Automation**:
   - Automated changelog generation
   - GitHub release creation
   - Version bump automation

2. **Advanced Testing**:
   - OS matrix (Windows, macOS)
   - Performance benchmarks
   - Integration tests

3. **Deployment Features**:
   - Canary releases
   - Beta channel
   - Rollback capability

### CI/CD Best Practices

1. **Keep It Fast**: Under 5 minutes total
2. **Fail Fast**: Quick feedback on errors
3. **Reproducible**: Same locally and in CI
4. **Secure**: Minimal permissions
5. **Monitored**: Track success rates

## Troubleshooting

### CI Debugging Commands

```bash
# Debug GitHub Actions locally
act -l  # List workflows
act -j test  # Run test job

# Check workflow syntax
actionlint .github/workflows/*.yml

# Validate package.json
npm pack --dry-run
```

### Getting Help

1. **Check Actions Tab**: View logs and errors
2. **GitHub Status**: Check for platform issues
3. **Community**: Ask in issues/discussions

## Summary

Phantom's CI/CD pipeline ensures:
- **Quality**: All code is tested and validated
- **Compatibility**: Works on supported Node versions
- **Automation**: Releases are consistent and reliable
- **Speed**: Fast feedback for developers
- **Security**: Secure token handling and scanning

The pipeline supports rapid development while maintaining high quality standards.