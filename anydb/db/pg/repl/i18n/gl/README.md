# anydb_pg_repl

Replicación lóxica bidireccional entre PostgreSQL 19 estándar e TiKV.

Na dirección de saída, o TiKV CDC convértese en `pgoutput` v1–v4; as réplicas non modificadas de PostgreSQL 19 poden executar directamente `CREATE SUBSCRIPTION` sobre `anydb`.

Na dirección de entrada, consómese a base de datos principal estándar, consérvanse as columnas TOAST sen cambios e engádense etiquetas a cada escritura para evitar que o CDC de saída devolva as escrituras á base de datos principal.

## Saída

`LsnTsoCodec` mapea unha marca temporal de confirmación de TiKV a tres posicións de PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Este mapeamento establece unha orde total nos 59 bits inferiores do TSO. Ao iniciar, `assert_commit_ts` rexeita as marcas temporais que estean fóra da xanela.

`PrimaryKeepalive.wal_end` non supera `(min_unflushed_commit_ts - 1) << 1`; as pulsacións de corazón non confirman transaccións que aínda non chegaron á réplica.

`ReplHandlerSpi` procesa `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` e `START_REPLICATION ... LOGICAL`. O `systemid` obtense de `hash64(pd_cluster_id, keyspace_id)` e non expón identificadores de PD.

As opcións `streaming`, `two_phase` e `messages` de `START_REPLICATION` pásanse tal cal a `StreamSetup` e ao fluxo de publicación. `streaming` require que `proto_version` sexa polo menos 2; `two_phase` require polo menos 3 e que `two_phase` estivese activado ao crear o slot; en caso contrario, devólvese un erro de protocolo.

O estado do slot escríbese en `SYS_REPL_SLOT` e a época do alugueiro aumenta de forma monótona. A obtención, confirmación e liberación son escrituras compare-and-put sobre as liñas xa lidas; dous workers non poden gañar simultaneamente a mesma época. O worker anterior recibe `LeaseFenced` e non sobreescribe as posicións xa confirmadas. Cada `StandbyStatusUpdate` chama a `SetGCBarrier` de PD con `confirmed_commit_ts - 1` para instalar unha barreira de GC, identificada mediante o prefixo de keyspace `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` garda a nivel de clúster rexistros de `SNAPSHOT 'export' | 'use' | 'nothing'`; calquera worker de `tablesync` de calquera núcleo pode ler o mesmo `snapshot_ts`. Ao exportar a instantánea tamén rexístrase un punto seguro do servizo PD para evitar que a GC a elimine antes de que remate o `COPY` inicial.

## Fotogramas

`ResolvedHeap` fusiona o fluxo de datos e os eventos de `SYS_META_OBJ` / `SYS_DDL_JOB` nunha única secuencia ordenada por `(commit_ts, start_ts)`.

- O `TRUNCATE` do modo A emite `Truncate ('T')` na súa propia marca temporal de confirmación, inclúe os bits das opcións `CASCADE` e `RESTART IDENTITY` da instrución, rexistra os ámbitos antigos retirados e bloquea as claves de eliminación diferida de `old_scope_id`.
- Os tipos estendidos (`i8..u128`, `vector`) envían `Type ('Y')` antes da primeira `Relation ('R')` que os referencie.
- `Relation` só establece a bandeira de clave primaria `0x01`; as restricións `NOT NULL` e os valores predeterminados son proporcionados polo catálogo da réplica.
- Os `OldValue` ausentes durante a inicialización búscanse en `commit_ts - 1`; se seguen sen atoparse, prodúcese un erro e nunca se trata unha actualización como unha inserción.
- Os rexistros de cancelación de v4 inclúen 24 bytes de `abort_lsn` / `abort_time`.
- As transaccións prodúcense liña por liña; entre cada liña baleírase a cola de envío, e un único fluxo pode almacenar como máximo 64 MiB (`ReplConfig::max_buffer_len`).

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

`SslMode` acepta `disable`, `allow`, `prefer`, `require`, `verify-ca` e `verify-full`.

`PgReplSubscriber` executa sucesivamente `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, o `COPY` inicial e `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` indica a última posición de confirmación gravada en disco; o chamador pode persistila e transmitila a `resume_from` tras reconectarse.

`InboundState` aplica as mensaxes recibidas a `InboundSink`. `Origin` rexistra e consome a última posición da fonte ascendente; `Message` consúmese sen modificar o estado; `BeginPrepare` inicia unha transacción de dúas fases, e `Prepare` pásaa a `InboundSink::prepare`. Ao atopar unha columna `'u'`, primeiro léese a liña actual de TiKV e despois escríbese de novo o valor orixinal, sen escribir nunca `NULL`.

Cando o gancho de gravado en disco recibe tamén `session_replication_role = replica`, o motor engade a cada transacción `REPL_INBOUND_SOURCE = 1`, o que, xunto co `filter_loop` de saída, forma un bucle bidireccional sen retroalimentación.

## Fronteiras do backend

`ReplBackend` é o único contrato de almacenamento. A capa de implementación realízao mediante clientes de keyspace, caché de catálogos e clientes de PD; `pg/repl` sitúase baixo `pg/server` e só depende de `pg/spi`.

`PgReplService` implementa `ReplHandlerSpi`. A conexión segue en poder do servidor, que se encarga de encamiñar de forma mixta as instrucións SQL e de replicación segundo os requisitos de `tablesync` de PostgreSQL 19.

## Limitacións

- Rexeita os comandos de replicación física (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Rexeitaranse os `DELETE` en táboas con `REPLICA IDENTITY NOTHING`: `pgoutput` non pode fornecer a tupla de clave.
- `prefer` usa primeiro TLS e só recorre a texto plano cando o servidor rexeita o paso a TLS; `allow` usa primeiro texto plano e, se o servidor o rexeita, volve intentalo con TLS. Os fallos de autenticación non se reintentan.
- O motor está desacoplado do backend; as probas de extremo a extremo do adaptador de TiKV co contedor de PostgreSQL 19 pertencen á capa de despregue e integración.
