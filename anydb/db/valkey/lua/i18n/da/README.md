# anydb_valkey_lua

AnyDB Valkey(Redis) er kompatibel med Lua 5.1-scripts og Valkey 9 Function-køretider, driver lagerkommandoer via en samarbejdende, stak- og registerfri asynkron virtuel maskine, med nul trådpuljer og nul kerneoverskridende blokering.

## Standard er RESP2, og `setresp(3)` aktiverer RESP3

- I overensstemmelse med opstrøms-Valkey-specifikationen initialiseres script-køremiljøet ved hver `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` og `FCALL_RO`-kald separat med RESP2, uden at arve eller forurene klientforbindelsens protokolversion.
- I scripts og Functioner er både `redis` og `server` globale grænsefladestabeller monteret samtidigt, og RESP3 kan eksplicit aktiveres via `redis.setresp(3)` eller `server.setresp(3)` (også når som helst kalde `setresp(2)` for at skifte tilbage), hvorefter `call` / `pcall`-kald og returværdier udfører tovejs typekonvertering i henhold til den seneste protokolversion.
- I RESP3-tilstand understøttes den fulde mappning af de særlige typer `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` og `{ set = ... }`; ved returnering til klienten koderes eller nedgraderes output automatisk i henhold til den for forbindelsessessionen aftalte protokolversion.
