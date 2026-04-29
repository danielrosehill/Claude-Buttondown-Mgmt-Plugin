# Buttondown Mgmt — Claude Code Plugin

Manage [Buttondown](https://buttondown.com) newsletters from Claude Code. The official [Buttondown docs](https://github.com/buttondown/docs) are cloned locally and treated as the canonical source of truth for every API/CLI question — no relying on stale training data.

## Skills

- `onboard` — first-run setup: API key reference (1Password), user directory, initial docs clone
- `refresh-docs` — pull latest `buttondown/docs` into the local cache
- `docs-lookup` — query the cached docs before any API call or answer
- `cli-reference` — wrapper notes for the official [Buttondown CLI](https://github.com/buttondown/cli)
- `list-emails` — list drafts / scheduled / sent emails via the API
- `send-email` — create a draft or send a newsletter from a local markdown file (with confirmation)

## Data locations

The plugin stores config, cache, and state under:

```
${CLAUDE_USER_DATA:-${XDG_DATA_HOME:-$HOME/.local/share}/claude-plugins}/buttondown-mgmt/
├── config.json         # API key reference + user directory pointer
├── cache/docs/         # cloned buttondown/docs (canonical reference)
├── data/
└── state/
```

User-owned content (drafts, sent archives, subscriber exports) lives in a path the user picks during `onboard` — typically `~/Documents/Buttondown/` — never inside the plugin install directory.

## Installation

```bash
claude plugins marketplace add danielrosehill/Claude-Code-Plugins
claude plugins install buttondown-mgmt@danielrosehill
```

Then invoke `onboard` to configure.

## References

- [buttondown/docs](https://github.com/buttondown/docs) — official documentation (cached as canonical source)
- [buttondown/cli](https://github.com/buttondown/cli) — official CLI
- [The-Focus-AI/buttondown-skill](https://github.com/The-Focus-AI/buttondown-skill) — prior-art Claude skill

## License

MIT
