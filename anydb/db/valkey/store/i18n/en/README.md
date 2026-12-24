# anydb_valkey_store

Storage tests verify both command results and underlying records. For example, the sharded counter test reads the increments from each shard and validates their sum. The concurrency test pauses writes at transaction pre-write to control the ordering of two operations.

## Running Tests

Run the following commands from the workspace root. The first runs all tests in the storage crate. The second covers counter conflicts and stale version reclamation.

```sh
cargo nextest run -p anydb_valkey_store
cargo nextest run -p anydb_valkey_store --test store fence::
```

The memory peak test for geo-search uses a dedicated global allocator and is compiled separately as `geo_limit_test`. Running only `--test store` does not include this group of tests.

```sh
cargo nextest run -p anydb_valkey_store --test geo_limit_test
```
