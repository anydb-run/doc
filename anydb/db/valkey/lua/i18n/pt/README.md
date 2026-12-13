# anydb_valkey_lua

O AnyDB Valkey (Redis) é compatível com scripts Lua 5.1 e com o tempo de execução de Funções do Valkey 9, acionando comandos de armazenamento através de uma máquina virtual assíncrona colaborativa sem pilha/registos, com zero pools de threads e zero bloqueios entre núcleos.

## Por omissão RESP2; `setresp(3)` ativa RESP3

- Em conformidade com a especificação upstream do Valkey, cada chamada a `EVAL`, `EVALSHA`, `EVAL_RO`, `EVALSHA_RO`, `FCALL` ou `FCALL_RO` inicializa de forma independente o ambiente de execução do script com RESP2, sem herdar nem contaminar a versão de protocolo ao nível da ligação do cliente.
- Tanto nos scripts como nas Funções, as tabelas de interfaces globais `redis` e `server` são montadas simultaneamente; pode ativar explicitamente o RESP3 com `redis.setresp(3)` ou `server.setresp(3)` (e reverter a qualquer momento com `setresp(2)`), sendo os `call` / `pcall` subsequentes e os respetivos valores de retorno convertidos bidirecionalmente de acordo com a versão de protocolo mais recente.
- No modo RESP3, suporta todos os mapeamentos de tipos especiais: `{ ok = ... }`, `{ err = ... }`, `{ double = ... }`, `{ big_number = ... }`, `{ verbatim_string = { format = ..., string = ... } }`, `{ map = ... }` e `{ set = ... }`; ao serem devolvidos ao cliente, codificam-se ou rebaixam-se automaticamente de acordo com a versão negociada na sessão da ligação.
