# Kept (brianbebel/kept) — Agent Guidance

Kept saves AI conversations (ChatGPT, Claude, Gemini, Grok, Kimi) as local Markdown files and gives you a desktop app to search, browse, and reuse them. Archive lives under `~/.kept/` (desktop app) or `~/.kept-cli/vault/` (headless CLI).

## Stack

| Component | Stack | Location |
| --- | --- | --- |
| Desktop app | Tauri 2 + React 19 + TypeScript + Vite 6 + Tailwind 4 | `app/` (frontend) + `app/src-tauri/` (Rust backend) |
| Headless CLI daemon | Rust (axum, tokio) | `cli/` |
| MCP server | TypeScript (Node >=20, MCP SDK, vitest, biome) | `mcp/` |
| Browser extension | Plain JS (Chromium MV3) | `extension/` |

No external services required (no DB, no Redis). SQLite/CozoDB indexing is only inside the Tauri desktop app.

## Commands

```bash
# MCP server — check, test, build
cd mcp && npm install
npm run check        # tsc --noEmit && biome check .
npm test             # vitest run (40 tests)
npm run build        # tsc

# CLI daemon — build and run (needs Rust: rustup, stable)
cd cli && cargo build
./target/debug/kept daemon          # listens on 127.0.0.1:18241

# Desktop app frontend dev server (Tauri dev port)
cd app && npm install
npm run dev          # vite on http://localhost:1420

# Desktop app full Tauri dev — needs GUI/webkit2gtk system libs; untested in sandbox: TODO(confirm)
npm run tauri:dev:linux
```

## Key ports / endpoints

- `127.0.0.1:18241` — CLI/daemon HTTP API (shared with the Tauri app). `GET /api/ping` (no auth, discovery). `GET /api/extension_ping`. `POST /api/ingest` (requires `Authorization: Bearer <token>`; token in `~/.kept-cli/token`, served via `GET /connect`). `GET /connect` — token handoff page for the extension.
- `1420` — Vite dev server (Tauri convention port, set in `app/vite.config.ts`).

## Codebase map

See `.obvious/codebase-map.md`.

## Local verification (what "healthy" looks like)

1. `cd mcp && npm run check && npm test` — all green (40/40).
2. `cd cli && cargo build` — compiles clean.
3. Start `kept daemon`, `curl 127.0.0.1:18241/api/ping` → `{"app":"kept","status":"ok","variant":"cli",...}`.
4. `cd app && npm run dev` → HTTP 200 on `http://localhost:1420/`.
5. Primary flow: POST a conversation to `/api/ingest` with the bearer token; verify a markdown file appears under `~/.kept-cli/vault/<platform>/` with YAML frontmatter.

## Environment

No required env vars or secrets. The daemon generates its own auth token on first run (`~/.kept-cli/token`). Docker is not available in this sandbox; no Compose file exists.

## Sandbox snapshot

- Snapshot ID: `bpboqufdmperrpfsyx5m:default`
- Captured: 2026-12-18T04:45:39Z (ISO-8601) at repo commit `c81d59f956fad8579f9b937ea01fb7cef2b2f2a1` (main)
- State included: Rust stable via rustup (`~/.cargo/bin`), node_modules for `app/` and `mcp/`, built CLI binary at `cli/target/debug/kept`.
