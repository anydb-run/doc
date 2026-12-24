# anydb_valkey_lua

AnyDB Valkey (Redis) je kompatibilný so skriptami Lua 5.1 aj s runtimeom Valkey 9 Function. Príkazy ukladania riadi kooperatívny asynchrónny virtuálny stroj bez stohu/registrov, s nulovým počtom vlaken v pooli a nulovým blokovanim medzi jadrami.

## Predvolene RESP2; `setresp(3)` povoľuje RESP3

- V súlade so špecifikáciou Valkey sa pri každom volaní `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` prostredie spustenia skriptu nezávisle inicializuje pomocou RESP2 – nezdedí ani nepoškodí protokolovú verziu na úrovni spojeniach s klientom.
- V skriptoch aj v Functione sú súčasne namontované globálne tabuľky rozhraní `redis` a `server`. RESP3 možno explicitne povoliť prostredníctvom `redis.setresp(3)` alebo `server.setresp(3)` (prípadne sa kedykoľvek prepnúť späť volaním `setresp(2)`); následné `call` / `pcall` a návratové hodnoty sa potom obojsmerne prevádzajú podľa najnovšej protokolovej verzie.
- V režime RESP3 je podporované úplné mapovanie špeciálnych typov `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` a `{ set = ... }`; pri vrátení klientovi sa výsledok automaticky zakóduje alebo degraduje podľa verzie dohodnutej v spojení.
