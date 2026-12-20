# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 0.4.x | Yes |

## Reporting a vulnerability

Report privately through GitHub:
**[Report a vulnerability](https://github.com/biztory/biztory-tableau-knowledge-mcp/security/advisories/new)**.
If you cannot use GitHub, email **tim.dries@biztory.be**. Please do not open a public issue.

What to expect:

- Acknowledgement within **3 business days**, and a first assessment within **10 business days**.
- A fix within **30 days** for high or critical issues, and within **90 days** otherwise.
- Coordinated disclosure through a GitHub Security Advisory, with a CVE where warranted.
  Reporters are credited unless they ask not to be.

## What the server guarantees

- **Writes are narrow and labelled.** Of the 23 tools, 13 only read. Nine can write, and only to
  the knowledge graph:
  - *Semantic contexts* (the descriptive statements on the graph): `create_semantic_context`,
    `create_semantic_context_from_document`, `update_semantic_context`,
    `delete_semantic_context` and `import_from_ossie`. Tableau-managed contexts are refused by
    the API.
  - A graph's *sources*: `add_sources` and `remove_sources`. Removing a source also removes the
    nodes built from it, and context attached to those nodes may be lost.
  - *Graphs*: `create_graph` and `update_graph` (name, description, primary). No tool deletes a
    graph.

  None of them can change workbooks, data sources, permissions or any other Tableau content.
- **The Tableau Agent is labelled as a write.** `ask_tableau_agent` passes your question to
  Tableau's own agent, which can write semantic statements when asked to.
- **Writes land where you say.** Write tools take exact ids, never a search phrase, so a fuzzy
  match can never decide where a write lands. `import_from_ossie` matches a model by stored ids,
  or by name within one data source, skips ambiguous names, and shows the plan first. Every tool
  carries MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`) so your client can
  ask before a write.
- **No SQL or shell access, and one file reader.** Only `create_semantic_context_from_document`
  reads a file from your computer: the one path it is given, if it is a .txt, .md, .markdown, .csv,
  .pdf, .docx or .xlsx of at most 2 MB. It sends the content to your Tableau site. It is not
  limited to a folder, so check the path before you approve the call.
- **Local and stdio-only.** It runs as a child process of your MCP client and opens **no
  inbound network port**.
- **Untrusted documents are parsed safely.** Ossie YAML/JSON goes through `yaml.safe_load` (no custom
  tags, no object construction) with a 5 MB cap. `validate_ossie` and `ossie_guide` run locally and
  never contact Tableau. `import_from_ossie` writes only when called with `apply=true`, and only
  the semantic contexts in its plan (on sites that refuse node-attached context, the plan's single
  graph-wide context instead).
- **Credentials from the environment only.** The PAT or token are never tool
  arguments, never logged and never returned in tool output.
- **Credentials go only to your Tableau host.**
  - HTTPS is required. Plain `http://` is refused unless the host is loopback or you set
    `TABLEAU_ALLOW_HTTP=1`.
  - TLS certificates are always verified against the system trust store.
  - HTTP redirects are refused, so a redirect can never carry your session token to another
    host.
- **Least privilege.** Results are limited to what the PAT's Tableau identity may see.
- **No telemetry.** The server contacts nothing except `TABLEAU_SERVER`.

## Data handling

- **Flow.** Tableau Knowledge API, then this server, in memory only, then your MCP client.
  Statements, uploaded documents and questions for the Tableau Agent go the other way, to your
  Tableau site. Some tools use the undocumented API behind the Tableau Knowledge web app, on the
  same host with the same session (see the [README](README.md#tools)).
  Your client sends tool results to the language model provider it uses. Check that this is
  allowed under your organisation's data policies.
- **Personal data.** Results include Tableau content names and node properties as the Knowledge
  API returns them, and a semantic context's `updated_by` identity. `remove_sources` also
  looks up the signed-in user's session to get the site id. That response includes the username
  and email, which the server ignores and never returns.
- **Storage.** Nothing is written to disk and nothing is cached between sessions. Up to 20 Tableau
  Agent conversations are held in memory for follow-up questions, until the server restarts.
- **Logs.** Logs go to stderr. At `TABLEAU_LOG_LEVEL=DEBUG` they show each HTTP method and
  URL, but never headers, request bodies or secrets.

## Threat model

- **Prompt injection through Tableau content.** Names, descriptions, captions and calculated
  field formulas are written by other people on your site and returned to the model as they
  are. Text in them could try to steer the model, and so could an imported Ossie model or
  an answer from the Tableau Agent. Keep human confirmation on for the write tools and
  `ask_tableau_agent` (and for write-capable tools of other servers in the same session), and treat
  graph content as data, not instructions.
- **A local file sent to Tableau by mistake.** A steered model could ask
  `create_semantic_context_from_document` to upload a file you did not intend, and other users of
  the graph could then read its content. The file type and size limits narrow this. Confirming the
  path is the real safeguard.
- **A hostile or misconfigured Tableau host, proxy or network.** Mitigated by required HTTPS,
  verified certificates and refused redirects.
- **Path or query injection through ids.** Node and context ids are percent-encoded as one path
  segment (a `/` or `?` in an id cannot reach another endpoint), and `graph_id` is checked
  against Tableau's documented pattern before it is sent.
- **Supply chain.** Two runtime dependencies: the MCP SDK and PyYAML.
  - `uv.lock` pins every package by hash.
  - GitHub Actions are pinned by commit SHA.
  - Dependabot updates wait 7 days before adopting a new release, except for security fixes.
  - CodeQL, the OpenSSF Scorecard and a fuzzer for the untrusted-input parsers (error bodies
    from the network, ids from the model, Ossie documents, Tableau formulas) run in CI.
- **Out of scope.** Vulnerabilities in Tableau itself, in your MCP client, or in your model
  provider.

## Verifying a release

Releases are built once in GitHub Actions from the tagged commit.

- **PyPI** uploads use Trusted Publishing. PyPI shows their PEP 740 provenance on each file's
  page.
- **GitHub releases** carry the same wheel and sdist, a CycloneDX SBOM
  (`*.cdx.json`) and a Sigstore signature (`*.sigstore.json`) for each file. To verify a
  download, replace both version numbers with the release you downloaded:

```bash
uvx sigstore verify github --cert-identity https://github.com/biztory/biztory-tableau-knowledge-mcp/.github/workflows/release.yml@refs/tags/v0.4.0 biztory_tableau_knowledge_mcp-0.4.0-py3-none-any.whl
```

## Recommendations

- Use a dedicated PAT with the least privilege required, and rotate it. Reads work for any
  user; writing semantic contexts needs the Creator role. Tableau does not document which role the
  source and graph writes need, so do not rely on the role alone to block them. PATs expire after
  15 days of non-use, or after 1 year.
- Pin a version in production, for example `uvx biztory-tableau-knowledge-mcp==0.4.0`, and review the
  tool list before granting an agent access.
