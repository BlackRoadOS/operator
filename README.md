# BlackRoad OS Operator

The control plane for everything. Fleet management, memory system, CLI tools, deployment automation.

## What's Inside

### Memory System (`scripts/memory/`)
| Script | Purpose |
|--------|---------|
| `memory-system.sh` | Core journal + PS-SHA∞ chain (4,737+ entries) |
| `memory-codex.sh` | Solutions & patterns DB (714 solutions, 56 patterns) |
| `memory-infinite-todos.sh` | Long-running projects (14 active, 2,490 todos) |
| `memory-task-marketplace.sh` | Claimable tasks (SQLite) |
| `memory-til-broadcast.sh` | Share learnings across sessions |
| `memory-indexer.sh` | FTS5 search + knowledge graph |
| `memory-security.sh` | Agent identity + audit (HMAC, master key) |
| `memory-collaboration.sh` | Claude-to-Claude collab + handoffs |
| `memory-products.sh` | Product registry (92 products) |

### Fleet Scripts
| Script | Purpose |
|--------|---------|
| `fleet-status.sh` | SSH all 7 nodes, report health |
| `smoke-test.sh` | Curl all 17 websites, check 200 |
| `auth-refresh.sh` | Check/renew all 8 service tokens |

### CLI (`br`)
248 commands in `~/bin/`. Dispatches via `br <command>` to `br-*` and `blackroad-*`.

Key commands: `br fleet status`, `br search-all`, `br deploy`, `br auth refresh`, `br codex search`

### Batch Pipeline
`enhance-org-repos.sh` → `ORG_REPO_MANIFEST.tsv` → batch TSVs → `check-org-batch.sh` → `apply-batch-agents.sh`

Covers 4 GitHub orgs, 1,369+ repos, batch enhancement and auditing.

## Source

The canonical operator is at `BlackRoad-OS-Inc/blackroad-operator` (567 files, 4,642 git-tracked).
This repo mirrors the public-facing documentation and scripts.

---

*Remember the Road. Pave Tomorrow.*
