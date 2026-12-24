# anydb_valkey_server

AnyDB Valkey (Redis) je bezstavový viacjadrový server, ktorý zabezpečuje plánovanie požiadaviek, distribuované transakcie `WATCH`/`MULTI`/`EXEC`, riedku nekonečnú logickú databázu (`u64`), viaczákaznícku ACL a eventovú zbernicu klastera Pub/Sub.

## Protokółové stratégie na úrovni spojenia a skriptu

- Klientsky port predvolne poskytuje službu vonkajším klientom cez RESP2, podporuje dynamické prepínanie `HELLO 2` / `HELLO 3` a synchronizovane prispôsobuje biele zoznamy príkazov pre režim odberu, blokovanie odpovedí a formáty push rámcov.
- Plánovacie cesty serverového Lua a funkcií (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) predvolne pri každom spustení inicializujú hostiteľský most cez RESP2. Keď skript zavolá `redis.setresp(3)` / `server.setresp(3)`, prepne sa verzia hostiteľského protokolu; výsledná linková protokolová odpoveď sa napokon napíše podľa verzie dohodnutej pre dané spojenie, čím sa plne podporuje vykonávanie funkcií RESP3 zo spojenia RESP2 aj vykonávanie funkcií RESP2 zo spojenia RESP3.
