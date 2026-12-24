# anydb_valkey_lua

Ang AnyDB Valkey (Redis) ay tugma sa Lua 5.1 script at Valkey 9 Function runtime; batay sa collaborative, stackless/register-based na asynchronous virtual machine upang i-drive ang storage command, na walang thread pool at walang cross-core blocking.

## Default na RESP2, at ang `setresp(3)` ay nag-e-enable ng RESP3.

- Ayon sa upstream Valkey specification, bawat tawag sa `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, at `FCALL_RO` ay nagsisimula nang hiwalay gamit ang RESP2 upang i-initialize ang script execution environment, at hindi nagmamana o nagdudulot ng polusyon sa connection-level na protocol version ng client.
- Sa loob ng script at Function, sabay-sabay na naka-mount ang `redis` at `server` global interface table; maaaring tahasang i-enable ang RESP3 gamit ang `redis.setresp(3)` o `server.setresp(3)` (maaari ring tumawag sa `setresp(2)` anumang oras para bumalik), at ang mga susunod na `call`/`pcall` at return value ay dadaan sa bidirectional type conversion ayon sa pinakabagong protocol version.
- Sa RESP3 mode, sinususuportahan ang kumpletong set ng espesyal na uri ng mapping: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }`, at `{ set = ... }`; kapag ibabalik sa client, awtomatikong i-encode o i-downgrade ang output ayon sa negotiated version ng connection session.
