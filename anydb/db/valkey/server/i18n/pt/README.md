# anydb_valkey_server

Servidor stateless multi-core AnyDB Valkey (Redis), que suporta agendamento de requisições, transações distribuídas `WATCH`/`MULTI`/`EXEC`, bases de dados lógicas esparsas e infinitas (`u64`), ACLs multi-inquilino e barramento de eventos de cluster Pub/Sub.

## Políticas de protocolo em nível de conexão e de script

- A porta do cliente atende por padrão em RESP2, com suporte à alternância dinâmica entre `HELLO 2` / `HELLO 3` e adaptação síncrona da whitelist de comandos de modo de assinatura, respostas bloqueantes e formatos de quadro de push.
- As rotas de agendamento Lua e Function no servidor (`EVAL`/`EVALSHA`/`EVAL_RO`/`EVALSHA_RO`/`FCALL`/`FCALL_RO`) iniciam por padrão uma ponte de host em RESP2 a cada execução; quando o script chama `redis.setresp(3)` / `server.setresp(3)`, a versão do protocolo do host é alternada, e a resposta de protocolo é escrita de acordo com a versão negociada pela própria conexão, suportando integralmente conexões RESP2 executando funções RESP3 e conexões RESP3 executando funções RESP2.
