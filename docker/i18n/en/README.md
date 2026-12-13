# AnyDB Container Orchestration and Local Development Environment

Container orchestration configurations for quickly spinning up an AnyDB demo cluster and a one-stop local development and debugging environment, with out-of-the-box persistent data volume mounts and built-in admin console access.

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

## Directory Overview

- `.env.example`: Example environment variable file for the demo cluster, including default image tags, host loopback-mapped ports, and sample credentials
- `docker-compose.yml`: Lightweight demo cluster orchestration file that starts the metadata scheduler, key-value storage nodes, and main service in sequence
- `conf/anydb.nt`: Main service configuration template inside the container, configured by default to connect to the scheduler within the same network and expose compatibility protocol ports
- `conf/pd.toml`: Single-replica metadata scheduler configuration
- `conf/tikv.toml`: Distributed storage configuration with second-generation interfaces and TTL-based cleanup enabled
- `conf/pgadmin/servers.json`: Pre-configured passwordless connection parameter list; backend login passwords are injected automatically via environment variables
- `dev/docker-compose.yml`: Local development and debugging orchestration file that adds a login-free console service on top of the demo cluster
- `dev/up.js`: One-click script to initialize keys and system language, then launch all development services
- `dev/down.js`: Script to stop the development cluster; local persistent data directories are preserved by default

## One-Click Local Development Environment

Ideal for everyday local development and integration testing; starts the metadata node, storage engine, main service, and built-in admin console simultaneously:

```bash
cd dev
./up.js
```

The startup script automatically performs the following setup:

- On first run, it generates a local environment config file readable only by the current user, writing randomly generated backend database and cache connection passwords to keep credentials out of command-line arguments or repository history
- It automatically detects the host operating system's UI language and writes it into the console preference, eliminating the need to manually switch languages or enter console login credentials
- A connection entry is pre-configured in the console, so you can open the database and table management interface directly without manually filling in host addresses or database passwords
- Once startup is complete, a browser is automatically launched in desktop environments to open the console, and all protocol connection commands along with the cache access password are printed

Common parameter descriptions:

- `--pull`: Pull the latest image from the public registry before starting
- `--no-open`: Skip automatically launching a browser window after startup and language configuration are complete
- `--context`: Explicitly specify the container engine context name; if omitted, available daemons are auto-detected
- `--lang`: Manually override the UI language code; if omitted, it auto-matches the host system language

Stop the development cluster:

```bash
# Stop and remove containers only; persistent data and local password config are retained
./down.js

# Stop containers and also clear the persistent data directory
./down.js --clean
```

## Starting the Demo Cluster

The following orchestration is suitable for minimal verification or server trial runs, explicitly mounting persistent directories to the host working directory:

1. Create the persistent mount directory and start in the background:

```bash
mkdir -p data/pd data/tikv
docker compose up -d
```

2. Host-to-container data volume mappings are as follows:

- `./data/pd` is mounted to the scheduler container directory `/pd-data`, persistently storing cluster topology and timestamp state
- `./data/tikv` is mounted to the storage container directory `/tikv-data`, persistently storing underlying key-value data and logs

The demo orchestration binds only to the host loopback address by default and enables password-free local quick-trial access via environment variables; to expose it publicly or deploy to production, refer to the example environment file to configure access credentials independently and remove the password-free flag.

3. Check cluster status and probe endpoints:

```bash
docker compose ps
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor
curl -sf http://127.0.0.1:9187/healthz && echo ""
```

4. Connect to each compatibility protocol port for a trial:

```bash
# Connect to the PostgreSQL protocol port
psql -h 127.0.0.1 -p 5432 -U anydb -d anydb -c "SELECT version();"

# Connect to the MariaDB protocol port
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Connect to the Valkey protocol port
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Check disk writes, stop, or reset data:

```bash
ls -lh data/tikv data/pd
docker compose down
rm -rf data/pd data/tikv
```

## Image Source Code and Public Releases

Multi-architecture lightweight runtime images are packaged based on a Debian minimal unprivileged dynamic runtime environment. The corresponding build scripts and descriptor files are maintained in the container packaging subdirectory of the main source repository: [GitHub](https://github.com/anydb-run/anydb/tree/main/docker/anydb) and [AtomGit](https://atomgit.com/anydb/anydb/tree/main/docker/anydb).
