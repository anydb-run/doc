# anydb_pg_repl

Replicació lògica bidireccional entre PostgreSQL 19 estàndard i TiKV.

En la direcció sortint, TiKV CDC es converteix a `pgoutput` v1–v4; les rèpliques PostgreSQL 19 no modificades poden executar directament `CREATE SUBSCRIPTION` sobre `anydb`.

En la direcció entrant, es consumeixen les dades de la base de dades principal estàndard, es conserven les columnes TOAST inalterades i s'etiqueta cada escriptura per evitar que el CDC sortint reenviï les escriptures a la base de dades principal.

## Direcció sortint

`LsnTsoCodec` mapeja una marca de temps de commit de TiKV a tres posicions de PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Aquest mapeig estableix un ordre total sobre els 59 bits inferiors del TSO. En iniciar-se, `assert_commit_ts` rebutja les marques de temps que quedin fora de la finestra.

`PrimaryKeepalive.wal_end` no supera `(min_unflushed_commit_ts - 1) << 1`; els missatges de manteniment de connexió no confirmaran transaccions que encara no s'hagin lliurat a la rèplica.

`ReplHandlerSpi` gestiona `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` i `START_REPLICATION ... LOGICAL`. `systemid` pren `hash64(pd_cluster_id, keyspace_id)` i no exposa cap identificador de PD.

Les opcions `streaming`, `two_phase` i `messages` de `START_REPLICATION` passen tal qual a `StreamSetup` i al flux de publicació. `streaming` requereix un `proto_version` d'almenys 2; `two_phase` requereix almenys 3 i que `two_phase` estigués activat en crear el slot; altrament, es retorna un error de protocol.

L'estat del slot s'escriu a `SYS_REPL_SLOT` i l'època del lloguer augmenta monòtonament. L'obtenció, la confirmació i l'alliberament són escriptures compare-and-put sobre files ja llegides; dos workers no poden guanyar simultàniament la mateixa època. El worker antic rep `LeaseFenced` i no sobrescriu la posició ja confirmada. Cada `StandbyStatusUpdate` invoca `SetGCBarrier` de PD amb `confirmed_commit_ts - 1` per instal·lar una barrera de GC; aquesta s'identifica mitjançant el prefix del keyspace com `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` guarda a nivell de clúster registres de `SNAPSHOT 'export' | 'use' | 'nothing'`; qualsevol worker de `tablesync` de qualsevol nucli pot llegir el mateix `snapshot_ts`. En exportar un instantani, també es registra un punt segur del servei PD per evitar que la GC el recuperi abans que es completi el `COPY` inicial.

## Fotogrames

`ResolvedHeap` fusiona el flux de dades i els esdeveniments de `SYS_META_OBJ` / `SYS_DDL_JOB` en una única seqüència segons `(commit_ts, start_ts)`.

- En el mode A, un `TRUNCATE` emet `Truncate ('T')` a la seva pròpia marca de temps de commit, inclou els bits d'opció `CASCADE` i `RESTART IDENTITY` de l'instrucció, registra els àmbits antics retirats i bloqueja les claus d'esborrament retardat de `old_scope_id`.
- Els tipus extesos (`i8..u128`, `vector`) envien `Type ('Y')` abans que aparegui la primera `Relation ('R')` que els faci referència.
- `Relation` només estableix el bit de clau primària `0x01`; `NOT NULL` i els valors per defecte els proporciona el catàleg de la rèplica.
- Per a un `OldValue` absent en una càrrega en fred, es fa una cerca retroactiva a `commit_ts - 1`; si continua absent, es genera un error i mai no es tracta una actualització com una inserció.
- Els registres d'anul·lació de v4 inclouen 24 bytes per a `abort_lsn` / `abort_time`.
- Les transaccions es produeixen fila per fila; entre cada fila es buida la cua d'enviament i un únic flux pot emmagatzemar com a màxim 64 MiB (`ReplConfig::max_buffer_len`).

## Direcció entrant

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

`SslMode` accepta `disable`, `allow`, `prefer`, `require`, `verify-ca` i `verify-full`.

`PgReplSubscriber` executa successivament `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, el `COPY` inicial i `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` indica l'última posició de commit gravada al disc; el cridador la pot persistir i transmetre a `resume_from` després de reconnectar-se.

`InboundState` aplica els missatges rebuts a `InboundSink`. `Origin` registra l'última posició de l'origen superior i la consumeix; `Message` es consumeix sense modificar l'estat; `BeginPrepare` inicia una transacció de dues fases, i `Prepare` la passa a `InboundSink::prepare`. Quan es troba una columna `'u'`, primer es llegeix la fila actual de TiKV i després s'hi torna a escriure el valor original; mai no s'hi escriu `NULL`.

Quan el ganxo de gravació al disc també rep `session_replication_role = replica`, el motor etiqueta cada transacció amb `REPL_INBOUND_SOURCE = 1`, cosa que, combinada amb el `filter_loop` sortint, forma un bucle bidireccional sense retroalimentació.

## Fronteres del backend

`ReplBackend` és l'únic contracte d'emmagatzematge. La capa de desplegament l'implementa mitjançant clients de keyspace, memòria cau del catàleg i clients de PD; `pg/repl` es troba sota `pg/server` i només depèn de `pg/spi`.

`PgReplService` implementa `ReplHandlerSpi`; la connexió continua sota control del servidor, que combina i enruta les instruccions SQL i de replicació d'acord amb els requisits de `tablesync` de PostgreSQL 19.

## Limitacions

- Es rebutgen les instruccions de còpia física (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Les operacions `DELETE` sobre taules amb `REPLICA IDENTITY NOTHING` seran rebutjades: `pgoutput` no pot proporcionar la tupla de clau.
- `prefer` utilitza primer TLS i només retrocedeix al text en clar si el servidor rebutja la millora; `allow` utilitza primer el text en clar i, si el servidor el rebutja, es reintenta amb TLS. Les fallides d'autenticació no es reintenten.
- El motor i el backend estan desacoblats; les proves d'extrem a extrem de l'adaptador TiKV amb el contenidor de PostgreSQL 19 pertanyen a la capa de desplegament i integració.
