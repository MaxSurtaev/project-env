# Example

This directory shows the contract from [`SKILL.md`](../SKILL.md) applied to a small project.

## `.env.default`

Tracked in git: [`.env.default`](.env.default).

## `.env`

Local overrides for the current machine. This file is ignored by git and is not present in this repository:

```dotenv
# Local overrides for this machine
API_URL=http://localhost:8080
VERBOSE=true
WEBHOOK_SECRET=local-dev-secret
```

## Settings documentation

| Setting | Default | Description |
| --- | --- | --- |
| `API_URL` | `https://api.example.com` | Base URL of the public API |
| `PORT` | `8080` | Port the local development server listens on |
| `VERBOSE` | `false` | Enable verbose request logging |
| `WEBHOOK_SECRET` | `(secret)` | Signing key for incoming webhooks |
