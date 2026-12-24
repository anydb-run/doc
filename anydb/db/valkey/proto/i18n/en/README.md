# anydb_valkey_proto

Core package for AnyDB Valkey (Redis) wire protocol encoding/decoding, providing streaming zero-copy RESP2/RESP3 frame parsing, metadata structures for 451 commands, and multi-version response writers.

## Protocol negotiation and default compatibility with RESP2

- New client connections and internal script invocations uniformly start with RESP2 as the default protocol, and switch the connection version via `HELLO 2` / `HELLO 3` and `RESET`.
- `ScriptReply` and the response encoder have built-in complete RESP2 fallback rules: RESP3 null values, booleans, double-precision floats, maps, sets, pushes, and verbatim strings are automatically written in RESP2 sessions as `$ -1`, `:1 / :0`, bulk strings, and flat arrays per Valkey 9.2 rules.
- Command and argument payloads are always kept binary-safe (raw `&[u8]` slices), without forced UTF-8 casting or character truncation.
