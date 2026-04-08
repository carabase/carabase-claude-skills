# carabase-claude-skills

An [MCP](https://modelcontextprotocol.io/) server that connects [Claude Desktop](https://claude.ai/download) to your self-hosted [Carabase](https://github.com/carabase/carabase-host) instance. **6 canonical retrieval tools + 15 host-domain tools** for managing daily notes, tasks, knowledge graph, folios, artifacts, and memories — all from Claude's chat interface.

## What's new in v0.2.0

- **Canonical `carabase_*` retrieval surface.** The six retrieval tools (`carabase_search_semantic`, `carabase_search_graph`, `carabase_query_metadata`, `carabase_find_entity_candidates`, `carabase_route_and_execute`, `carabase_verify_hypothesis`) are now thin pass-throughs to the host's [`@carabase/mcp-server`](https://github.com/carabase/carabase-host/blob/main/CLAUDE.md) package. Scoring, hint repair, compaction and FLARE verification all live on the host — see [carabase-host CLAUDE.md](https://github.com/carabase/carabase-host/blob/main/CLAUDE.md) for the full surface.
- **Doctor-RAG hint trailers.** Empty-state and error responses from the canonical tools include `[hint: …]` and `[trace: …]` trailers. These survive round-trip — **do not filter them from agent output**; they exist so the agent can self-correct without replanning.
- **Lazy artifact resources.** Tool results now return `carabase://artifact/<id>` resource URIs instead of inlining bodies. Claude reads them on demand via `resources/read` (registered as the `carabase-artifact` resource template).
- **`carabase_verify_hypothesis` (Phase 15).** FLARE-style claim check with verdicts of `corroborated` / `contradicted` / `mixed` / `inconclusive` plus the supporting/contradicting evidence chunks.
- **Deprecated aliases.** `search_semantic` and `query_graph` still work but are marked DEPRECATED and forward to the canonical tools. They will be removed in v0.3.0.

## Prerequisites

- **Node.js 22+**
- A running **Carabase Host** instance ([carabase-host](https://github.com/carabase/carabase-host))
- **Claude Desktop** installed

## Quick Start

### 1. Clone and build

```bash
git clone https://github.com/carabase/carabase-claude-skills.git
cd carabase-claude-skills
npm install
npm run build
```

This produces `dist/claude-mcp.cjs` — the MCP server that Claude Desktop will spawn.

### 2. Find your Workspace ID

```bash
psql postgresql://localhost:5432/carabase -c "SELECT id FROM workspaces LIMIT 1;" -t
```

Copy the UUID (e.g. `42b815b2-bd1b-4e35-82a7-fd1d3b111ece`).

### 3. Configure Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "carabase": {
      "command": "node",
      "args": ["/ABSOLUTE/PATH/TO/carabase-claude-skills/dist/claude-mcp.cjs"],
      "env": {
        "CARABASE_HOST": "http://localhost:3000",
        "CARABASE_WORKSPACE_ID": "YOUR-WORKSPACE-UUID"
      }
    }
  }
}
```

Replace `/ABSOLUTE/PATH/TO/` with the actual path to where you cloned this repo.

### 4. Restart Claude Desktop

Quit and reopen Claude Desktop. Click the **plug icon** in the chat input — you should see "carabase" listed with all tools available.

## Available Tools

### Canonical retrieval (forwarded to the host's `@carabase/mcp-server`)

| Tool | Description |
|---|---|
| `carabase_search_semantic` | Vector similarity search; returns `carabase://artifact/<id>` URIs |
| `carabase_search_graph` | Entity lookup with optional `depth` (1–3) |
| `carabase_query_metadata` | Filtered search by tags / dates / source / entity |
| `carabase_find_entity_candidates` | Multi-strategy entity name resolver |
| `carabase_route_and_execute` | Phase I router — auto-picks strategies for a NL query |
| `carabase_verify_hypothesis` | FLARE-style claim verification with verdict + evidence |

Legacy `search_semantic` and `query_graph` are kept as **DEPRECATED** aliases and will be removed in v0.3.0.

### Host-domain tools

| Tool | Category | Description |
|---|---|---|
| `list_entities` | Knowledge Graph | Browse entities by type |
| `list_folios` | Folios | Browse project collections |
| `read_folio_map` | Folios | Get folio context and timeline |
| `commit_to_folio` | Folios | Append to a folio's timeline |
| `update_folio_section` | Folios | Modify folio metadata |
| `read_daily_note` | Daily Notes | Read a day's notes as markdown |
| `create_log_entry` | Daily Notes | Write a timestamped log entry |
| `create_task` | Tasks | Create a task in daily notes |
| `list_tasks` | Tasks | List and filter tasks |
| `toggle_task` | Tasks | Check/uncheck a task |
| `read_artifact` | Artifacts | Read uploaded file content |
| `search_memories` | Memories | Search distilled insights |
| `create_memory` | Memories | Store a new memory/insight |

See [docs/mcp-tools.md](docs/mcp-tools.md) for detailed tool reference with examples.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `CARABASE_HOST` | No | `http://localhost:3000` | Base URL of your Carabase Host |
| `CARABASE_WORKSPACE_ID` | **Yes** | — | UUID of the workspace to operate on |
| `CARABASE_API_KEY` | No | — | API key (if auth is enabled on the host) |

Set these in the `env` block of your Claude Desktop config (see Quick Start above).

## Rebuilding After Changes

If you modify `src/claude-mcp.ts` (e.g. to add a tool):

```bash
npm run build
```

Then restart Claude Desktop to pick up the new server.

## Troubleshooting

**"carabase" doesn't appear in Claude Desktop's tool list**
- Check the path in `claude_desktop_config.json` is absolute and correct
- Make sure `dist/claude-mcp.cjs` exists (run `npm run build`)
- Restart Claude Desktop (fully quit, then reopen)

**Tools return errors about workspace ID**
- Verify `CARABASE_WORKSPACE_ID` is set and is a valid UUID
- Run the psql command above to confirm it matches your database

**Tools return connection errors**
- Ensure Carabase Host is running (`cd carabase-host && pnpm dev`)
- Verify `CARABASE_HOST` URL is reachable: `curl http://localhost:3000/health`

**Tools work but return empty results**
- Your workspace may not have data yet — create some daily notes in the Carabase desktop app first

## Related

- [carabase-host](https://github.com/carabase/carabase-host) — the self-hosted backend
- [carabase-desktop](https://github.com/carabase/carabase-desktop) — the native macOS client
- [carabase-claw-skills](https://github.com/carabase/carabase-claw-skills) — OpenClaw AgentSkill templates

## License

MIT
