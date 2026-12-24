# anydb_valkey_lua

AnyDB Valkey (Redis) es compatible con scripts de Lua 5.1 y con el entorno de ejecución de Valkey 9 Function. Impulsa los comandos de almacenamiento mediante una máquina virtual asíncrona colaborativa sin pila ni registros, sin pools de hilos ni bloqueos entre núcleos.

## Por defecto, RESP2; `setresp(3)` habilita RESP3

- En consonancia con la especificación de Valkey upstream, cada llamada a `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` o `FCALL_RO` inicializa de forma independiente el entorno de ejecución del script mediante RESP2, sin heredar ni contaminar la versión de protocolo a nivel de conexión del cliente.
- Tanto los scripts como las Function montan simultáneamente las tablas de interfaces globales `redis` y `server`. Mediante `redis.setresp(3)` o `server.setresp(3)` se puede activar explícitamente RESP3 (también se puede volver con `setresp(2)` en cualquier momento). Las posteriores llamadas a `call` / `pcall` y sus valores de retorno ejecutan conversión bidireccional de tipos según la última versión de protocolo.
- En modo RESP3 se admiten todos los mapeos de tipos especiales: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` y `{ set = ... }`. Al devolver los resultados al cliente, se codifican o degradan automáticamente según la versión negociada en la sesión de conexión.
