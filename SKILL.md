---
name: Project Environment Settings
description: Manage software project settings stored in .env.default and .env. Use when configuring any software project, adding, changing, or removing a setting, wiring setup or build scripts to configuration, or updating settings documentation.
---

# Project Environment Settings

Every software project keeps its settings in two files at the project root:

- **`.env.default`** -- tracked in git. The complete list of all settings the project supports, with a description comment and a default value for each.
- **`.env`** -- NOT tracked in git. Local settings for the current machine. Contains only overrides.

`.env.default` is also the source of truth for settings documentation.

## Value resolution

A setting's effective value is resolved in this order:

1. If the key is present in `.env` with a non-empty value, use that value.
2. Otherwise use the value from `.env.default`.

Empty means nothing after `=` on the line. An empty value is never an intentional setting; it means "not set". If a setting resolves to empty or is missing from both files, treat it as a configuration error: report it to the user and ask for the value. Do not invent a value.

## File format

Both files use a simple dotenv subset:

- One `KEY=VALUE` per line, no spaces around `=`.
- Keys are `UPPER_SNAKE_CASE`: `[A-Z][A-Z0-9_]*`.
- The value is the rest of the line, taken literally. There are no quotes, escapes, variable interpolation, `export`, or multiline values.
- Comments are whole lines starting with `#`. Inline comments are not allowed, because `#` after `=` is part of the value.
- Blank lines are allowed.
- Duplicate keys are forbidden.

In `.env.default`, every key is preceded by:

1. A description comment explaining what the setting is for and, when useful, an example value.
2. For secret settings, a marker line consisting of exactly `# secret` immediately before the key.

```dotenv
# Base URL of the public API
API_URL=https://api.example.com

# Signing key for incoming webhooks
# secret
WEBHOOK_SECRET=
```

## Rules

### `.env`

- Must be listed in `.gitignore` and must never be committed.
- Contains only keys that differ from their defaults, plus secret values. A key equal to its default does not belong in `.env`.
- Every key in `.env` must also exist in `.env.default`.

### `.env.default`

- Contains every setting the project supports, including those currently set locally.
- Secret settings have the `# secret` marker and an empty value. Real secret values are never written to `.env.default` or any other tracked file.
- Non-secret settings contain a usable default value.

### Documentation

Settings documentation (for example, a table in the project README) is generated from `.env.default` and lists every non-secret setting: key, default value, and description. Secret settings are listed by key and description only, with no value. Update the documentation in the same change whenever a setting is added, changed, or removed.

### Consuming settings

Setup scripts, build scripts, and application configuration must resolve values using the resolution order above. Do not hardcode setting values in scripts or source code, and do not read `.env.default` directly while ignoring `.env`.

## Workflows

### Initialize a project

1. If the project already stores settings in another file (`.env.example`, `.env.sample`, config constants), propose migrating them to `.env.default` and `.env` instead of silently deleting the old file.
2. Create `.env.default` with the settings the project needs, each with a description comment.
3. Create `.env` with local overrides only (it may start empty).
4. Ensure `.env` is listed in `.gitignore`.
5. Add the settings section to the project documentation.

### Add a new setting

1. Find the setting's actual value on the current machine. Document it with a description comment.
2. If the setting is not a secret, add the key to `.env.default` with the current machine value as its initial default.
   - If the current value is machine-specific (absolute path, hostname, local port) or otherwise unsuitable as a shared default, tell the user and choose a portable default with them.
   - Add an override to `.env` only when the local value must differ from the default just written.
3. If the setting is a secret, add the key to `.env.default` with the `# secret` marker and an empty value, and write the actual value to `.env` only.
4. Update the documentation.

### Change a setting

- Change the local value: edit `.env` only. If the new local value equals the default in `.env.default`, remove the key from `.env` instead.
- Change the default for everyone: edit `.env.default` only, and reconsider existing `.env` overrides that now equal the default.
- Update the documentation if the description or default changed.

### Remove a setting

Remove the key (and its comments) from both files, remove it from the documentation, and update any code that reads it. Confirm with the user before removing a setting that is still referenced.

## Security

- Never commit `.env`, show its full contents, or copy secret values into `.env.default`, documentation, logs, build artifacts, or examples.
- Read `.env` only for the keys you need. Show non-secret values when relevant, but redact secret values in any output.
- If `.env` is tracked by git, flag it to the user and remove it from tracking (`git rm --cached .env`) before continuing.

## Checklist before finishing

- Every key in `.env` exists in `.env.default`.
- Every setting has a description comment, and every secret has the `# secret` marker and an empty default.
- No secret value appears in any tracked file.
- `.env` is in `.gitignore` and untracked.
- Documentation matches `.env.default`.
- No duplicate keys, malformed lines, or unsupported syntax.
