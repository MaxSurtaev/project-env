# ENV project settings

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![OpenCode skill](https://img.shields.io/badge/OpenCode-skill-3b82f6.svg)](https://opencode.ai/docs/skills)
[![Version](https://img.shields.io/github/v/tag/MaxSurtaev/project-env?label=version)](https://github.com/MaxSurtaev/project-env/tags)
[![Validate](https://github.com/MaxSurtaev/project-env/actions/workflows/validate.yml/badge.svg)](https://github.com/MaxSurtaev/project-env/actions/workflows/validate.yml)

An [OpenCode](https://opencode.ai) skill that defines a single convention for storing project settings, so AI agents apply the same rules in every software project.

## Overview

The full contract lives in [`SKILL.md`](SKILL.md). In short, the agent keeps project settings in two files at the project root:

- **`.env.default`** — tracked in git. The complete list of all settings, each with a description comment and a default value. It is also the source of truth for settings documentation.
- **`.env`** — not tracked in git. Local settings for the current machine, containing only overrides and secret values.

When a setting is resolved, a non-empty value in `.env` wins; otherwise the value from `.env.default` is used. A missing `.env` is normal. Every setting must resolve to a non-empty value; if a setting is missing or empty in both files, it is treated as a configuration error.

The skill covers:

- the exact file format (a simple `KEY=VALUE` subset with no interpolation or multiline values);
- the resolution order and value conventions;
- how to initialize a project, migrate existing settings, and add, change, and remove settings;
- marking secrets with a `# secret` comment in `.env.default`, with defaults left empty and real values stored only in `.env`;
- keeping settings documentation in sync with `.env.default`;
- security rules: never commit `.env`, never copy secrets into tracked files or logs, and what to do if a secret leaks into git history.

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

A complete reference project is in [`examples/`](examples/README.md).

## Installation

Clone the repository first:

```sh
git clone https://github.com/MaxSurtaev/project-env.git
cd project-env
```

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

Option 3 — symlink the file to keep it updated from the cloned repository:

```sh
mkdir -p ~/.config/opencode/skills
ln -sf "$PWD/SKILL.md" ~/.config/opencode/skills/project-env.md
```

OpenCode discovers global skills in `~/.config/opencode/skills` automatically; no restart is needed.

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
| [`examples/`](examples/README.md) | Reference example of the contract applied to a small project. |
| [`.gitignore`](.gitignore) | Prevents local `.env` files from being committed. |
| [`.github/workflows/validate.yml`](.github/workflows/validate.yml) | CI checks for the skill frontmatter and the example settings. |

## Contributing

Issues and pull requests are welcome. Please keep the contract in [`SKILL.md`](SKILL.md), the example in [`examples/`](examples/README.md), and the description in this README in sync. CI validates the skill frontmatter, the example settings format, and that no `.env` file is tracked.

## License

This project is licensed under the MIT License. See [`LICENSE`](LICENSE) for details.
