---
name: Project Environment Settings
description: Manage software project settings stored in .env.default and .env. Use when configuring any software project, adding, changing, or removing a setting, wiring setup or build scripts to configuration, or updating settings documentation.
metadata:
  version: 1.0.0
---

# Project Environment Settings

When this skill is applied, a software project keeps its settings in two files at the project root:

- **`.env.default`** — tracked in git. The complete list of all settings the project supports, with a description comment and a default value for each.
- **`.env`** — NOT tracked in git. Local settings for the current machine. Contains only overrides relative to `.env.default` and secret values.

`.env.default` is also the source of truth for settings documentation.

## Value resolution

A setting's effective value is resolved in this order:

1. If `.env` exists and contains the key with a non-empty value, use that value.
2. Otherwise use the value from `.env.default`.

Additional rules:

- A missing `.env` file is normal and is equivalent to an empty one.
- Empty means nothing after `=` on the line. An empty value is never an intentional setting; it means "not set".
- Every setting must resolve to a non-empty value. If a setting is missing or empty in both files, treat it as a configuration error: report it to the user and ask for the value. Do not invent a value.
- All settings are required by contract. Optional features must use an explicit default that disables them (for example `FEATURE_X_ENABLED=false` or `LOG_LEVEL=info`), never an empty value.

## File format

Both files use a simple dotenv subset:

- One `KEY=VALUE` per line, no spaces around `=`.
- Keys are `UPPER_SNAKE_CASE`: `[A-Z][A-Z0-9_]*`.
- The value is the rest of the line, taken literally. There are no quotes, escapes, variable interpolation, `export`, or multiline values.
- Comments are whole lines starting with `#`. Inline comments are not allowed, because `#` after `=` is part of the value.
- Blank lines are allowed.
- Duplicate keys are forbidden.
- Keys and values must not have leading or trailing whitespace.
- Value conventions: booleans are exactly `true` or `false` (lowercase); numbers are plain decimal digits; paths are relative to the project root unless the description says otherwise; there is no list syntax — if a setting needs several values, use a single-line value with a delimiter stated in the description (for example, comma-separated).

In `.env.default`, every key is preceded by:

1. One or more description comment lines explaining what the setting is for and, when useful, an example value.
2. For secret settings, a marker line consisting of exactly `# secret` immediately before the key.

The marker is case-sensitive and must be the whole line. The description comment goes before the marker.

```dotenv
# Base URL of the public API
API_URL=https://api.example.com

# Signing key for incoming webhooks
# secret
WEBHOOK_SECRET=
```

## Rules

### `.env`

- Must be listed in `.gitignore` and must never be committed or tracked.
- Contains only keys that differ from their defaults, plus all secret values.
- A key equal to its default does not belong in `.env`.
- Every key in `.env` must also exist in `.env.default`.

### `.env.default`

- Contains every setting the project supports, including those currently set locally.
- Must be tracked in git and must not be ignored. Beware broad patterns such as `.env*` in `.gitignore`: verify with `git check-ignore .env.default` and add a negation (`!.env.default`) if needed.
- Secret settings have the `# secret` marker and an empty value. Real secret values are never written to `.env.default` or any other tracked file.
- Non-secret settings contain a concrete, usable default value.

### Documentation

Settings documentation (for example, a section in the project README) is derived from `.env.default` and uses a table with these columns:

```markdown
| Setting | Default | Description |
| --- | --- | --- |
| `API_URL` | `https://api.example.com` | Base URL of the public API |
| `WEBHOOK_SECRET` | `(secret)` | Signing key for incoming webhooks |
```

List every setting. For non-secret settings show the default value; for secret settings show `(secret)` instead of the value. Update the documentation in the same change whenever a setting is added, changed, or removed.

### Consuming settings

Setup scripts, build scripts, and application configuration must resolve values using the resolution order above, treat a missing `.env` as empty, and never hardcode setting values. Do not read `.env.default` directly while ignoring `.env`.

## Workflows

### Initialize a project

1. If the project already stores settings somewhere (`.env.example`, `.env.sample`, an existing `.env`, config constants), follow [Migrate existing settings](#migrate-existing-settings). Never silently delete old files.
2. Create `.env.default` with the settings the project needs, each with a description comment.
3. Create `.env` only if there are local overrides or secret values (it may be absent).
4. Ensure `.env` is listed in `.gitignore` and `.env.default` is not ignored.
5. Add the settings documentation section using the template above.

### Migrate existing settings

1. Inventory every setting the project uses and where its current value comes from.
2. Classify each setting as a shared default, a machine-specific override, or a secret.
3. Put shared defaults into `.env.default` with description comments. Put machine-specific values and secrets into `.env`. Mark secrets with `# secret` in `.env.default` and leave their defaults empty.
4. Keep `.env` to overrides only: drop entries equal to the new defaults.
5. Update code and scripts to consume settings through the contract instead of the old source.
6. Replace or remove the old settings file only after the user confirms. If it is tracked and contains secrets, flag them as exposed and follow the Security rules.
7. Update the documentation.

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
- If `.env` is tracked by git, flag it to the user and remove it from tracking (`git rm --cached .env`). Removing it from the index does not erase it from history: treat every secret in it as exposed, tell the user to rotate or revoke those secrets, and offer to clean the git history (for example with `git filter-repo`).

## Checklist before finishing

- Every key in `.env` exists in `.env.default`, and no key equals its default.
- Every setting has a description comment, and every secret has the `# secret` marker and an empty default.
- No secret value appears in any tracked file.
- `.env` is in `.gitignore` and untracked; `.env.default` is tracked and not ignored.
- Documentation matches `.env.default` and uses the table template.
- No duplicate keys, malformed lines, extended whitespace, or unsupported syntax.

Useful checks:

```sh
git check-ignore .env            # should report .env
git check-ignore .env.default    # should report nothing
git ls-files .env                # should report nothing
```
