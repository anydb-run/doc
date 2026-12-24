# anydb_valkey_lua

AnyDB Valkey(Redis) er kompatibel med Lua 5.1-skript og Valkey 9 Function-kjøretid. Lagringskommandoer drives av en samarbeidende, stabelfri/registrerbasert asynkron virtuell maskin, med null trådpudder og null tverskjernsblokkering.

## Standard er RESP2, og `setresp(3)` aktiverer RESP3

- I samsvar med den oppstrømsspesifikasjonen for Valkey initialiseres skriptkjøringsmiljøet uavhengig med RESP2 for hvert anrop av `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` og `FCALL_RO`, uten å arve eller forurense protokollversjonen på klientforbindelsesnivå.
- Både skript og Function har de globale grensesnitttabellene `redis` og `server` montert samtidig. RESP3 kan aktiveres eksplisitt med `redis.setresp(3)` eller `server.setresp(3)` (man kan også når som helst kalle `setresp(2)` for å bytte tilbake). Påfølgende `call` / `pcall` og returverdier utfører toveis typekonvertering i henhold til den nyeste protokollversjonen.
- I RESP3-modus støttes fullstendig kartlegging av alle spesialtypene `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` og `{ set = ... }`. Ved retur til klienten kodes eller nedgraderes verdien automatisk i henhold til den forhandelte protokollversjonen for forbindingsessjonen.
