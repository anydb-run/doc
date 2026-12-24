# anydb_valkey_server

Servidor sin estado y multinúcleo de AnyDB Valkey (Redis) que gestiona la programación de solicitudes, transacciones distribuidas `WATCH`/`MULTI`/`EXEC`, bases de datos lógicas dispersas e ilimitadas (`u64`), ACL multiinquilino y bus de eventos de clúster Pub/Sub.

## Estrategias de protocolo a nivel de conexión y de script

- El puerto del cliente ofrece servicio por defecto en RESP2, admite el cambio dinámico mediante `HELLO 2` / `HELLO 3` y adapta de forma sincronizada la lista blanca de comandos del modo de suscripción, las respuestas bloqueantes y el formato de tramas de envío.
- Las rutas de programación de Lua y Function en el servidor (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) inician por defecto un puente anfitrión en RESP2 para cada ejecución; cuando el script llama a `redis.setresp(3)` / `server.setresp(3)`, se cambia la versión del protocolo del anfitrión y, finalmente, se emite la respuesta de protocolo de línea según la versión negociada por la propia conexión, lo que permite ejecutar funciones RESP3 en conexiones RESP2 y funciones RESP2 en conexiones RESP3 de forma completa.
