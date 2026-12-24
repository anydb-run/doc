# anydb_valkey_lua

AnyDB Valkey(Redis) är kompatibelt med Lua 5.1-skript och Valkey 9 Function-körningstider, driver lagringskommandon via en samarbetsinriktad, stacklös, registerbaserad asynkron virtuell maskin, med noll trådpooler och noll kärnövergripande blockeringar.

## Standardmässigt RESP2; `setresp(3)` aktiverar RESP3

- I enlighet med den uppströms Valkey-specifikationen initieras skriptkörningsmiljön oberoende med RESP2 för varje anrop av `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` och `FCALL_RO`, utan att ärlva eller påverka klientanslutningens protokollversion.
- Internt i skript och Function monteras globala gränssnittstabellerna `redis` och `server`. RESP3 kan explicit aktiveras med `redis.setresp(3)` eller `server.setresp(3)` (och kan när som helst återväxa med `setresp(2)`). Därefter utförs tvåvägs typkonvertering för efterföljande `call` / `pcall` samt returvärden enligt den senaste protokollversionen.
- I RESP3-läge stöds fullständig mappning av specialtyperna `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` och `{ set = ... }`; vid återgivning till klienten kodas eller nedgraderas utdata automatiskt enligt den för anslutningssessionen förhandlade protokollversionen.
