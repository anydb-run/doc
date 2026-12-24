# anydb_valkey_server

AnyDB Valkey(Redis) er en tilstandsløs, flerkernet server, der håndterer forespørgselsplanlægning, distribuerede `WATCH`/`MULTI`/`EXEC`-transaktioner, sparsomme ubegrænsede logiske databaser (`u64`), multi-tenant ACL'er samt en Pub/Sub-klusterbegivenhedsbus.

## Protokollpolitikker på forbindelses- og scriptniveau

- Klientporten yder som standard service via RESP2 og understøtter dynamisk skift mellem `HELLO 2` / `HELLO 3` med synkron tilpasning af kommando-whitelist for abonnementsmønstre, blokerede svar og push-rammeformater.
- Serverens planlægningsstier for Lua og Function (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) starter som standard hver gang værtbroen med RESP2. Når et script kalder `redis.setresp(3)` / `server.setresp(3)`, skiftes værtens protokolversion, hvorefter protokolresponsen skrives ud over forbindelsen i den version, som forbindelsen selv har forhandlet. Understøtter fuldt ud RESP2-forbindelser, der eksekverer RESP3-funktioner, samt RESP3-forbindelser, der eksekverer RESP2-funktioner.
