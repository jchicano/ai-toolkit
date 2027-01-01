# AI Toolkit

**Last Updated:** 2027-01-02

A curated, growing collection of AI tools, agent harnesses, skills, plugins, and resources. It started as a single gist documenting a Claude Code setup and is now organized into a browsable repository. The `catalog/` holds public, curated resources by category; `claude-code/` documents a full Claude Code harness (plugins, skills, tools, commands).

## Directory map

```
ai-toolkit/
├── README.md                  # This index
├── catalog/                   # Curated public resources by category
│   ├── README.md              # Catalog index
│   ├── orchestration.md
│   ├── design.md
│   ├── gateways.md
│   ├── browser-testing.md
│   ├── skill-management.md
│   ├── marketing.md
│   ├── diagrams.md
│   ├── launch.md
│   ├── context.md
│   ├── simulation.md
│   ├── reverse-engineering.md
│   ├── security.md
│   ├── osint.md
│   ├── agent-infrastructure.md
│   ├── personal-assistants.md
│   ├── media.md
│   ├── dev-utilities.md
│   └── career.md
├── claude-code/               # Claude Code harness reference
│   ├── README.md
│   ├── harness.md
│   ├── plugins.md
│   ├── skills.md
│   ├── tools.md
│   ├── system-requirements.md
│   ├── quick-commands.md
│   └── installation-sources.md
└── personal/                  # Machine-specific notes (keep private data out of public pushes)
```

## Table of contents

### Catalog
- [Overview](catalog/README.md)
- [AI Agent Orchestration & Routing](catalog/orchestration.md)
- [Frontend & Design Tools](catalog/design.md)
- [AI Gateways](catalog/gateways.md)
- [Browser & Testing](catalog/browser-testing.md)
- [Skill Management](catalog/skill-management.md)
- [Marketing & Growth](catalog/marketing.md)
- [Diagrams & Visualization](catalog/diagrams.md)
- [Launch & Sharing](catalog/launch.md)
- [Context & Codebase Packing](catalog/context.md)
- [Multi-Agent Simulation & Prediction](catalog/simulation.md)
- [Reverse Engineering & Binary Analysis](catalog/reverse-engineering.md)
- [Security & Pentesting](catalog/security.md)
- [OSINT & Internet Discovery](catalog/osint.md)
- [Agent Infrastructure & Services](catalog/agent-infrastructure.md)
- [Self-hosted Personal AI Assistants](catalog/personal-assistants.md)
- [Media & Voice](catalog/media.md)
- [Dev Utilities (GitHub URL tricks)](catalog/dev-utilities.md)
- [Career & Job Search](catalog/career.md)

### Claude Code harness
- [Overview](claude-code/README.md)
- [Harness reference](claude-code/harness.md)
- [Plugins](claude-code/plugins.md)
- [Skills](claude-code/skills.md)
- [Tools](claude-code/tools.md)
- [System requirements](claude-code/system-requirements.md)
- [Quick commands](claude-code/quick-commands.md)
- [Installation sources](claude-code/installation-sources.md)

## How to use

- Browse [`catalog/`](catalog/README.md) to discover tools by category.
- Use `claude-code/` as a reference to reproduce or extend a Claude Code setup.
- To add a resource, append a bullet to the matching catalog file using the format:
  ``- **[Name](url)** — short description. Install: `command` `` (install line optional).

## Provenance

Originally migrated from the gist [Claude Code Harness](https://gist.github.com/jchicano/e19ebc7bf6df73e61d41cb7b6ddf754d) (last updated there 2026-09-22).
