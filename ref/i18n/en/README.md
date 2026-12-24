# AnyDB Reference Repository

A multi-level read-only source manifest for managing AnyDB's underlying dependencies, benchmark protocol kernels, competitor databases, and ecosystem applications, with scripts for version checking, on-demand checkout, focused diff extraction, and prompt generation.

Source directories are pulled read-only from upstream on demand per .gitignore rules (no million-line external source is committed to the AnyDB repo), serving as reference implementations for development and for the automated conversion scripts in [compat](https://atomgit.com/anydb/compat).

## Directory Structure

| Directory | Role | Typical Tracked Targets |
| --- | --- | --- |
| `base/` | Underlying storage, erasure coding, cache, consensus, routing, worker runtime, and cron references | `obj/rustfs`, `ec/{reed_solomon_simd,reed_solomon_rs,klauspost_rs,isa_l}`, `lsm/slatedb`, `cache/foyer`, `consensus/quepaxa`, `route/{anchorhash,consistent_hash,power_hash}`, `worker/workerd`, `cron/pg_cron` |
| `protocol/` | Benchmark protocol reference kernels | PostgreSQL, MariaDB, IvorySQL(Oracle), Valkey |
| `competitor/` | Same-architecture and competitor references | TiDB, Kvrocks, Dragonfly, Neon, RisingWave |
| `eco/admin/` | Official and mainstream admin consoles | pgAdmin 4, phpMyAdmin |
| `eco/app/` | Mainstream open-source application ecosystem benchmarks | Miniflux, Listmonk, River, Umami, PostgREST, Gitea, BullMQ, Asynq |
| `manifest.nt` | NestedText unified manifest | Records repo URLs, tag regex, current baseline, focus paths, and associated converters |
| `script/` | Version tracking and upgrade engine | `nt.js` parser and `upgrade.js` executor |

## Synchronize the mainline source code

In the outer development repository, `./sync.js` first updates the ref, then runs the freshly pulled `ref/script/sync.js`. The script reads `manifest.nt` and automatically populates the 13 domain-grouped reference repositories under `base/` (`obj/rustfs`, `ec/reed_solomon_simd`, `ec/reed_solomon_rs`, `ec/klauspost_rs`, `ec/isa_l`, `lsm/slatedb`, `cache/foyer`, `consensus/quepaxa`, `route/anchorhash`, `route/consistent_hash`, `route/power_hash`, `worker/workerd`, `cron/pg_cron`) plus `competitor/tidb`. Each tracks the branch specified by `source_ref`, with its local branch pointing to the full commit hash specified by `pinned`. For other projects tracked by tags, only already checked-out directories are synchronized.

Run the following command from the root directory of the development repository. Both machines pull the same manifest and upstream objects, eliminating the need to copy source directories.

```sh
./sync.js
ssh pj 'cd ~/rs/any && ./sync.js'
```

To update only the reference repository, run `./sync.js ref`. When using the ref repository standalone, run `bun script/sync.js` from its root directory. The script reads only from the upstream. If you encounter uncommitted changes, a mismatched source, or locally authored commits on the branch, resolve the affected directories first, then rerun the script. On the first replacement of an unmanaged detached commit, the old commit is saved under `refs/anydb/saved/` in that repository.

### Update the mainline baseline

Branch-tracked repositories are verified against upstream manually. Run `./upgrade.sh check --only rustfs,reed_solomon_simd,reed_solomon_rs,klauspost_rs,isa_l,slatedb,foyer,quepaxa,workerd,pg_cron,tidb`, update `pinned` in `manifest.nt` after review, and then run `bun script/sync.js` to fetch the corresponding commits.

## Common Commands

```bash
bun install
bun test script
bun script/sync.js
bun script/upgrade.js check
bun script/upgrade.js checkout --only rustfs,slatedb,foyer,quepaxa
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
