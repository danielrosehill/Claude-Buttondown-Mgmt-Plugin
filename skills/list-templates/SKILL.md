---
name: list-templates
description: List all email templates in the local template store — name, subject, scope (global or newsletter slug), tags, last updated. Read-only.
---

# List Templates

```bash
DATA_ROOT="${CLAUDE_USER_DATA:-${XDG_DATA_HOME:-$HOME/.local/share}/claude-plugins}/buttondown-mgmt"
ls "$DATA_ROOT/templates/"*.md 2>/dev/null
```

For each file, parse the YAML frontmatter and render a compact table: name, subject, scope, tags, updated.

Optional filter: by scope (`global` only, or a specific newsletter slug). When invoked from inside `send-email`, filter to `global` plus the active newsletter.

If the templates directory is empty, tell the user to run `add-template`.
