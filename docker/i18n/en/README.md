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

- `--pull`: Pull the latest image from the public registry before starting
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
docker compose up -d
```

2. Host-to-container data volume mappings are as follows:

- `./data/pd` is mounted to the scheduler container directory `/pd-data`, persistently storing cluster topology and timestamp state
- `./data/tikv` is mounted to the storage container directory `/tikv-data`, persistently storing underlying key-value data and logs

The orchestration binds to the host loopback address `127.0.0.1` by default; to expose to external networks or deploy to production, configure a high-strength `ANYDB_PASSWORD` and `ANYDB_VALKEY_PASSWORD` in `.env` separately and properly manage the access boundary.

3. Check cluster status and probe endpoints:

```bash
docker compose ps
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
