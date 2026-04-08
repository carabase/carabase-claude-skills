# Changelog

## 0.2.0

Targets the canonical Carabase MCP tool surface introduced in
[`carabase-host`](https://github.com/carabase/carabase-host) Phases 11–15.

### Added

- **6 canonical retrieval tools**, all forwarded to the host's
  `@carabase/mcp-server` package via JSON-RPC over `POST /mcp/messages`:
  - `carabase_search_semantic` — replaces `search_semantic`; returns
    `carabase://artifact/<id>` resource URIs instead of inlined bodies.
  - `carabase_search_graph` — replaces `query_graph`; adds a `depth`
    parameter (1–3); unknown-entity responses include candidate names via
    the Doctor-RAG hint trailer.
  - `carabase_query_metadata` — filtered search by `tags`, `date_after`,
    `date_before`, `source`, `entity_name`, `limit`.
  - `carabase_find_entity_candidates` — multi-strategy resolver
    (exact / alias / substring) for ambiguous entity names.
  - `carabase_route_and_execute` — Phase I router; classifies a natural
    language query and fans out to the right strategies.
  - `carabase_verify_hypothesis` — FLARE-style claim verification.
    Returns `{ verdict, corroborated_by, contradicted_by, considered }`.
- **Lazy `carabase://artifact/{id}` resource template** so Claude Desktop
  can `resources/read` artifact bodies on demand.
- **Doctor-RAG hint trailers** (`[hint: …]` / `[trace: …]`) are passed
  through verbatim from the host. Do not filter them — the agent uses
  them to self-correct.
- `callHostMcpTool()` helper that round-trips JSON-RPC tool calls to the
  host and tracks the MCP session ID.

### Changed

- Bundled bespoke `search_semantic` (`POST /api/v1/harvest/search`) and
  `query_graph` (`GET /api/v1/entities`) implementations have been
  removed; both names now exist only as DEPRECATED aliases that forward
  to their canonical replacements. They will be removed in v0.3.0.
- Server `version` bumped to `0.2.0`.

### Compatibility

- Requires `carabase-host` at or after the commit that landed Phase 15
  (PR #64). The 6 canonical tools must be registered on the host.
- The 13 host-domain tools (`commit_to_folio`, `read_artifact`,
  `read_daily_note`, `create_log_entry`, `create_task`, `list_tasks`,
  `toggle_task`, `list_folios`, `read_folio_map`, `update_folio_section`,
  `list_entities`, `search_memories`, `create_memory`) are unchanged.
