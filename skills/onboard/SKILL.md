---
name: onboard
description: First-run setup for buttondown-mgmt. Captures the user's Buttondown API key reference, the local user directory for drafts and exports, and clones the official Buttondown docs into the local cache for offline lookup.
---

# Onboard

Run on first use, or when the user wants to reconfigure the plugin.

## Data locations

Resolve the plugin data root:

```bash
DATA_ROOT="${CLAUDE_USER_DATA:-${XDG_DATA_HOME:-$HOME/.local/share}/claude-plugins}/buttondown-mgmt"
mkdir -p "$DATA_ROOT/cache/docs" "$DATA_ROOT/data" "$DATA_ROOT/state"
```

Config goes in `$DATA_ROOT/config.json`. **Never** write config to `~/.claude/`.

## Steps

1. **API key** — ask the user where their Buttondown API key lives. Prefer a 1Password reference (`op://...`) over storing the raw key. Save the reference (not the key) to `config.json` under `api_key_ref`.
2. **User directory** — ask for a path where drafts, sent archives, and subscriber exports should live. Suggest `~/Documents/Buttondown/` or a path under `~/repos/`. Create it if missing. Save to `config.json` under `user_dir`.
3. **Docs cache** — invoke the `refresh-docs` skill to clone `https://github.com/buttondown/docs` into `$DATA_ROOT/cache/docs/`.
4. **Verify CLI (optional)** — check whether the `buttondown` CLI (`https://github.com/buttondown/cli`) is installed. If not, note the install command but don't force install.
5. **Confirm** — print the resolved paths and what was configured.

## config.json shape

```json
{
  "api_key_ref": "op://Personal/Buttondown/api_key",
  "user_dir": "/home/<user>/Documents/Buttondown",
  "docs_cache": "<DATA_ROOT>/cache/docs",
  "docs_last_refresh": "2026-04-29T00:00:00Z"
}
```
