# anydb_valkey_server

AnyDB Valkey (Redis) è un server stateless multi-core che gestisce la schedulazione delle richieste, le transazioni distribuite `WATCH`/`MULTI`/`EXEC`, database logici sparsi e illimitati (`u64`), ACL multi-tenant e un event bus di cluster per Pub/Sub.

## Strategie di protocollo a livello di connessione e a livello di script

- Le porte dei client offrono il servizio in modalità RESP2 per impostazione predefinita, con supporto al commutamento dinamico `HELLO 2` / `HELLO 3` e adeguamento sincronizzato della whitelist dei comandi in modalità di sottoscrizione, delle risposte bloccanti e del formato dei frame di push.
- I percorsi di schedulazione Lua e Function lato server (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) avviano per impostazione predefinita un bridge host in RESP2 a ogni esecuzione; quando lo script chiama `redis.setresp(3)` / `server.setresp(3)`, la versione del protocollo host viene commutata e la risposta finale viene scritta secondo la versione negoziata dalla connessione stessa, supportando pienamente l'esecuzione di funzioni RESP3 su connessioni RESP2 e di funzioni RESP2 su connessioni RESP3.
