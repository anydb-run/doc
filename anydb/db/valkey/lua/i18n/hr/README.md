# anydb_valkey_lua

AnyDB Valkey (Redis) podržava skripte u Lua 5.1 i runtime Valkey 9 Function, pokreće naredbe pohrane putem kooperativne asinkrone virtualne mašine bez steka / na temelju registara, bez bazena niti i bez blokiranja između jezgri.

## Zadano je RESP2, a `setresp(3)` omogućuje RESP3

- U skladu s gornjom specifikacijom Valkeyja, svaki poziv `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` ili `FCALL_RO` zasebno inicijalizira okruženje za izvršavanje skripte pomoću RESP2, bez nasljeđivanja ili onečišćavanja verzije protokola na razini klijentske veze.
- Unutar skripti i funkcija istodobno su montirane globalne tablice sučelja `redis` i `server`; RESP3 se može eksplicitno omogućiti pozivom `redis.setresp(3)` ili `server.setresp(3)` (po potrebi se uvijek može pozvati `setresp(2)` za povratak), nakon čega se daljnji pozivi `call` / `pcall` i njihove povratne vrijednosti obrađuju uz dvosmjernu konverziju tipova prema najnovijoj verziji protokola.
- U načinu rada RESP3 podržano je potpuno preslikavanje posebnih tipova: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` i `{ set = ... }`. Pri povratu klijentu podaci se automatski kodiraju ili vraćaju u stariju verziju prema verziji dogovorenoj za sesiju veze.
