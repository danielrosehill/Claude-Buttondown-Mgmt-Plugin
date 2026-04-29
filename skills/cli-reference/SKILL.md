---
name: cli-reference
description: Reference and lightweight wrapper for the official Buttondown CLI (github.com/buttondown/cli). Use when the user prefers CLI operations over raw API calls — sending drafts, listing subscribers, managing emails from the terminal.
---

# CLI Reference

Upstream: https://github.com/buttondown/cli

## Detect

```bash
command -v buttondown >/dev/null && buttondown --version
```

If not installed, point the user at the upstream README for install instructions (it changes — don't hardcode here).

## Auth

The CLI reads the API key from the env var documented upstream. Resolve from the 1Password reference stored in `config.json`:

```bash
export BUTTONDOWN_API_KEY="$(op read "$(jq -r .api_key_ref "$DATA_ROOT/config.json")")"
```

## Usage

Before constructing any CLI invocation, consult the cached docs (`docs-lookup` skill) for current command syntax — the CLI evolves.

Common operations the user is likely to ask for:
- List recent emails / drafts
- Create a draft from a local markdown file in `user_dir`
- Send a draft
- List or export subscribers
