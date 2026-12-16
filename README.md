# ENV project settings

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![OpenCode skill](https://img.shields.io/badge/OpenCode-skill-3b82f6.svg)](https://opencode.ai/docs/skills)

An [OpenCode](https://opencode.ai) skill that defines a single convention for storing project settings, so AI agents apply the same rules in every software project.

## Overview

The skill instructs the agent to keep project settings in two files at the project root:

- **`.env.default`** — tracked in git. The complete list of all settings, each with a description comment and a default value. It is also the source of truth for settings documentation.
- **`.env`** — not tracked in git. Local settings for the current machine, containing only overrides.

When a setting is resolved, a non-empty value in `.env` wins; otherwise the value from `.env.default` is used. If a setting is missing or empty in both files, it is treated as a configuration error.

The skill covers:

- the exact file format (a simple `KEY=VALUE` subset with no interpolation or multiline values);
- the resolution order;
- how to initialize a project and add, change, and remove settings;
- marking secrets with a `# secret` comment in `.env.default`, with defaults left empty and real values stored only in `.env`;
- keeping settings documentation in sync with `.env.default`;
- security rules: never commit `.env`, never copy secrets into tracked files or logs.

## Example

`.env.default` (tracked in git):

```dotenv
# Base URL of the public API
API_URL=https://api.example.com

# Signing key for incoming webhooks
# secret
WEBHOOK_SECRET=
```

`.env` (local, ignored by git):

```dotenv
# Local overrides for this machine
API_URL=http://localhost:8080
WEBHOOK_SECRET=local-dev-secret
```

## Installation

The skill is a single Markdown file and is installed globally, so it is available in every project.

Option 1 — as a directory skill:

```sh
mkdir -p ~/.config/opencode/skills/project-env
cp SKILL.md ~/.config/opencode/skills/project-env/SKILL.md
```

Option 2 — as a flat skill file:

```sh
mkdir -p ~/.config/opencode/skills
cp SKILL.md ~/.config/opencode/skills/project-env.md
```

OpenCode discovers global skills in `~/.config/opencode/skills` automatically; no restart is needed. You can also symlink the file instead of copying it to keep it updated from this repository.

## Usage

Once installed, the skill is advertised to the agent automatically when a task involves project configuration, build setup, or settings documentation. You can also load it explicitly by its ID `project-env`.

## Requirements

- [OpenCode](https://opencode.ai) with skill support (see the [skills documentation](https://opencode.ai/docs/skills)).

## Repository structure

| File | Purpose |
| --- | --- |
| [`SKILL.md`](SKILL.md) | The skill itself: contract, rules, and workflows for the agent. |
| [`README.md`](README.md) | Project overview and installation instructions. |
| [`LICENSE`](LICENSE) | MIT license. |

## Contributing

Issues and pull requests are welcome. Please keep the contract in [`SKILL.md`](SKILL.md) and the description in this README in sync.

## License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE) for details.
