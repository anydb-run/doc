# anydb_valkey_lua

AnyDB Valkey(Redis) és compatible amb scripts de Lua 5.1 i amb l'entorn d'execució de Valkey 9 Function; es basa en una màquina virtual asíncrona col·laborativa sense pila ni registres per impulsar els comandaments d'emmagatzematge, sense cap grup de fils ni bloqueig entre nuclis.

## Per defecte s'utilitza RESP2, i `setresp(3)` habilita RESP3

- En aliniament amb l'especificació amunt de Valkey, cada crida a `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` o `FCALL_RO` inicialitza de manera independent l'entorn d'execució del script mitjançant RESP2, sense heretar ni contaminar la versió del protocol a nivell de connexió del client.
- A l'interior dels scripts i les Function s'adossen simultàniament les taules d'interfície globals `redis` i `server`; es pot habilitar explícitament RESP3 mitjançant `redis.setresp(3)` o `server.setresp(3)` (i també es pot tornar a `setresp(2)` en qualsevol moment); després, els `call` / `pcall` i els valors retornats executeixen la conversió bidireccional de tipus segons l'última versió del protocol.
- En mode RESP3 es suporten tots els mapatges de tipus especials: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` i `{ set = ... }`; en retornar-los al client, es codifiquen automàticament o es degraden segons la versió del protocol negociada per la sessió de connexió.
