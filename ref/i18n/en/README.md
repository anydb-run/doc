# AnyDB Reference Repository

A multi-level read-only source manifest for managing AnyDB's underlying dependencies, benchmark protocol kernels, competitor databases, and ecosystem applications, with scripts for version checking, on-demand checkout, focused diff extraction, and prompt generation.

Source directories are pulled read-only from upstream on demand per .gitignore rules (no million-line external source is committed to the AnyDB repo), serving as reference implementations for development and for the automated conversion scripts in [compat](https://atomgit.com/anydb/compat).

## Directory Structure

| Directory | Role | Typical Tracked Targets |
| --- | --- | --- |
| `base/` | Underlying storage and scheduling dependencies | TiKV, PD |
| `protocol/` | Benchmark protocol reference kernels | PostgreSQL, MariaDB, IvorySQL(Oracle), Valkey |
| `competitor/` | Same-architecture and competitor references | TiDB, Kvrocks, Dragonfly, Neon, RisingWave |
| `eco/admin/` | Official and mainstream admin consoles | pgAdmin 4, phpMyAdmin |
| `eco/app/` | Mainstream open-source application ecosystem benchmarks | Miniflux, Listmonk, River, Umami, PostgREST, Gitea, BullMQ, Asynq |
| `manifest.nt` | NestedText unified manifest | Records repo URLs, tag regex, current baseline, focus paths, and associated converters |
| `script/` | Version tracking and upgrade engine | `nt.js` parser and `upgrade.js` executor |

## Common Commands

```bash
bun install
bun test script
bun script/upgrade.js check
bun script/upgrade.js checkout --only tikv,tidb,kvrocks
bun script/upgrade.js apply --only postgres
bun script/upgrade.js convert --only postgres
```

- `check`: Checks the diff between the latest remote tag via `git ls-remote` and the `pinned` baseline in `manifest.nt`.
- `checkout`: Checks out the specified component's current `pinned` tag blob-less on demand to the corresponding subdirectory for easy reference implementation lookup during development.
- `apply`: Pulls the diff between old and new tags, focuses on `focus_paths`, triggers the conversion scripts in the sibling [compat](https://atomgit.com/anydb/compat) repo, generates prompts for AI review, and updates `pinned` after all conversions pass.
- `convert`: Re-runs the bound syntax or error-code conversion scripts on a checked-out directory.

## Related Repositories

- Main engine workspace: [anydb](https://atomgit.com/anydb/anydb)
- Compatibility evaluation and conversion scripts: [compat](https://atomgit.com/anydb/compat)
- Performance stress-testing suite: [bench](https://atomgit.com/anydb/bench)
