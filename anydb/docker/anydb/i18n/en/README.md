# AnyDB Containerized Deployment and Image Publishing

Provides multi-architecture container images for AnyDB, a local demo orchestration cluster, and public release tooling.

The image is built on a minimal dynamic runtime, balancing compact size with external extension capability, ready out of the box to connect to a TiKV cluster and experience PostgreSQL, MariaDB, and Valkey protocol services.

## Directory Layout

- `.dockerignore`: Build context allowlist, passing through only compiled artifacts and default configuration directories
- `.env`: Default image tags and host-mapped port environment variables for the demo orchestration
- `Dockerfile`: Lightweight runtime image definition for cross-architecture artifact packaging
- `Dockerfile.source`: Standalone multi-stage source build definition for environments without a cross-compiler
- `dist.js`: Bun-based cross-architecture compilation and public registry push script
- `docker-compose.yml`: Single-node demo cluster orchestration file with explicitly mounted persistent data directories
- `conf/anydb.nt`: Main service configuration template inside the container, connecting to the PD node on the same network by default
- `conf/pd.toml`: Single-replica PD service configuration
- `conf/tikv.toml`: TiKV storage configuration with v2 API and TTL enabled

## Image Selection and Build Strategy

- The runtime base uses the unprivileged variant of [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), retaining only minimal runtime shared libraries and certificates, stripping the shell interpreter and package manager, reducing size while preserving the ability to dynamically load external PostgreSQL extensions
- At compile time, full LTO, single compilation unit, direct abort unwind strategy, and symbol stripping are enabled; dual-architecture executables are produced via cross-compilation on the host and packaged directly into the base image
- On the processor instruction baseline, desktop and server platforms require AVX2 and AES instruction set support, while embedded and high-density server platforms require extended cryptography and vector instruction set support

## Starting the Demo Cluster

The orchestration below starts the metadata scheduling node, distributed key-value storage node, and main service simultaneously, mounting persistent data directories directly to host working directories for observing disk writes and retaining state after container rebuilds.

1. Create the host persistent mount directories and start the cluster in the background:

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. The host-to-container data volume mappings are as follows:

- `./data/pd` mounts to the scheduler node at `/pd-data`, persisting cluster topology and timestamp allocation state
- `./data/tikv` mounts to the storage node at `/tikv-data`, persisting underlying key-value and log data

The demo orchestration binds only to the host loopback address `127.0.0.1` by default, and enables quick local trial of the passwordless access protocol via the environment variable `ANYDB_VALKEY_ALLOW_NO_PASSWORD`; for production deployment, remove this environment variable and set `ANYDB_VALKEY_PASSWORD` instead.

3. Check cluster health status and built-in probe endpoints:

```bash
# Check container runtime and health check status
docker compose ps

# Run the built-in diagnostic tool to verify connectivity to the metadata node, storage engine, and protocol listeners
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Access the admin-side health and liveness probes
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Connect to each protocol listening port for read/write experience:

```bash
# Connect to the PostgreSQL protocol port
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Connect to the MariaDB protocol port
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Connect to the Valkey protocol port
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Inspect persistent directories, stop and reset data:

```bash
# Inspect persistent data files under the host mount directories
ls -lh data/tikv data/pd

# Stop and tear down containers only, preserving host disk data for next restore
docker compose down

# Clear local data directories when a fresh cluster initialization is needed
rm -rf data/pd data/tikv
```

If the host has a separately named daemon context enabled, append the `--context` flag or export the corresponding environment variable before running the orchestration command.

## Building and Publishing to Public

### Environment Requirements

- The Bun runtime required to run the release script
- Toolchain configured with a specified nightly Rust compiler version and std source components
- Zig and wrapper builder for cross-architecture compilation
- Container engine environment with pre-authenticated login to the target public image registry

### One-Click Release Pipeline

After entering the container directory, run preview, public push, or local single-architecture verification as needed:

```bash
cd anydb/docker/anydb

# Preview the detected context, registry name, version, and pending command sequence
./dist.js --dry-run

# Cross-compile dual-architecture artifacts, build a multi-arch manifest image, and push to the public registry
./dist.js

# Build a current-architecture image locally for verification only, without pushing to public
./dist.js --no-push --platforms linux/arm64
```

Common script options:

- `--image`: Override the target image registry name; when omitted, reads the environment variable or the default registry of the logged-in account
- `--tag`: Append a specified release image tag; by default publishes the version tag, version-plus-commit-sha tag, and the default latest tag simultaneously
- `--platforms`: Override the target build platform list; defaults to covering common PC and cloud VM processor architectures
- `--glibc`: Override the target C runtime minimum compatibility version suffix
- `--context`: Explicitly specify the container engine context name; when omitted, probes surviving nodes automatically in sequence
- `--builder`: Override the multi-architecture builder instance name
- `--skip-build`: Skip the compiler build step and directly repack existing release artifacts from the local target directory
- `--no-push`: Disable public push; for single-platform builds, loads the image into the local registry directly
- `--dry-run`: Print only the parsed results and command plan without triggering actual compilation or image push

### Standalone Multi-Stage Source Build

In CI environments without pre-installed cross-compilers, run the standard multi-stage descriptor from the code workspace root to complete packaging and push:

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
