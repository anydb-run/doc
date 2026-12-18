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

## Synchronize the mainline source code

In the outer development repository, `./sync.js` first updates the ref, then runs the freshly pulled `ref/script/sync.js`. The script reads `manifest.nt` and automatically populates `base/tikv`, `base/pd`, and `competitor/tidb`. All three directories are checked out on `master`, with their local branches pointing to the full commit hashes specified by `pinned` in the manifest. For other projects tracked by tags, only already checked-out directories are synchronized.

Run the following command from the root directory of the development repository. Both machines pull the same manifest and upstream objects, eliminating the need to copy source directories.

```sh
./sync.js
ssh pj 'cd ~/rs/any && ./sync.js'
```

To update only the reference repository, run `./sync.js ref`. When using the ref repository standalone, run `bun script/sync.js` from its root directory. The script reads only from the upstream. If you encounter uncommitted changes, a mismatched source, or locally authored commits on the branch, resolve the affected directories first, then rerun the script. On the first replacement of an unmanaged detached commit, the old commit is saved under `refs/anydb/saved/` in that repository.

### Update the mainline baseline

TiKV's `origin` points to [the repository maintained by AnyDB](https://github.com/3tieto/tikv), and `upstream` points to [the official repository](https://github.com/tikv/tikv). Both track `master`. `pinned` uses the same commit as the Docker build, while `upstream_pinned` records the official commit that has been merged in. During synchronization, the script migrates the old hosted clean working directory to the new source.

Run `./upgrade.sh tikv` in the development repository to review updates from both sides. After confirmation, run `./upgrade.sh tikv --apply` to merge the official updates into the maintenance branch and push, then update the reference manifest, source code checksums, and build tags. Neither a plain `sync.js` nor `upgrade.sh apply` pushes to TiKV.

PD and TiDB are still verified against the mainline manually. Run `./upgrade.sh check --only pd,tidb`, and after confirmation, update the manifest, image build parameters, checksums, and reference tags together, then run `./upgrade.sh checkout --only pd,tidb`.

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
