# AnyDB Container Orchestration and Local Development Environment

Provides a layered AnyDB single-node hyperconverged deployment orchestration and a local all-in-one development and debugging environment, with out-of-the-box persistent data volume mounting and integrated passwordless pgAdmin 4, phpMyAdmin, and DbGate consoles whose interface language matches the host system automatically.

## Cloning the Deployment Repository

Clone the deployment directory from the public code hosting repository to start immediately without downloading the full source repository:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker
```

On China-based networks, you can also clone from the AtomGit source:

```bash
git clone --depth 1 https://atomgit.com/anydb/docker.git anydb-docker
cd anydb-docker
```

## Directory Layout

- `docker-compose.yml`: Minimal single-node orchestration running hyperconverged `anydbd` with a persistent mount at `./data/anydb`
- `up.js`: One-click startup script for the minimal node, generating high-strength random secrets in `.env`
- `dev.js`: One-click local development startup script launching `anydbd` alongside auto-discovered `./panel/` consoles
- `down.js`: Unified stop script preserving `./data/` by default; pass `--clean` to remove local persistent state
- `lib/docker.js`: Shared logic for container context detection, Compose invocation, persistent directory initialization, and readiness waits
- `lib/env.js`: Command-line argument parsing, `.env` secret generation (`0600`), and endpoint summary formatting
- `lib/lang.js`: Host OS language detection and multi-console language mapping
- `.env.example`: Sample environment variables file with default image tag and host loopback ports
- `conf/anydb.nt`: Default in-container configuration for `anydbd` exposing PG, MariaDB, Valkey, and admin ports

## One-Click Local Development Environment

Ideal for daily local development and integration testing, launching `anydbd` together with auto-discovered control panels:

```bash
./dev.js
```

Common parameter descriptions:

- `--pull`: Pull the latest image from the public registry before starting
- `--no-open`: Skip automatically opening a browser window after startup completes
- `--context`: Explicitly specify the Docker context name
- `--lang`: Manually override the console UI language code

Stop the environment:

```bash
# Stop and remove containers only; persistent data and local password config are retained
./down.js

# Stop containers and also clear the persistent data directory
./down.js --clean
```

## Start the Minimal Node

When only the database and cache service is needed (no web consoles), run `./up.js` or native Docker Compose directly:

```bash
./up.js
```

Or start directly with native Docker Compose:

```bash
mkdir -p data/anydb
docker compose up -d
```

Check status and probe endpoints:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

Connect to each compatible protocol port (see `./up.js` output or `.env` for passwords):

```bash
# Connect to the PostgreSQL protocol port
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Connect to the MariaDB protocol port
mysql -h 127.0.0.1 -P 3306 -u anydb

# Connect to the Valkey protocol port (with authentication password)
redis-cli -h 127.0.0.1 -p 6379 -a <ANYDB_VALKEY_PASSWORD> PING
```
