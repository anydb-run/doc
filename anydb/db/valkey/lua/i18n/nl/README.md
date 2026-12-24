# anydb_valkey_lua

AnyDB Valkey(Redis) is compatibel met Lua 5.1-scripts en de Valkey 9 Function-runtime; opslagcommando's worden bestuurd via een collaboratieve, asynchrone virtuele machine zonder stack of registers, met nul threadpools en nul cross-core-blokkades.

## Standaard RESP2; `setresp(3)` schakelt RESP3 in

- In lijn met de upstream-Valkey-specificatie wordt bij elke aanroep van `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` of `FCALL_RO` de script-runtimeomgeving onafhankelijk geïnitialiseerd met RESP2, zonder de protocolversie op clientverbinding-niveau te overerven of te verstoren.
- Binnen scripts en Functions worden zowel de `redis`- als de `server`-globale interfacetabellen tegelijkertijd geladen; RESP3 kan expliciet worden ingeschakeld via `redis.setresp(3)` of `server.setresp(3)` (ook op elk moment `setresp(2)` aanroepen om terug te schakelen); latere `call` / `pcall`-aanroepen en retourwaarden voeren de bidirectionele typeconversie uit volgens de nieuwste protocolversie.
- In de RESP3-modus worden alle speciale typen volledig gemapt: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` en `{ set = ... }`; bij terugkeer naar de client worden ze automatisch gecodeerd of gedowngraded op basis van de onderhandelde versie van de verbindingssessie.
