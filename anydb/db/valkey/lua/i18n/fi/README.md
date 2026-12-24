# anydb_valkey_lua

AnyDB Valkey (Redis) on yhteensopiva Lua 5.1 -skriptien ja Valkey 9 Function -ajoympäristön kanssa. Se perustuu yhteistoiminnalliseen, pinon- ja rekisterivapaaseen asynkroniseen virtuaalikoneeseen, joka ajaa tallennuskomennot – ilman työläjytyksiä tai ydinrajat ylittävää estoutumista.

## Oletuksena RESP2, ja `setresp(3)` ottaa RESP3:n käyttöön

- Noudattaen ylävirran Valkey-standardeja jokainen `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` tai `FCALL_RO` -kutsu alustaa skriptin suoritusympäristön erikseen RESP2:n avulla eikä peri eikä saastuta asiakasyhteyden protokollaversiota.
- Skripteissä ja Functioneissa on samanaikaisesti käytettävissä `redis`- ja `server`-globaalit rajapintataulukot. RESP3:n voi ottaa käyttöön eksplisiittisesti komennolla `redis.setresp(3)` tai `server.setresp(3)` (tai palata milloin tahansa komennolla `setresp(2)`). Tämän jälkeen kaikki `call` / `pcall` -kutsut ja palautusarvot suorittavat kaksisuuntaisen tyyppimuunnoksen uusimman protokollaversion mukaisesti.
- RESP3-tilassa tuetaan kaikkien erityistyyppien kuvaukset: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` ja `{ set = ... }`. Asiakkaalle palautettaessa ne koodataan automaattisesti yhteyden ja istunnon neuvotun version mukaisesti tai alennetaan vanhemmalle versiolle.
