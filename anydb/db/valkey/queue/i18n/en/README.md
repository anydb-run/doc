# anydb_valkey_queue

Blocking operations on lists, streams, and sorted sets all require validating wakeup ordering. The test uses two queue instances sharing the same mock storage, each receiving wakeup notifications independently, to verify whether the writer side can wake up the waiters on the other side.

## Run tests

Run the following commands from the workspace root. The first runs all tests in the queue crate. The second covers blocking reads from streams.

```sh
cargo nextest run -p anydb_valkey_queue
cargo nextest run -p anydb_valkey_queue --test queue stream_blocking::
```

Blocking scenarios for lists and sorted sets are filtered with `list_blocking::` and `zset_blocking::`, respectively. Stream consumer group deletion, overwrite, and expiration reclamation are consolidated in `stream_reclaim::`.
