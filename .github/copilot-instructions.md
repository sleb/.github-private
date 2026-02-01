# Copilot instructions

## Build, test, lint
- No build/test/lint tooling is configured in this template repo (no package manager, build files, or CI configs detected), so there is no full-suite or single-test command yet.

## Architecture
- This repository is a template for GitHub Copilot custom agents.
- `README.md` documents how to use the template and where to start.
- `agents/` contains the agent definitions; each `*.agent.md` file is a standalone agent profile.

## Key conventions
- Agent files use YAML front matter with `name` and `description` (and optional `tools`) followed by Markdown instructions.
- Keep inactive examples fully commented out (see `agents/example-agent.md`) to avoid enabling them unintentionally.
- Agent definitions live under `agents/` and use the `.agent.md` filename suffix.
