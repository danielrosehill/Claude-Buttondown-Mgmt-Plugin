---
name: list-newsletters
description: List all Buttondown newsletters registered with the plugin — slug, display name, user directory, and which one is the default. Read-only; use when the user asks "which newsletters are configured" or to look up a slug before invoking another skill.
---

# List Newsletters

```bash
DATA_ROOT="${CLAUDE_USER_DATA:-${XDG_DATA_HOME:-$HOME/.local/share}/claude-plugins}/buttondown-mgmt"
jq '.newsletters' "$DATA_ROOT/config.json"
```

Render as a compact table: slug, name, user_dir, default. Do **not** print API key references — they are pointers, not secrets, but also not relevant to a list view.

If `config.json` doesn't exist, tell the user to run `onboard` first.
