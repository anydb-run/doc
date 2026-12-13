# anydb_valkey_server

Az AnyDB Valkey (Redis) állapotmentes, többmagos kiszolgáló, amely kezeli a kérésütemezést, az elosztott `WATCH`/`MULTI`/`EXEC` tranzakciókat, a ritka, végtelen logikai adatbázisokat (`u64`), a többtenantes ACL-eket és a Pub/Sub klaszteres eseménybuszt.

## Kapcsolati és szkriptszintű protokollstratégiák

- A kliensport alapértelmezés szerint RESP2 protokollon keresztül nyújt szolgáltatást, támogatja a `HELLO 2` / `HELLO 3` dinamikus váltását, és szinkronizáltan alkalmazkodik az előfizetéses mód parancs-fehérlistájához, a blokkolt válaszokhoz és a push-keretek formátumához.
- A kiszolgáló Lua- és Function-ütemezési útvonalai (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) alapértelmezés szerint minden alkalommal RESP2 protokollal indítják el a gazdahidat; amikor a szkript `redis.setresp(3)` / `server.setresp(3)` hívást végez, a gazda protokollverziója átvált. Végül a válaszokat a kapcsolat által kialkudott verzió szerinti vonali protokollal írja ki, teljes mértékben támogatva, hogy RESP2-kapcsolat RESP3-függvényt, illetve RESP3-kapcsolat RESP2-függvényt hajtson végre.
