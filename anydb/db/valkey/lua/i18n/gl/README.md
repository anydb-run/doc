# anydb_valkey_lua

AnyDB Valkey(Redis) é compatible con scripts de Lua 5.1 e co tempo de execución de Valkey 9 Function, baseado nunha máquina virtual asíncrona colaborativa sen pilas nin rexistros para impulsar os comandos de almacenamento, con cero grupos de fíos e cero bloqueos entre núcleos.

## Por defecto RESP2; `setresp(3)` activa RESP3

- Conforme á especificación upstream de Valkey, cada chamada a `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` ou `FCALL_RO` inicializa de forma independente o contorno de execución do script mediante RESP2, sen herdar nin contaminar a versión do protocolo a nivel de conexión do cliente.
- Nos scripts e nas Functions, as táboas de interfaces globais `redis` e `server` están montadas simultaneamente; mediante `redis.setresp(3)` ou `server.setresp(3)` pódese activar explicitamente RESP3 (tamén se pode volver a `setresp(2)` en calquera momento), e as chamadas subsecuentes `call` / `pcall` e os valores de retorno executan a conversión bidireccional de tipos segundo a versión máis recente do protocolo.
- No modo RESP3 admítese o mapeo completo dos tipos especiais `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` e `{ set = ... }`; ao devolvelos ao cliente, codifícanse ou redúcense automaticamente segundo a versión negociada na sesión da conexión.
