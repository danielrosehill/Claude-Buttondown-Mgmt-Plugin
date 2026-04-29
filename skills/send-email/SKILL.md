---
name: send-email
description: Create a draft or send a Buttondown email from a local markdown file in the user directory. Confirms with the user before any send — sends are not reversible.
---

# Send Email

## Steps

1. **Source file** — accept a path; default to picking from `user_dir` in config.json.
2. **Docs lookup** — run `docs-lookup` for the create-email endpoint and the publish/send semantics. Confirm current required fields (subject, body, status values like `draft` / `scheduled` / `about_to_send`).
3. **Show the user the resolved payload** — subject, body preview (first 30 lines), audience/segments, scheduled time if any.
4. **Confirm before send.** If status is `draft`, proceed. If status implies an actual send, require explicit user confirmation in this turn — don't assume prior approval covers a new send.
5. **Call the API** with the API key resolved from 1Password.
6. **Archive** — write the request payload + response to `user_dir/sent/<date>-<slug>.json` for audit.

Sends fan out to the subscriber list and cannot be unsent. Treat as a high-blast-radius action.
