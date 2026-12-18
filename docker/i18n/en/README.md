# AnyDB Container Orchestration and Local Development Environment

Provides a layered, split AnyDB minimal deployment orchestration and a local all-in-one development and debugging environment, with out-of-the-box persistent data volume mounting, and integrated passwordless pgAdmin 4 and phpMyAdmin consoles that automatically configure their interface language based on the host system language.

## Cloning the Deployment Repository

Clone the deployment directory from the public code hosting repository to start immediately—no need to download the full source repository:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

On China-based networks, you can also clone from the AtomGit source:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Storage Images

When deploying a cluster, Compose reads the pinned commit's `anydb/pd` and `anydb/tikv` from `image/release.yaml` and pulls missing images automatically. Day-to-day use does not require compiling source code. TiDB is used only as a benchmark reference.

PD and TiKV share `image/Dockerfile` and use the same `gcr.io/distroless/cc-debian13:nonroot` base image as AnyDB. The runtime layer adds only the service binary, `curl` for health checks, and any missing shared libraries. Both images share the health-check layer and include no shell interpreter or package manager.

During the TiKV build stage, `liburing.a` is obtained from `liburing-dev` and passed to Cargo for static linking via [rust-rocksdb](https://github.com/tikv/rust-rocksdb/pull/849). The build script verifies that the static library selected by CMake matches the Cargo link directives, and performs a read/write test using the same library. The runtime image does not require installing `liburing.so`. The host and container still need to allow the corresponding system calls.

### Local Verification

When only changing the runtime environment, you can extract the per-architecture binaries from the published images referenced in the build manifest. When first publishing a new commit, you must build from source by omitting `--skip-build`. The build verifies the full commit hash and PD kernel type, and runs a version check in the final image.

```sh
./image/publish.sh --skip-build --no-push
```

`--no-push` loads the results into the local registry with tags `anydb/pd:local` and `anydb/tikv:local`. The local host must support multi-architecture image storage. If you only need to build from source for the current architecture, run `docker compose -f image/compose.yaml build pd tikv`; the resulting images use the tags from the build manifest.

### Upgrades and Publishing

TiKV source is taken from [AnyDB's maintained master](https://github.com/3tieto/tikv/tree/master). The build manifest `image/compose.yaml` pins the full commit hash and image tags, and `image/Dockerfile` verifies the SHA-256 of the source archive. The build downloads dependencies according to TiKV's `Cargo.lock`; no local reference source or extra patches are needed.

- In the development repository, run `./upgrade.sh tikv` to compare the two mainlines, and `./upgrade.sh tikv --apply` to merge upstream updates and refresh the build manifest. The script generates a `master-<commit>` tag using the first 12 characters of the maintenance branch commit hash.
- PD and TiDB commit hashes and versions are still maintained in `image/compose.yaml`, with tags in `image/release.yaml`. When updating, verify the source checksums as well. The TiDB version is verified using the upstream `NEXT_GEN=1 bash build/compute-tidb-release-version.sh`.
- Run `./image/publish.sh --print pd tikv` to review the targets. After logging into Docker Hub, run `./image/publish.sh pd tikv`. Each of PD and TiKV has its commit tag and `latest` pointing to the same multi-architecture image. When only updating the runtime environment, add `--skip-build` to extract binaries from the commit tag and republish both tags.
- When building from source and omitting the target, TiDB is also published. TiDB publishes only the commit tag.
- Use `docker buildx imagetools inspect` to verify the digests and `linux/amd64`, `linux/arm64` architectures for both tags. After verification, write the TiKV commit tag into the deployment manifest `image/release.yaml`, keeping the old tag for rollback. Development clusters in the AnyDB source repository pull `latest` by default.

## Partitioned Storage Engine

Compose mounts `conf/tikv.toml` into the container as `/tikv.toml`. When running the image standalone, you also need to mount the config file and specify `--config=/tikv.toml`.

- The `partitioned-raft-kv` engine isolates storage by region, follows the current engine's default 10 GiB region split threshold, and tracks access per bucket within large regions. The status endpoint `/engine_type` returns `partitioned-raft-kv`, while the config endpoint `/config` displays the synonymous name `raft-kv2`.
- Second-generation interfaces and expiry cleanup are retained. Pre-writes for async commit and one-phase commit can be acknowledged before Raft commit completes. Adaptive batching, read thread pool scaling, automatic quota adjustment, and resource group fair scheduling are enabled.
- Heap memory sampling is disabled; re-enable it when troubleshooting memory issues.

Even an empty `./data/tikv/db` left by the old engine causes TiKV to select the old engine. `./up.js` and `./dev.js` abort startup when that directory is present. Before switching engines, stop the service, preserve any data you need, then initialize with a pair of empty directories `./data/pd` and `./data/tikv`. For routine restarts, the partitioned engine data can be reused directly. `./down.js --clean` also removes the admin panel data.

### RocksDB Read/Write Configuration

- Newly written table files use format 5 with XXH3 checksums. Existing CRC32C files remain readable and are gradually updated through normal compaction. After adjusting these parameters, simply restart TiKV; there is no need to clear the data directory.
- The write column family stores multi-version records and short values, with block size set to 16 KiB to reduce the amount of data loaded on cache-miss point lookups. The default column family retains 32 KiB blocks. Smaller blocks increase the number of index entries and may require reading more blocks during sequential scans.
- The default and write column families pre-warm the cache only on flush. Flush and shallow compaction use Bloom filters. The current TiKV maps `ribbon-filter-above-level = 6` to start using Ribbon filters from level 5 onward; the default column family can still skip the bottom-level filter. The lock column family retains Bloom filters.
- Ribbon reduces the footprint of persistent filters but requires more computation and temporary memory during construction. When memory is tight during compaction, you can remove the two `ribbon-filter-above-level` configuration items and restart. Caching, write buffering, and background threads continue to use the budgets TiKV calculates based on container resources.

You can view the effective configuration while the system is running. After modifying the configuration file, you must reload it on each node.

```sh
docker compose exec -T tikv curl -fsS http://127.0.0.1:20180/config
```

### TiKV batch-read permissions

`docker-compose.yml` loads `seccomp/tikv.json` only for TiKV. When copying the deployment files, keep the `seccomp` directory intact. This file is based on the [Moby default profile](https://github.com/moby/profiles/blob/8c7b0d245fcc96dcb12ded02e1c2a976933cda90/seccomp/default.json) and adds only `io_uring_setup` and `io_uring_enter`, so privileged mode is not required. A custom profile replaces the [Docker default profile](https://docs.docker.com/engine/security/seccomp/). If you already have a stricter profile, review it and add these two entries. When upgrading Docker, verify the upstream rules accordingly.

New deployments set `ANYDB_TIKV_IO_URING=1` by default. Existing deployments that have set it to `0` in `.env` must change it to `1`. After updating the configuration in a running cluster, rebuild TiKV using the original deployment method. Service interruption will be brief during single-node reconstruction, and the data directory remains unchanged.

```sh
docker compose up -d --no-deps --force-recreate --wait tikv
docker compose logs tikv | grep 'TiKV io_uring probe' | tail -1
```

- `enabled (rc=0)` indicates that the detection read succeeded. To confirm whether your workload is using batch reads, count `io_uring_enter` calls separately after startup.
- `synchronous fallback` indicates that detection failed and the system continues with synchronous reads. Check the host kernel and container runtime restrictions. Do not disable seccomp.
- Set `ANYDB_TIKV_IO_URING` to `0` and rebuild to disable detection and batch reads. To revoke the permissions as well, remove TiKV's `security_opt` configuration before rebuilding to restore the Docker default profile.

RocksDB's batch reads (`MultiRead`) submit requests and wait for completion within a single call. Asynchronous reads via iterators are controlled separately by `ReadOptions.async_io`, and TiKV retains the default value of `false`. Enabling batch reads does not change this option.

Scan readahead is controlled independently and is disabled by default. `ANYDB_TIKV_SCAN_READAHEAD=1` allows full-order scans that do not restrict a prefix and do not fill the cache to carry forward readahead progress across table files.

Before adjusting readahead, distinguish between readahead within a single file and cross-file scans. The following interfaces are for code-level use and cannot be written directly to `tikv.toml`.

- The [in-file automatic readahead proposal](https://github.com/tikv/rust-rocksdb/pull/869) allows setting the initial window, maximum window, and number of consecutive reads before triggering for each table. The `rust-rocksdb` version locked in the current image does not yet include these three interfaces.
- [Cross-file readahead](https://github.com/tikv/tikv/pull/20492) has been merged into the maintenance branch. Callers can choose whether to carry forward readahead progress on a per-scan basis, independent of whether the block cache is filled.

### Verify storage optimizations in a temporary cluster

Run the following command in the root directory of the deployment repository. Docker Buildx, Compose, and Python 3 are required. The build loads only `anydb/tikv:io-local` for the local architecture and does not modify release tags. The verification script creates an isolated network and a temporary directory, maps no host ports, and does not read from or write to existing cluster data.

```sh
./image/io/build.sh
./image/io/verify.sh
DIRECT_IO=true ./image/io/verify.sh
```

The verification script writes random binary values, checks scan results, table files, and actual partition configurations, then restarts and verifies digests and expiration status key by key. The script requests both read optimizations by default and allows fallback when the kernel does not support them. To confirm that io_uring is successfully enabled on both startup and restart, run `REQUIRE_IO_URING=1 ./image/io/verify.sh`.

You can use `TIKV_TEST_IMAGE` to specify a loaded release image and `TIKV_TEST_PLATFORM` to specify `linux/amd64` or `linux/arm64`. Cross-architecture execution requires the host to support the target architecture.

`DIRECT_IO=true` enables direct I/O only for flushing and compaction in the test cluster, provided that the mounted directory supports it. The foreground read and log-synchronization policies remain unchanged.

During the build, large-value separation, snapshots, and reclamation are also verified in an isolated RocksDB library. Current partition merging migrates only table files and does not handle conflicts in large-value file numbering or index rewriting. TiKV keeps large-value separation disabled.

## Directory and Reuse Plan

The orchestration configuration is split into two layers—minimal runtime and development extension—with script logic extracted into shared modules for reuse, avoiding redundant maintenance of identical service definitions and probe code across multiple files:

- `docker-compose.yml`: Minimal core orchestration, defining only the metadata scheduler node, key-value storage node, and main service, with explicit persistent data directory mounts at `./data/pd` and `./data/tikv`
- `docker-compose.dev.yml`: Development extension orchestration, reusing the minimal core network and service dependencies while adding pgAdmin 4 and phpMyAdmin management consoles, without duplicating underlying node definitions
- `up.js`: One-click startup script for the minimal cluster, automatically generating a high-strength random key and launching the core cluster
- `dev.js`: One-click development environment startup script, launching both the minimal core and development consoles while automatically configuring console language
- `down.js`: Unified stop script that by default stops and removes all minimal and development containers while preserving `./data/` data; adding the `--clean` flag also wipes the local persistent directories
- `lib/docker.js`: Shared logic for container context detection, orchestration command assembly, persistent directory initialization, and readiness probes
- `lib/env.js`: Shared logic for command-line argument parsing, `.env` random credential generation and persistence (permissions `0600`), and connection summary printing
- `lib/lang.js`: Shared logic for host OS language detection and multi-console language code mapping (pgAdmin 4 and phpMyAdmin share the same detection entry point)
- `.env.example`: Sample environment variables file, including default image tags, host loopback mapped ports, and optional configuration items
- `conf/anydb.nt`: In-container main service configuration template, connecting by default to the scheduler node on the same network and exposing compatible protocol ports
- `conf/pd.toml`: Single-replica metadata scheduler configuration
- `conf/tikv.toml`: Distributed storage configuration with second-generation interfaces and TTL-based cleanup enabled
- `conf/pgadmin/servers.json`: Preconfigured passwordless connection settings, with backend login passwords auto-injected via environment variables

## One-Click Local Development Environment

Ideal for daily local development and integration testing, launching the metadata node, storage engine, main service, pgAdmin 4, and phpMyAdmin simultaneously:

```bash
./dev.js
```

The startup script automatically performs the following setup:

- On first run, a local environment file `.env` readable only by the current user is auto-generated, containing randomly generated backend database and cache access passwords, which are automatically reused on subsequent restarts
- Automatically reads the host OS interface language and generates corresponding language configurations for pgAdmin 4 and phpMyAdmin (e.g., in a Chinese environment, the simplified or traditional interface is auto-configured)
- pgAdmin 4 enables login-free desktop mode by default and presets an `AnyDB` connection entry, allowing direct access to the database and table management interface without entering an admin account or database password
- phpMyAdmin points to `anydb:3306` on the same network by default with an auto-matched language; if the corresponding account has been initialized, configure `ANYDB_MARIADB_USER` (and optional `ANYDB_MARIADB_PASSWORD`) in `.env` then rerun `./dev.js` to enter passwordlessly
- Once startup is ready, a browser is automatically opened in the desktop environment, and all protocol connection commands, console entry points, and cache access passwords are printed

Common parameter descriptions:

- `--pull`: Pulls the images for the selected services, including PD and TiKV, before startup.
- `--no-open`: Skip automatically launching a browser window after startup and language configuration are complete
- `--context`: Explicitly specify the container engine context name; if omitted, available daemons are auto-detected
- `--lang`: Manually override the UI language code; if omitted, it auto-matches the host system language

Stop the environment:

```bash
# Stop and remove containers only; persistent data and local password config are retained
./down.js

# Stop containers and also clear the persistent data directory
./down.js --clean
```

## Start the Minimal Cluster

When only basic database and cache services are needed (no GUI consoles), run the minimal startup script or the standard Docker Compose command directly:

1. One-click start of the minimal cluster (auto-generates random credentials and data directories):

```bash
./up.js
```

Or start directly with native Docker Compose (uses sample default passwords when `.env` is not initialized):

```bash
mkdir -p data/pd data/tikv
STORAGE_USER="$(id -u):$(id -g)" docker compose up -d
```

On Linux and macOS, the startup script writes to the mounted directory using the current user and group by default. You can override this default by setting `STORAGE_USER=user_id:group_id` in `.env`. Before migrating, shut down and back up the data, then confirm that this user can read and write existing files. Old directories are not migrated automatically.

2. Data directory mapping

- `./data/pd` is mounted to the scheduler container directory `/pd-data`, persistently storing cluster topology and timestamp state
- `./data/tikv` is mounted to the storage container directory `/tikv-data`, persistently storing underlying key-value data and logs

The orchestration binds to the host loopback address `127.0.0.1` by default; to expose to external networks or deploy to production, configure a high-strength `ANYDB_PASSWORD` and `ANYDB_VALKEY_PASSWORD` in `.env` separately and properly manage the access boundary.

3. Check cluster status and probe endpoints:

```bash
docker compose ps
docker compose exec -T tikv curl -fsS http://127.0.0.1:20180/engine_type
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Connect to each compatible protocol port (see `./up.js` output or `.env` for passwords):

```bash
# Connect to the PostgreSQL protocol port
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Connect to the MariaDB protocol port
mysql -h 127.0.0.1 -P 3306 -u anydb

# Connect to the Valkey protocol port (with authentication password)
redis-cli -h 127.0.0.1 -p 6379 -a <ANYDB_VALKEY_PASSWORD> PING
```

## Image Source Code and Public Releases

Multi-architecture lightweight runtime images are packaged based on a Debian minimal unprivileged dynamic runtime environment. The corresponding build scripts and descriptor files are maintained in the container packaging subdirectory of the main source repository: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) and [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
