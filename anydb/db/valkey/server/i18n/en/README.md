# anydb_valkey_server

AnyDB Valkey (Redis) stateless multi-core server, handling request scheduling, distributed `WATCH`/`MULTI`/`EXEC` transactions, sparse unbounded logical databases (`u64`), multi-tenant ACL, and the Pub/Sub cluster event bus.

## Connection-Level and Script-Level Protocol Policies

- Client ports serve in RESP2 by default, with dynamic switching via `HELLO 2` / `HELLO 3` and synchronized adaptation of the subscription-mode command whitelist, blocking replies, and push frame format.
- Server-side Lua and Function dispatch paths (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) launch the host bridge with RESP2 by default on each invocation; when a script calls `redis.setresp(3)` / `server.setresp(3)`, the host protocol version switches accordingly. Wire-protocol responses are ultimately written per the connection's own negotiated version, fully supporting RESP2 connections executing RESP3 functions and RESP3 connections executing RESP2 functions.
