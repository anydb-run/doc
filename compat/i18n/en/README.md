# AnyDB Compatibility Test Suite

AnyDB multi-protocol (PostgreSQL 19 / MariaDB 11.8 / Oracle IvorySQL / Valkey 8.1+) compatibility evaluation, upstream test suite syntax conversion scripts, and headless end-to-end verification repository for mainstream open-source applications and management tools.

## Directory Structure

- `pg/`: PostgreSQL 19 error code synchronization, syntax regression converter, `pgadmin_e2e`, `pg/app/miniflux` application end-to-end verification, and standalone `pg/regress` crate
- `mariadb/`: MariaDB 11.8 MTR test conversion and PHP/Node/Go/phpMyAdmin compatibility suite
- `oracle/`: IvorySQL regression suite, Oracle data dictionary, and JVM/Python/DBeaver compatibility suite
- `valkey/`: Valkey Tcl test conversion and BullMQ/asynq/Redisson/RedisInsight suite
- Upstream references and read-only source listings of competing products are independently maintained in the peer [ref](https://atomgit.com/anydb/ref) repository (e.g., `../ref/protocol/postgres`)
