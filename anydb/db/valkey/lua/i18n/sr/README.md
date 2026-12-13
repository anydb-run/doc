# anydb_valkey_lua

AnyDB Valkey (Redis) kompatibilan je sa Lua 5.1 skriptama i Valkey 9 Function runtime-om; na osnovu kooperativne asinhronne virtuelne mašine bez steka/registara pokreće komande za skladištenje, sa nulom nitnih bazena i nulom blokiranja između jezgara.

## Podrazumevano se koristi RESP2, dok `setresp(3)` uključuje RESP3

- U skladu sa specifikacijom Valkey-a iz izvora, svaki poziv komandi `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL`, `FCALL_RO` nezavisno inicijalizuje okruženje za izvršavanje skripte preko RESP2, bez nasleđivanja ili zagađivanja verzije protokola na nivou klijentske veze.
- Unutar skripti i Function-ova istovremeno su montirane globalne tabele interfejsa `redis` i `server`; RESP3 se može eksplicitno uključiti putem `redis.setresp(3)` ili `server.setresp(3)` (u bilo kom trenutku pozivom `setresp(2)` može se preći nazad), a naknadni pozivi `call` / `pcall` i povratne vrednosti izvršavaju dvosmernu konverziju tipova u skladu sa najnovijom verzijom protokola.
- U RESP3 režimu podržano je kompletno mapiranje specijalnih tipova: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` i `{ set = ... }`; pri povratu klijentu vrednosti se automatski kodiraju ili se vraćaju u nižoj verziji u skladu sa verzijom dogovorenom u sesiji veze.
