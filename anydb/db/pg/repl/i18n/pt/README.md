# anydb_pg_repl

Replicação lógica bidirecional entre o PostgreSQL 19 padrão e o TiKV.

Na direção de saída, o TiKV CDC é convertido para `pgoutput` v1–v4. Uma réplica do PostgreSQL 19 inalterada pode executar diretamente `CREATE SUBSCRIPTION` em `anydb`.

Na direção de entrada, consome a réplica principal padrão, preserva as colunas TOAST inalteradas e marca cada gravação para evitar que o CDC de saída reenvie as gravações para a réplica principal.

## Saída

`LsnTsoCodec` mapeia um carimbo de data/hora de commit do TiKV para três posições do PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Esse mapeamento estabelece uma ordem total nos 59 bits menos significativos do TSO. Na inicialização, `assert_commit_ts` rejeita carimbos de data/hora fora da janela.

`PrimaryKeepalive.wal_end` não excede `(min_unflushed_commit_ts - 1) << 1`; os heartbeats não confirmam transações que ainda não foram entregues à réplica.

`ReplHandlerSpi` processa `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` e `START_REPLICATION ... LOGICAL`. O `systemid` utiliza `hash64(pd_cluster_id, keyspace_id)`, sem expor o identificador do PD.

As opções `streaming`, `two_phase` e `messages` de `START_REPLICATION` são passadas inalteradas para `StreamSetup` e para o fluxo de publicação. `streaming` exige `proto_version` de pelo menos 2; `two_phase` exige pelo menos 3 e que `two_phase` tenha sido habilitado na criação do slot; caso contrário, retorna um erro de protocolo.

O estado do slot é gravado em `SYS_REPL_SLOT`, com a epoch do lease aumentando monotonicamente. A obtenção, a confirmação e a liberação são todas escritas do tipo compare-and-put nas linhas já lidas; dois workers não podem ganhar simultaneamente a mesma epoch. O worker antigo recebe `LeaseFenced` e não sobrescreve a posição já confirmada. Cada `StandbyStatusUpdate` chama `SetGCBarrier` do PD com `confirmed_commit_ts - 1` para instalar uma barreira de GC, identificada pelo prefixo de keyspace `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` armazena em nível de cluster registros de `SNAPSHOT 'export' | 'use' | 'nothing'`. Qualquer worker de `tablesync` em qualquer núcleo pode ler o mesmo `snapshot_ts`. Ao exportar o snapshot, também é registrado um ponto seguro no serviço PD para evitar que os dados sejam coletados pela GC antes da conclusão do `COPY` inicial.

## Quadros

`ResolvedHeap` mescla o fluxo de dados e os eventos `SYS_META_OBJ` / `SYS_DDL_JOB` em uma única sequência ordenada por `(commit_ts, start_ts)`.

- O `TRUNCATE` do modo A emite `Truncate ('T')` em seu próprio carimbo de data/hora de commit, incluindo os bits das opções `CASCADE` e `RESTART IDENTITY` da instrução, registra o escopo antigo aposentado e bloqueia as chaves de exclusão adiada de `old_scope_id`.
- Tipos estendidos (`i8..u128`, `vector`) enviam `Type ('Y')` antes da primeira `Relation ('R')` que os referencia.
- `Relation` define apenas a flag de chave primária `0x01`; `NOT NULL` e valores padrão são fornecidos pelo catálogo da réplica.
- `OldValue` ausente em uma leitura a frio é recuperado em `commit_ts - 1`; se ainda assim faltar, ocorre um erro. Atualizações nunca são tratadas como inserções.
- Os registros de aborto v4 carregam 24 bytes de `abort_lsn` / `abort_time`.
- As transações são produzidas linha a linha; entre cada linha, a fila de envio é esvaziada. Um único fluxo pode bufferizar no máximo 64 MiB (`ReplConfig::max_buffer_len`).

## Entrada

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` aceita `disable`, `allow`, `prefer`, `require`, `verify-ca` e `verify-full`.

`PgReplSubscriber` executa sequencialmente `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, o `COPY` inicial e `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` fornece a última posição de commit gravada em disco; o chamador pode persisti-la e passá-la a `resume_from` após a reconexão.

`InboundState` aplica as mensagens recebidas ao `InboundSink`. `Origin` registra a posição mais recente da origem upstream e a consome; `Message` é consumida sem alterar o estado; `BeginPrepare` inicia uma transação de duas fases, e `Prepare` a encaminha para `InboundSink::prepare`. Ao encontrar uma coluna `'u'`, primeiro lê a linha atual do TiKV e depois grava o valor original, nunca escrevendo `NULL`.

Quando o hook de gravação em disco também recebe `session_replication_role = replica`, o motor marca cada transação com `REPL_INBOUND_SOURCE = 1`, o que, combinado com o `filter_loop` de saída, forma um loop bidirecional sem retroalimentação.

## Fronteira do backend

`ReplBackend` é o único contrato de armazenamento. A camada de implantação o implementa com clientes de keyspace, cache de catálogo e cliente PD; `pg/repl` fica abaixo de `pg/server` e depende apenas de `pg/spi`.

`PgReplService` implementa `ReplHandlerSpi`. A conexão continua sendo mantida pelo servidor, que mistura e roteia SQL e comandos de replicação conforme exigido pelo `tablesync` do PostgreSQL 19.

## Limitações

- Recusar instruções de cópia física (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Um `DELETE` em tabela com `REPLICA IDENTITY NOTHING` será recusado: `pgoutput` não consegue fornecer a tupla de chave.
- `prefer` tenta TLS primeiro e só recorre a texto simples se o servidor recusar a negociação; `allow` tenta texto simples primeiro e, se o servidor recusar, retenta com TLS. Falhas de autenticação não são repetidas.
- O motor e o backend estão desacoplados; o adaptador TiKV e os testes de ponta a ponta com o contêiner PostgreSQL 19 pertencem à camada de implantação e integração.
