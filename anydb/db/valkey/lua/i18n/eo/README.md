# anydb_valkey_lua

AnyDB Valkey(Redis) estas kongrua kun Lua 5.1-skriptoj kaj la Valkey 9 Function-runtaj medioj; ĝi baziĝas sur kunlabora, sensaka/registra asinkrona virtualmaŝino por veturi konservajn komandojn, kun nula fadenaro kaj nula blokado trans kernoj.

## Defaŭlte RESP2; `setresp(3)` aktivigas RESP3

- Konforme al la supraj Valkey-specoj, ĉiu voko de `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` sendepende inicialigas la skriptan ekzekutan medion per RESP2, sen heredi aŭ polui la protokolan version ĉe la nivelo de la klient-konekto.
- En skriptoj kaj Function-oj samtempe estas alŝiritaj la tutmondaj interfaĉaj tabeloj `redis` kaj `server`; oni povas eksplicite aktivigi RESP3 per `redis.setresp(3)` aŭ `server.setresp(3)` (kaj iu ajn momento oni povas voki `setresp(2)` por ŝanți), kaj postaj `call` / `pcall` kaj iliaj revenvaloroj tiam plenumas duflankan tipkonvertadon laŭ la plej nova protokola versio.
- En la RESP3-reĝimo estas subtenata la plena specala tipomapejo por `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` kaj `{ set = ... }`; kiam la rezultoj revenas al la kliento, ili estas aŭtomate koditaj aŭ malsuprenigitaj laŭ la interkonsentita versio de la konekta sesio.
