# anydb_valkey_lua

AnyDB Valkey (Redis) ühildub Lua 5.1 skriptide ja Valkey 9 Functioni käitumiskeskkonnaga, kasutades koostööpõhist varusteta/registreideta asünkroonset virtuaalmasinat salvestuskäskude juhtimiseks, ilma töötlusvoogude basseinita ja ilma tuumadevaheliste ummikuteta.

## Vaikimisi RESP2 ja `setresp(3)` lubab RESP3-i.

- Üleseelise Valkey spetsifikatsioonile vastavalt algsetakse iga `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` või `FCALL_RO` kõne puhul skripti käitumiskeskkond eraldi RESP2 alusel, ilma klientühenduse taseme protokolliversiooni pärimata ega saastamata.
- Nii skriptides kui Functionides on korraga kinnitatud `redis` ja `server` globaalsed liidesetabelid; RESP3-i saab selgesõnaliselt lubada `redis.setresp(3)` või `server.setresp(3)` abil (samuti on võimalik igal ajal `setresp(2)` abil tagasi lülitada). Järgnevad `call` / `pcall` ning tagastusväärtused viivitamatult teostavad kahesuunalise tüübikonvertsiooni vastavalt viimasele protokolliversioonile.
- RESP3 režiimis toetatakse kõiki spetsiaalseid tüüpide kaardistusi: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` ja `{ set = ... }`. Kliendile tagastamisel kodeeritakse või allapoole konverteeritakse automaatselt ühenduse seansi läbiräägitud versiooni järgi.
