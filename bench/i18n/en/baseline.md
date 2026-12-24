# 8-Core YCSB Benchmark Baseline and CPU Hotspots

This directory records symmetric stress-test results of AnyDB (PostgreSQL wire protocol) and TiDB on the same TiKV 9 cluster, serving as the control baseline for subsequent kernel optimizations.

The current benchmark configuration uses fixed mainline commits for PD, TiKV, and TiDB. PD and TiDB both adopt the open-source mainline nextgen builds. TiDB uses the SYSTEM keyspace; AnyDB's engine data uses a separate keyspace. Run `docker compose --env-file docker/.env -f docker/docker-compose.yml pull --policy missing pd tikv tidb` in the bench repo to pull the three images. The mainline uses independent data volumes; when re-testing, record the full commit hashes of all three programs. The older numbers below are for historical reference only.

The cluster and both service ends are deployed on the local machine; AnyDB and TiDB share the same TiKV / PD instance, with the only difference in the compute layer.

## Environment

- The host for the historical results has 32 logical cores; TiKV / PD / TiDB all use the `v9.0.0-beta.1` image.
- Containers use host networking; ports: PD `12379/12380`, TiKV `12060/12080`, TiDB `14000/10080`.
- AnyDB `worker_core_cnt = 8`; TiDB `max-procs = 8` and container CPU quota `8.0`.
- TiKV has the memory engine disabled; `storage.api-version = 2` and `enable-ttl = true`.
- AnyDB does not enable MariaDB, Oracle, or Valkey listeners.

## Reproduction Steps

```bash
cd bench
docker compose --env-file docker/.env -f docker/docker-compose.yml up -d
./docker/wait_ready.sh
./docker/build_go_ycsb.sh

cd ../anydb
CARGO_PROFILE_RELEASE_DEBUG=line-tables-only CARGO_PROFILE_RELEASE_STRIP=none \
  cargo build --release -p anydb_srv --bin anydbd
../anydb/target/release/anydbd -c ../bench/docker/anydb.nt &

cd ../bench
cargo run --release -p anydb_bench --bin ycsb -- \
  --threads 8,32 --workloads A,B,C,F \
  --recordcount 100000 --operationcount 100000 --warmup 10 \
  --out baseline/ycsb-8core --anydbd-pid <anydbd pid> --flamegraph anydbd

docker compose --env-file docker/.env -f docker/docker-compose.yml down -v
```

## Result Summary

Payload: 100,000 rows; each measurement runs 100,000 operations with a 10-second warm-up, comparing 8-thread and 32-thread configurations. All 26/26 assertions passed (zero operation errors). Ratios are AnyDB divided by TiDB.

| Payload | Threads | AnyDB Throughput | TiDB Throughput | Throughput Ratio | p99 Latency Ratio |
|---|---:|---:|---:|---:|---:|
| A | 8 | 10505.6 | 9121.2 | 1.152 | 0.804 |
| A | 32 | 26185.3 | 25506.1 | 1.027 | 0.810 |
| B | 8 | 34631.3 | 32703.8 | 1.059 | 0.897 |
| B | 32 | 62766.7 | 68639.2 | 0.914 | 0.682 |
| C | 8 | 52300.3 | 41519.7 | 1.260 | 0.823 |
| C | 32 | 75194.5 | 84131.8 | 0.894 | 0.747 |
| F | 8 | 12854.8 | 11623.1 | 1.106 | 0.855 |
| F | 32 | 26629.1 | 26689.5 | 0.998 | 0.630 |

At 8 threads, all four payload groups exceed TiDB in throughput; p99 tail latency is lower than TiDB across all 8 test groups (ratios 0.630 to 0.897). See `ycsb-8core.md` for detailed percentile latencies and per-item assertions, and `ycsb-8core.json` for machine-readable results.

## CPU Hotspot Profiling

Sampling anydbd during each measurement:

```bash
perf record -F 99 -e cpu-clock:u --call-graph dwarf,16384 -p <anydbd pid>
perf report --stdio --no-children -g folded
```

Each payload in `ycsb-8core.perf/` retains the folded output of `perf report` and the top-20 self-cost functions; the raw `perf.data` is too large and is deleted immediately after collection.

On this host, `/proc/sys/kernel/perf_event_paranoid` defaults to 2, which rejects `cpu-clock` software events; it must be temporarily set to 1 before sampling and restored to 2 after collection.

Profiling results show that, after converging subscriptions by metadata prefix and fixing the initialization empty-key filter, CDC polling and catalog reload no longer appear in the top-20 hotspots; current self-time is concentrated in clock reads (`__vdso_clock_gettime`), memory allocation and deallocation (`malloc` / `cfree`), the SQL executor portal and network frame parsing, gRPC transport, and TSO batching.

## Valkey 8-Core Baseline Gate

`valkey-8core.{json,md}` and `valkey-8core.perf/` are generated only after a release run in which all gate checks pass; the repository no longer retains the old `37/39` data.

Generation conditions:

- `anydbd` must reside in `target/release/`; the report records the binary SHA-256, file size, `git rev-parse HEAD`, and `git status --porcelain`.
- PD and TiKV builds are defined in `../docker/image/compose.yaml`; the report records the tags from `docker/.env`. The current image digest covers only Valkey and Kvrocks. When verifying self-built images, compare the running container's image ID against the image's `org.opencontainers.image.revision`.
- Sizes must match `ValkeyConfig::full()` field by field; memtier connection counts must retain `1` and `16`, go-ycsb thread counts must retain `8` and `16`, and the measured set must exactly equal the planned set.
- The record layout must exceed the inline limit; `valkey.inline_value_max_byte` is provided by the single source of truth in `docker/anydb-valkey.nt`.
- Chunked strings at 1025, 65536, and 65537 bytes are exercised with write-read, batch read, range read, and append operations, with byte-for-byte verification.
- The 112 B idle-connection budget, zero residual containers, perf sample floor, and non-empty hotspots are all hard assertions.

If any assertion fails, the process returns non-zero; no file is produced or overwritten under `baseline/`; the diagnostic report is written to the working directory of this run, with the filename prefixed by `valkey-diagnostic-`.

Reproduction flow:

```bash
cd bench
PD_TAG=master-9bb55e9acb1e-nextgen TIKV_TAG=master-f259d419080a \
  cargo run --release -p anydb_bench --bin valkey_bench -- \
  --out baseline/valkey-8core --flamegraph anydbd
```

`--note` writes only to non-baseline diagnostics and does not enter `baseline/`.
