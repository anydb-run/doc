# anydb_valkey_server

AnyDB Valkey (Redis) on tilaton moniydinpalvelin, joka käsittelee pyyntöjen sovittamisen, hajautetut `WATCH`/`MULTI`/`EXEC`-transaktiot, harvinaiset äärettömät loogiset tietokannat (`u64`), monivuokraisen ACL:n sekä Pub/Sub-klusterin tapahtumaväylän.

## Yhteystason ja skriptitason protokollastrategiat

- Asiakasportti palvelee oletusarvoisesti RESP2-protokollalla ja tukee `HELLO 2` / `HELLO 3`-dynaamista vaihtamista sekä mukauttaa samanaikaisesti tilaustilan komentovalkolistan, estäviä vastauksia ja syöttöruutujen muodot.
- Palvelimen Lua- ja Function-suhjaintiepolut (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) käynnistävät oletusarvoisesti isäntäsiltojen RESP2-protokollalla joka kerran. Kun skripti kutsuu `redis.setresp(3)` / `server.setresp(3)`, isäntäprotokollan versio vaihdetaan, ja lopullinen linjaprotokollavastaus kirjoitetaan yhteyden itse neuvotellun version mukaisesti. Tämä tukee täysin RESP2-yhteyden suorittamaa RESP3-funktiota sekä RESP3-yhteyden suorittamaa RESP2-funktiota.
