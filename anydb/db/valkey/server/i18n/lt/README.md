# anydb_valkey_server

AnyDB Valkey (Redis) – be būsena daugiabranduolis serveris, atsakingas už užklausų paskirstymą, paskirstytas `WATCH`/`MULTI`/`EXEC` transakcijas, retas begalines loginius duomenų bazes (`u64`), daugiaklientius ACL bei Pub/Sub klasterio įvykių magistralę.

## Ryšio ir scenarijaus lygmens protokolų strategijos

- Kliento prievartas pagal numatytuosius nustatymus teikia paslaugas naudojant RESP2 ir palaiko dinaminį perjungimą tarp `HELLO 2` / `HELLO 3`, sinchroniškai pritaikydamas prenumeratos režimo komandų baltąjį sąrašą, blokuojamus atsakymus bei pranešimų rėmelių formatus.
- Serverio Lua ir funkcijų tvarkymo keliai (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) pagal numatytuosius nustatymus kiekvieną kartą paleidžia priimančiąją jungtį su RESP2; kai scenarijuje iškviečiami `redis.setresp(3)` / `server.setresp(3)`, priimančiosios protokolo versija pakeičiama, o galutinis protokolinis atsakymas siunčiamas pagal paties ryšio suderintą versiją. Taip visiškai palaikoma RESP3 funkcijų vykdymas per RESP2 ryšį ir RESP2 funkcijų vykdymas per RESP3 ryšį.
