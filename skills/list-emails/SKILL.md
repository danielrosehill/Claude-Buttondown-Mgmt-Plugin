---
name: list-emails
description: List recent Buttondown emails (drafts, scheduled, sent) via the Buttondown API. Grounds the request shape in the locally cached docs before calling.
---

# List Emails

## Steps

1. Run `docs-lookup` for the emails endpoint to confirm current path, query params, and response shape.
2. Resolve the API key from `config.json` (`api_key_ref` → `op read`).
3. `curl` the emails endpoint with `Authorization: Token <key>`.
4. Render a compact table: subject, status, scheduled/sent date, ID.

If the user wants to filter (drafts only, sent in last N days, etc.), translate to the documented query params — don't invent params.
