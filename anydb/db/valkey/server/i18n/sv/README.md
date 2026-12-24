# anydb_valkey_server

AnyDB Valkey(Redis) är en tillståndslös flerkärnig server som hanterar anropsplanering, distribuerade `WATCH`/`MULTI`/`EXEC`-transaktioner, ett glesfördelat oändligt logiskt databasutrymme (`u64`), flertyst ACL samt en Pub/Sub-klusterhändelsebuss.

## Protokollpolicyer på anslutnings- och skriptnivå

- Klientportar tillhandahåller som standard tjänster via RESP2 och stöder dynamisk växling mellan `HELLO 2` / `HELLO 3`, samtidigt som de synkront anpassar vitlistan för prenumerationslägeskommandon, blockerade svar och ramformat för pushar.
- Serverns schemaläggningsvägar för Lua och Function (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) startar som standard värdbron med RESP2 för varje anrop. När skriptet anropar `redis.setresp(3)` / `server.setresp(3)` växlas värdens protokollversion, och slutligen skrivs protokollsvar ut enligt den version som anslutningen själv har förhandlat fram. Detta ger fullt stöd för att en RESP2-anslutning ska kunna exekvera RESP3-funktioner och att en RESP3-anslutning ska kunna exekvera RESP2-funktioner.
