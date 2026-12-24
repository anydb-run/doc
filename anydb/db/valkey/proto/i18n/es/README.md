# anydb_valkey_proto

Paquete central de codificación/decodificación del protocolo de línea AnyDB Valkey (Redis), que ofrece análisis de tramas RESP2/RESP3 con cero copias y en streaming, una estructura de metadatos de 451 comandos y un escritor de respuestas multi-versión.

## Negociación del protocolo y compatibilidad predeterminada con RESP2

- Tanto las nuevas conexiones de cliente como las llamadas internas a scripts utilizan RESP2 como protocolo inicial predeterminado, y cambian la versión de la conexión mediante `HELLO 2` / `HELLO 3` y `RESET`.
- `ScriptReply` y el codificador de respuestas incorporan reglas completas de degradación a RESP2: los valores nulos, booleanos, flotantes de doble precisión, mapas, conjuntos, envíos y cadenas con atributos de RESP3 se escriben automáticamente en sesiones RESP2 como `$ -1`, `:1 / :0`, cadenas en bloque y arreglos planos, siguiendo las reglas de Valkey 9.2.
- Los comandos y las cargas útiles de los parámetros se mantienen siempre seguros para datos binarios (como slices originales de `&[u8]`), sin conversiones forzadas a UTF-8 ni recortes de caracteres.
