### AI Agent Systems & Local-First Tooling

I build deterministic developer tools, STDIO MCP servers, and local-first agent workflows focused on explicit control loops (*human-in-the-loop* gates, inspectable memory, token budgets, and automated evals).

#### Focus Areas
- **Inspectable Agent Memory & Evals:** Local-first Markdown/Obsidian memory backed by SQLite FTS5, optimistic locking, duplicate guards, and reproducible retrieval benchmarks.
- **Deterministic Agent Control & MCP:** Code-enforced state machines, typed STDIO MCP tools, and tamper-evident `SHA-256` output manifests.
- **Desktop & CLI Engineering:** Lightweight local utilities, portable releases, and automated CI testing.

#### Core Stack
`Python` · `MCP` · `SQLite (FTS5)` · `Rust` · `Slint` · `GitHub Actions`

#### Selected Public Work
- **[vault-memory-mcp](https://github.com/SYLAX0016/vault-memory-mcp)** — Obsidian-compatible persistent memory MCP server with SQLite FTS5 BM25, pre-write duplicate detection (`ERR_POTENTIAL_DUPLICATE`), `SHA-256` optimistic locking (`ERR_CONFLICT`), and a 3-bucket offline eval suite (`0.0%` stale leaks, `96.8%` token reduction in CI).
- **[blender-agent-pipeline](https://github.com/SYLAX0016/blender-agent-pipeline)** — Gate-enforced headless Blender rendering pipeline and 5-tool STDIO MCP server. Enforces sequential *human-in-the-loop* approvals in code (`ERR_GATE_NOT_APPROVED`) with `SHA-256` render manifests and split unit/integration tests.
- **[antigravity-usage-widget](https://github.com/SYLAX0016/antigravity-usage-widget)** — Compact Windows desktop widget monitoring Google Antigravity CLI weekly and 5-hour quotas, shipped as a portable release with `SHA-256` verification and automated CI.

#### Contact
Open to remote roles and technical collaborations with AI agent teams (Argentina, UTC-3).  
[Email](mailto:almuagaston@gmail.com)
