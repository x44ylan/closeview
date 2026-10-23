# CloseView — Harness Explorer

Local session, skill, and MCP inspection for OpenCode, Codex, and Claude Code.

## Run

```bash
npm ci
npm run build
go build -o closeview ./cmd/closeview
./closeview serve --open
```

Listens on `127.0.0.1:3434`.

| Source | Default | Override |
| --- | --- | --- |
| OpenCode sessions | `~/.local/share/opencode/opencode.db` | `CLOSEVIEW_OPENCODE_DB` |
| OpenCode skills/config | `~/.config/opencode` | `CLOSEVIEW_OPENCODE_CONFIG_HOME` |
| Codex | `$CODEX_HOME` or `~/.codex` | `CLOSEVIEW_CODEX_HOME`, `CLOSEVIEW_CODEX_BIN` |
| Claude sessions/skills | `~/.claude` | `CLOSEVIEW_CLAUDE_HOME` |
| Claude MCP config | `~/.claude.json` | `CLOSEVIEW_CLAUDE_CONFIG_FILE` |

For OpenCode v2 deletion, set `CLOSEVIEW_OPENCODE_URL` and either
`CLOSEVIEW_OPENCODE_PASSWORD` or `CLOSEVIEW_OPENCODE_PASSWORD_FILE`.

Session deletion is explicit and permanent. All other views are read-only;
MCP credential values are never returned.

## Docker

```bash
npm ci
npm run build
CLOSEVIEW_HOST="$(tailscale ip -4)" docker compose up -d --build
```

## Legacy imports

```bash
closeview import [path] [--source auto] [--title title] [--force]
closeview list [--search query]
closeview select
closeview show [session_id]
closeview export [session_id...] [--format html|json] [--out path]
```

Use `CLOSEVIEW_DB` or `--db` to override the legacy database location.

## Development

```bash
npm ci
npm run typecheck
npm run build
go test ./...
go build -o /tmp/closeview ./cmd/closeview
```
