# anydb_valkey_lua

AnyDB Valkey (Redis) je združljiv s skripti Lua 5.1 in Valkey 9 Function runtimeom; shranjevalne ukaze poganja prek sodelovalne, brezskladne/registratorske asinhroni virtualni mašine, s praznim bazenom niti in brez blokiranja med jedri.

## Privzeto RESP2; `setresp(3)` omogoči RESP3

- V skladu s specifikacijo zgornjega Valkeyja se ob vsakem klicu `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` okolje za izvajanje skripta samostojno inicializira z RESP2, ne da bi podedoval ali onesnažil različico protokola na ravni stranske povezave.
- V skriptih in funkcijah sta hkrati nameščeni globalni vmesniški tabeli `redis` in `server`; RESP3 je mogoče eksplicitno omogočiti z `redis.setresp(3)` ali `server.setresp(3)` (po želji pa se lahko kadar koli preklopi nazaj z `setresp(2)`), nato pa se nadaljnji klici `call` / `pcall` in njihove povratne vrednosti obdelujejo z dvosmerno pretvorbo tipov glede na najnovejšo različico protokola.
- V načinu RESP3 so podprte polne preslikave vseh posebnih tipov `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` in `{ set = ... }`; ob vračilu stranki se izhod samodejno kodira ali degradira glede na različico protokola, dogovorjeno za sejo povezave.
