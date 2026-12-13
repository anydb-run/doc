# anydb_valkey_server

Servidor multi-núcle sense estat d'AnyDB Valkey(Redis) que gestiona la planificació de peticions, transaccions distribuïdes `WATCH`/`MULTI`/`EXEC`, bases de dades lògiques il·limitades i esparces (`u64`), ACL multiinquilina i bus d'esdeveniments del clúster Pub/Sub.

## Polítiques de protocol a nivell de connexió i a nivell de script

- El port del client atén per defecte amb RESP2, admet el canvi dinàmic entre `HELLO 2` / `HELLO 3` i adapta simultàniament la llista blanca de comandes del mode de subscripció, les respostes bloquejants i el format dels marcs de transmissió.
- Les vies de planificació de Lua i Function del servidor (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) inicien per defecte el pont amfitrió en RESP2 en cada execució; quan el script crida `redis.setresp(3)` / `server.setresp(3)`, canvia la versió del protocol de l'amfitrió; finalment, es desen les respostes del protocol a la xarxa segons la versió negociada pròpia de la connexió, amb suport complet perquè connexions RESP2 puguin executar funcions RESP3 i connexions RESP3 puguin executar funcions RESP2.
