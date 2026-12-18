# Codebase Map — kept

| Path | Purpose | Key contents |
| --- | --- | --- |
| `app/` | Tauri 2 desktop app (React 19 + TS + Vite 6 + Tailwind 4) | `src/` UI, `src-tauri/` Rust backend (SQLite FTS5 + CozoDB graph), `scripts/` (dev-linux, docker-build, mock helpers), `docker/` (release image), `vite.config.ts` (port 1420) |
| `cli/` | Headless Rust CLI daemon (`kept`) | `src/main.rs`, `src/server.rs` (axum HTTP API on 18241), `src/vault.rs` (markdown writer + dedup), `src/models.rs` (IngestPayload) |
| `mcp/` | MCP server (`kept-vault-server`) exposing vault tools to coding agents | `src/index.ts`, `src/tools/`, `tests/` (vitest, 40 tests), `bin/`, `biome.json` |
| `extension/` | Chromium MV3 browser extension | `background.js`, `platforms/` (per-provider adapters: chatgpt, claude, gemini, grok, kimi), `popup.js`, `connect.js` |
| `scripts/` | Installer scripts | `install.sh`, `install.ps1`, `install-kept-mcp.sh`, `release.sh` |
| `.claude-plugin/` | Claude plugin marketplace manifest | `marketplace.json` |

Data flow: extension → POST `/api/ingest` on `127.0.0.1:18241` (desktop app or CLI daemon) → Markdown files in vault → indexes/graph (desktop app only) / MCP tools.
