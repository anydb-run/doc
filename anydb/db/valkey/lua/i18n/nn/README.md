# anydb_valkey_lua

AnyDB Valkey(Redis) er kompatibelt med Lua 5.1-skript og Valkey 9 Function-køretid, driv lagringskommandoar via ein samarbeidande, stabel- og registerbasert asynkron virtuell maskin, med null trådpoolar og null blokkering på tvers av kjernar.

## Standard er RESP2, og `setresp(3)` aktiverer RESP3

- I samsvar med den opphavlege Valkey-spesifikasjonen blir kvar `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` og `FCALL_RO`-kall uavhengig initialisert med RESP2 for skriptkjøringsmiljøet, utan å arve eller forureine protokollversjonen på klientforbindingsnivå.
- Både skript og Function monterer dei globale grensesnitttabellene `redis` og `server` internt. RESP3 kan aktiverast eksplisitt med `redis.setresp(3)` eller `server.setresp(3)` (ein kan også kalle `setresp(2)` når som helst for å byte tilbake). Påfølgjande `call` / `pcall` og returverdiar utfører deretter tovegs typekonvertering i samsvar med den nyaste protokollversjonen.
- I RESP3-modus blir alle dei spesielle typene i heilskap kartlagte: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` og `{ set = ... }`. Når verdiane sendast tilbake til klienten, blir dei automatisk koderte eller nedgraderte i samsvar med den forhandla versjonen for forbindinga.
