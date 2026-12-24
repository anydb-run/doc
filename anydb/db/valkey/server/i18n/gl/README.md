# anydb_valkey_server

Servidor sen estado e multinúcleo de AnyDB Valkey(Redis), encargado do despacho de solicitudes, transaccións distribuídas `WATCH`/`MULTI`/`EXEC`, bases lóxicas dispersas e ilimitadas (`u64`), ACL multinquilino e bus de eventos de clúster Pub/Sub.

## Estratexias de protocolo a nivel de conexión e de script

- As portas do cliente ofrecen servizo ao exterior por defecto mediante RESP2, cunha alternancia dinámica entre `HELLO 2` / `HELLO 3` e adaptación sincronizada á lista branca de comandos en modo de subscrición, ás respostas bloqueantes e ao formato das tramas de envío.
- As rutas de despacho de Lua e Function no servidor (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) inician por defecto unha ponte de host con RESP2 en cada chamada; cando o script invoca `redis.setresp(3)` / `server.setresp(3)`, cambia a versión do protocolo do host e, finalmente, emite a resposta do protocolo de liña segundo a versión negociada pola propia conexión, admitindo plenamente que unha conexión RESP2 execute funcións RESP3 e que unha conexión RESP3 execute funcións RESP2.
