# anydb_valkey_lua

AnyDB Valkey(Redis) Lua 5.1-skrip-tegenkoms en Valkey 9 Function-uitvoeringstyd, gebaseer op 'n samewerkende stapellose/regsiter-asinkronie virtuele masjien wat stooropdragte dryf, nul draadpoele en nul kernoorskrydende blokkering.

## Standaard RESP2 en `setresp(3)` skakel RESP3 aan

- In ooreenstemming met die stroomop Valkey-standaard word elke aanroep van `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` onafhanklik met RESP2 geïnitialiseer om die skriptuitvoeringsomgewing op te stel, sonder om die protokolweergawe op kliëntverbindingvlak oor te neem of te besoedel.
- Binne skripte en Functions word die globale koppelvlaktabloue `redis` en `server` gelyktydig gekoppel; RESP3 kan eksplisiet met `redis.setresp(3)` of `server.setresp(3)` aangeskakel word (en `setresp(2)` kan enige tyd aangeroep word om terug te skakel); daaropvolgende `call` / `pcall`-aanroepe en terugwaardes word dan volgens die jongste protokolweergawe in albei rigtings omgeskakel.
- In RESP3-modus word die volledige reeks spesiale tipe-toewysings ondersteun: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` en `{ set = ... }`; wanneer aan die kliënt terugbesorg word, word dit outomaties volgens die weergawe wat deur die verbindingsessie ooreengekom is, gekodeer of afgegradeer.
