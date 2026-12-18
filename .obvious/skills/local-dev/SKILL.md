---
name: local-dev
---

# local-dev — Kept onboarding record (2026-12-18)

Stack is three independent components; no DB or external services needed.

## Setup steps that worked

1. **Toolchain**: Node 20 preinstalled. Rust was missing — installed via
   `curl https://sh.rustup.rs | sh -s -- -y --profile minimal` (~2 min). Docker is NOT available in this sandbox; nothing needs it.
2. **MCP server**: `cd mcp && npm install && npm run check && npm test` — 40/40 vitest tests pass, tsc + biome clean.
3. **CLI**: `cd cli && cargo build` (dev profile ~25 s once deps cached). Run `./target/debug/kept daemon` → listens on `127.0.0.1:18241`, writes vault to `~/.kept-cli/vault/`.
4. **Desktop app frontend**: `cd app && npm install && npm run dev` → Vite on `http://localhost:1420` (not the default 5173 — Tauri convention port from `app/vite.config.ts`).
5. **Full Tauri desktop dev** was NOT run — `tauri dev` needs webkit2gtk/GUI libs not present in the sandbox. Verify before claiming: TODO(confirm).

## Primary flow (verified end-to-end)

1. `curl 127.0.0.1:18241/api/ping` → `{"app":"kept","status":"ok","variant":"cli","version":"0.1.0"}` (no auth).
2. Auth token: generated on first daemon start at `~/.kept-cli/token`.
3. `POST /api/ingest` with `Authorization: Bearer <token>` and an `IngestPayload`
   (schema in `cli/src/models.rs`: conversation_id, platform, title, model,
   messages[{role, content, timestamp}], created_at/updated_at).
4. Response: `{"status":"ok","file_path":"~/.kept-cli/vault/chatgpt/<date>_<slug>.md","skipped":false}`; file contains YAML frontmatter + rendered transcript.

## Gotchas

- `/api/ingest` without the bearer token → 401 `invalid or missing auth token`. `/api/ping` is the only unauthenticated endpoint.
- Re-ingesting the identical payload returned `skipped:false` in our run; content-hash dedup may key off `updated_at`. If dedup matters, investigate `cli/src/vault.rs` first: TODO(confirm).
- The desktop app's SQLite/CozoDB indexing only exists in the Tauri backend — the CLI daemon writes plain markdown only.
