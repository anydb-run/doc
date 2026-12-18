# anydb_valkey_lua

AnyDB's Valkey (Redis)–compatible Lua 5.1 scripting and Valkey 9 Function runtime, driven by a cooperative stackless/register-based async VM that executes storage commands with zero thread pools and zero cross-core blocking.

## Script Time Limits

Scripts, coroutines, and database commands invoked by scripts share the current request's CPU budget. The virtual machine checks the budget at loop back-edges, instruction checkpoints, and string pattern backtracking. Scripts do not consume CPU time while waiting for storage responses.

Neither `pcall` nor coroutine resumption can suppress a CPU budget overrun. Instruction quotas and external cancellation remain in effect independently; whichever condition triggers first terminates the script.

## Default RESP2, with `setresp(3)` enabling RESP3

- Aligned with the upstream Valkey specification, every `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, and `FCALL_RO` call independently initializes the script runtime in RESP2, without inheriting or polluting the client connection-level protocol version.
- Both the `redis` and `server` global interface tables are mounted inside scripts and Functions; RESP3 can be explicitly enabled via `redis.setresp(3)` or `server.setresp(3)` (or switched back at any time with `setresp(2)`), after which subsequent `call` / `pcall` invocations and return values perform bidirectional type conversion according to the latest protocol version.
- In RESP3 mode, full special-type mapping is supported for `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }`, and `{ set = ... }`; when returning to the client, values are automatically encoded or downgraded per the protocol version negotiated on the connection session.
