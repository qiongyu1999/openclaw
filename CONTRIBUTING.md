# Contributing to OpenClaw

Thank you for your interest in contributing to OpenClaw! We're building the open-source, hackable Claude Code client together.

## Ways to Contribute

- **Bug reports** — file an issue with reproduction steps
- **Feature requests** — open a discussion or issue
- **Code contributions** — fix bugs, implement features, write tests
- **Documentation** — improve README, docs, or code comments
- **Skills/plugins** — build and share reusable workflow skills

## Development Setup

### Prerequisites

- Node.js 18+
- npm 9+
- Git

### Getting Started

```bash
# Fork and clone the repo
git clone https://github.com/YOUR_USERNAME/openclaw.git
cd openclaw

# Install dependencies
npm install

# Run tests
npm test

# Build
npm run build

# Start in dev mode
npm run dev
```

## Pull Request Process

1. **Fork** the repository and create your branch from `main`:
   ```bash
   git checkout -b feat/my-feature
   ```

2. **Write tests** for any new functionality.

3. **Ensure all tests pass**:
   ```bash
   npm test
   npm run lint
   ```

4. **Commit** using [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat: add multi-agent orchestration`
   - `fix: resolve skill timeout on slow networks`
   - `docs: update installation guide`
   - `chore: bump dependencies`

5. **Open a Pull Request** and fill out the template.

6. A maintainer will review your PR. We aim to respond within 48 hours.

## Commit Message Convention

We use [Conventional Commits](https://www.conventionalcommits.org/) to drive automated versioning and changelogs.

```
<type>(<scope>): <short summary>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`

Breaking changes: add `!` after the type, e.g. `feat!: new plugin API`

## Code Style

- TypeScript throughout
- ESLint + Prettier for formatting — run `npm run lint:fix`
- Aim for meaningful variable names and clear comments on non-obvious logic

## Issue and PR Labels

| Label | Description |
|-------|-------------|
| `good first issue` | Great for new contributors |
| `help wanted` | We'd love community help here |
| `bug` | Something isn't working |
| `enhancement` | New feature or improvement |
| `documentation` | Doc improvements |

## Community

- **Discord**: [discord.gg/openclaw](https://discord.gg/openclaw)
- **Discussions**: [GitHub Discussions](https://github.com/qiongyu1999/openclaw/discussions)

## Code of Conduct

This project follows our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
