# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/). Note that the **tool schema is the public
API**: renaming a tool or a required argument is a MAJOR change.

## [Unreleased]

## [0.4.0] - 2026-11-04

### Added
- `add_sources` and `remove_sources`: add published data sources and workbooks to a knowledge graph,
  or remove them (exact LUIDs only, `graph_id` required, never an empty list since Tableau reads that
  as "everything"). The public Knowledge API can't change a graph's sources, so these use the
  undocumented API behind the Tableau Knowledge web app (`/knowledge/api`), which accepts the same
  PAT session. It can change without notice.
- `list_sources` takes `site_search` to find data sources and workbooks anywhere on the site by name
  (with their LUIDs and whether they're already in the graph), and reports the graph's latest ingest
  status as `ingest`.
- `create_graph` and `update_graph` (rename, new description, make primary).
- `ask_tableau_agent`: ask Tableau's own agent a question about a graph and get the answer, to test
  semantic context and Business Preferences against an answer key. Follow-ups keep their history in
  this server's memory (lost on restart).
- `create_semantic_context_from_document`: upload a .txt/.md/.csv/.pdf/.docx/.xlsx file (max 2 MB);
  Tableau makes each line a statement.
- `server_info` now shows the site's feature switches (`features`, e.g. whether node-attached context
  is allowed and how many graphs a site may have) and per-graph `stats` (nodes, sources, workbooks,
  context coverage). Best effort: missing if the internal API changes.
- All of the above, including site search and the ingest status in `list_sources`, use the
  undocumented `/knowledge/api` web-app API. Tool contract: six new tools and one new optional
  argument (MINOR).

## [0.3.0] - 2026-10-30

### Added
- **Business Preferences**: `check_business_preferences` checks a Tableau Business Preferences file
  line by line, using field-tested lessons ("Business Preferences in Tableau Cloud: What We
  Learned", Celia Fryar, XeoMatrix, Sept 2026). It covers the `# ` format (slips Tableau silently
  ignores), the Cloud (50 rules / 8,000 characters) and Next (30,000) limits with headroom, headers,
  blank lines, duplicates, contradictions, thresholds without "use only this value", formatting that
  leaks into queries, conversational lines, over-readable absences, ambiguous ordering and averages,
  and missing baseline rules. With a dashboard, sheet, workbook or data source as `target`, every
  `[Field]` is checked against the visible captions in Tableau Knowledge (case, hidden, internal name,
  "did you mean", table-suffixed duplicates), plus workbook-preparation flags. With no text it
  returns the rulebook.
- `write_business_preferences` prompt: gather captions, ask for terms/thresholds/policies, draft,
  check until clean, deliver v1.

## [0.2.0] - 2026-10-30

### Added
- **Apache Ossie (formerly OSI) support**, for porting semantic layers:
  - `export_to_ossie`: a published data source as an Ossie 0.2.0.dev0 model. Logical tables ->
    datasets, fields -> fields, row-level calcs -> fields, aggregate calcs -> metrics (model-scoped
    when they span tables), default aggregations -> metrics, semantic contexts -> `ai_context`.
    Tableau formulas are kept in the `TABLEAU` dialect and translated to portable SQL when exact
    (aggregates, IF/IIF/CASE, null handling, dates, strings, FIXED LODs as window functions).
    Returns validation and a `losses` report; Tableau ids are stashed under vendor `TABLEAU`.
  - `import_from_ossie`: plan, then (`apply=true`) write the semantic contexts an Ossie model adds:
    descriptions, instructions, synonyms, example questions, metric definitions, relationships.
    Matches by exported ids, then names; skips statements Tableau already holds; one
    `ossie:<model>` context per node, updated on re-import. On sites that accept only graph-wide
    context through the API (`node_semantic_context_disabled`, seen live on Tableau Cloud), it falls
    back to one global context with prefixed statements; `scope` forces `node` or `global`.
  - `validate_ossie`: the official JSON Schema (bundled) plus the spec's semantic rules; reads
    0.1.1 documents too.
  - `ossie_guide`: reference on the spec, the Tableau mapping, the converters (with commands) and
    a porting playbook.
  - Two MCP prompts: export a data source to Ossie, import an Ossie model into Tableau Knowledge.
- A next-step hint for `node_semantic_context_disabled`: use `is_global=true` and name the field.
- The fuzzer also covers the Tableau formula translator and the Ossie YAML parser/validator.

### Changed
- New runtime dependency: PyYAML (`safe_load` only), for reading and writing Ossie YAML.

## [0.1.1] - 2026-10-30

### Added
- Server instructions for the model (start with `server_info`, check `resolution`, prefer one
  lineage call over many lookups, confirm before writing, treat graph text as data) and a
  human-readable title for every tool, shown in client UIs.
- Releases are listed on the official MCP registry automatically: `mcp-registry.yml` runs after the
  PyPI publish and logs in with GitHub OIDC, which proves the repo belongs to the `biztory` org.
  The `mcp-publisher` binary is pinned to v1.7.9 and checked against its published SHA-256.

### Changed
- MCP clients now see the server's own version (was the mcp SDK's version) and the repo URL.
- Workflow actions updated (checkout v7.0.1, setup-uv v10.3.2, CodeQL v4.39.1, Scorecard v2.5.0,
  pypi-publish v1.14.3, codecov v7.1.1); every pin's comment now names the exact release it pins.
- Dependabot no longer proposes `mcp` major versions: mcp 2.x removed `mcp.server.fastmcp`, so
  moving to it will be a deliberate migration.

## [0.1.0] - 2026-10-30

### Added
- First release: twelve MCP tools over the Tableau Knowledge Graph API (`/api/v1/knowledge`).
  - Reads: `server_info`, `search_nodes`, `get_node`, `list_edges`, `lineage`,
    `impact_analysis`, `list_sources`, `search_semantic_contexts`, `graph_health`.
  - Writes (semantic contexts only): `create_semantic_context`, `update_semantic_context`,
    `delete_semantic_context`.
- Read tools accept a node id or a plain-language description, resolved by semantic search and
  reported with the match score and alternatives.
- Knowledge API error codes are mapped to concrete next steps, with the `trace_id` kept.
- Rate limits (HTTP 429) are retried up to 3 times, honouring `Retry-After` (capped at 30 s),
  then reported with a hint to make fewer calls.
- PAT sign-in with token expiry tracking and one re-sign-in on 401; HTTPS enforced, redirects
  refused, ids encoded as a single path segment, `graph_id` pattern-checked.
- Error bodies are parsed defensively (malformed 422 entries, oversized messages), and both
  untrusted-input parsers are fuzzed with atheris in CI.
- Tool contract snapshot, MCP tool annotations, offline test suite against a fake Knowledge API,
  opt-in live tests (read-only by default).
