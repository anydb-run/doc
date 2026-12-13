# anydb_valkey_lua

AnyDB Valkey (Redis) palaiko Lua 5.1 suderinamus skriptus ir Valkey 9 Function vykdomąją aplinką; remiantis bendradarbiavimo modeliu be stovo / registrų asinchronine virtualia mašina varomos saugojimo komandos, nenaudojant gijų pulkų ir neblokavus tarp branduolių.

## Numatytasis RESP2 ir `setresp(3)` įjungia RESP3

- Atitinkant pagrindinio Valkey specifikaciją, kiekvienas `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` kvietimas nepriklausomai su RESP2 inicijuoja skripto vykdymo aplinką, nepaveldėdamas ir neužteršdamas kliento ryšio lygmens protokolo versijos.
- Skriptuose ir Function funkcijose vienu metu prijungiamos globalios `redis` ir `server` sąsajų lentelės; RESP3 galima aiškiai įjungti per `redis.setresp(3)` arba `server.setresp(3)` (bet kada iškvietus `setresp(2)` perjungti atgal), o vėlesni `call` / `pcall` ir grąžinamosios vertės atlieka abipusį tipų konvertavimą pagal naujausią protokolo versiją.
- RESP3 režimu palaikomas pilnas specialiųjų tipų atvaizdavimas: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` ir `{ set = ... }`; grąžinant klientui, duomenys pagal ryšio sesijoje suderintą versiją automatiškai koduojami arba atgal konvertuojami.
