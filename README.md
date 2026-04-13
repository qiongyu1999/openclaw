<div align="center">

# 🦀 OpenClaw

**The open-source, hackable Claude Code client**

[![CI](https://github.com/qiongyu1999/openclaw/actions/workflows/ci.yml/badge.svg)](https://github.com/qiongyu1999/openclaw/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/qiongyu1999/openclaw)](https://github.com/qiongyu1999/openclaw/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[**Features**](#features) · [**Installation**](#installation) · [**Quick Start**](#quick-start) · [**Contributing**](#contributing) · [**Roadmap**](#roadmap)

</div>

---

## What is OpenClaw?

OpenClaw is a fully open-source, extensible client for [Claude Code](https://claude.ai/code) — built for developers who want full control over their AI-assisted coding environment.

While Claude Code is powerful out of the box, OpenClaw lets you:

- **Build custom workflows** with a rich plugin/skill system
- **Automate multi-agent pipelines** — spawn, coordinate, and monitor AI agents
- **Integrate with your stack** — GitHub, Linear, Slack, Jira, and more
- **Self-host and extend** — everything is open, hackable, and yours

> Think of OpenClaw as the Neovim to Claude Code's Vim.

---

## Features

- **Multi-agent orchestration** — coordinate fleets of AI agents on complex tasks
- **Skill system** — install, author, and share reusable AI workflow skills
- **Project context** — persistent memory and project awareness across sessions
- **Extensible UI** — headless-first design; works in terminal, IDE, or web
- **Real-time collaboration** — share agent sessions with your team
- **Audit trail** — every run logged, reproducible, and reviewable

---

## Installation

### npm / npx

```bash
npx openclaw
```

### Homebrew (macOS)

```bash
brew install qiongyu1999/tap/openclaw
```

### From source

```bash
git clone https://github.com/qiongyu1999/openclaw.git
cd openclaw
npm install
npm run build
npm link
```

**Requirements:** Node.js 18+, npm 9+

---

## Quick Start

```bash
# Initialize OpenClaw in your project
openclaw init

# Start an interactive session
openclaw chat

# Run a skill
openclaw skill run commit

# Spawn an agent
openclaw agent spawn --role engineer --task "Refactor auth module"
```

---

## Roadmap

| Status | Feature |
|--------|---------|
| ✅ | Core CLI framework |
| ✅ | Skill system |
| 🚧 | Multi-agent orchestration |
| 🚧 | Web UI |
| 📋 | Plugin marketplace |
| 📋 | Team collaboration |
| 📋 | Self-hosted server mode |

---

## Contributing

We love contributions! OpenClaw is built by and for the developer community.

- Read our [Contributing Guide](CONTRIBUTING.md)
- Check out [good first issues](https://github.com/qiongyu1999/openclaw/labels/good%20first%20issue)
- Join the discussion on [Discord](https://discord.gg/openclaw)

---

## License

MIT © [OpenClaw Contributors](https://github.com/qiongyu1999/openclaw/graphs/contributors)
