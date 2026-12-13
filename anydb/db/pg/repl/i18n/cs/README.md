# anydb_pg_repl

Dvousměrná logická replikace mezi standardním PostgreSQL 19 a TiKV.

Ve směru ven se TiKV CDC převádí na `pgoutput` v1–v4; neupravená replika PostgreSQL 19 může přímo na `anydb` zavolat `CREATE SUBSCRIPTION`.

Ve směru dovnitř se spotřebuje standardní primární instance, zachovají se nezměněné sloupce TOAST a každému zápisu se přidá značka, aby venkovní CDC nevrátilo zápis zpět do primární instance.

## Směr ven

`LsnTsoCodec` mapuje jednu časovou razítku potvrzení TiKV na tři pozice PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Toto mapování tvoří úplné uspořádání na 59 nejnižších bitech TSO. Při spuštění `assert_commit_ts` odmítne časová razítka mimo okno.

`PrimaryKeepalive.wal_end` nepřesahuje `(min_unflushed_commit_ts - 1) << 1`; heartbeat nepotvrdí transakce, které ještě nebyly doručeny replikám.

`ReplHandlerSpi` zpracovává `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` a `START_REPLICATION ... LOGICAL`. `systemid` je `hash64(pd_cluster_id, keyspace_id)` a neodhaluje identifikátor PD.

Volby `streaming`, `two_phase` a `messages` příkazu `START_REPLICATION` se beze změny předávají do `StreamSetup` a publikačního toku. `streaming` vyžaduje `proto_version` alespoň 2, `two_phase` alespoň 3 a povolení `two_phase` při vytvoření slotu; jinak se vrátí chyba protokolu.

Stav slotu se zapisuje do `SYS_REPL_SLOT`, epocha pronájmu se monotónně zvyšuje. Získání, potvrzení i uvolnění jsou zápisy compare-and-put do již přečteného řádku; dva workeri nemohou současně vyhrát tutéž epochu. Starý worker obdrží `LeaseFenced` a nepřepíše již potvrzenou pozici. Každý `StandbyStatusUpdate` volá v PD `SetGCBarrier` s hodnotou `confirmed_commit_ts - 1` a instaluje GC Barrier označenou jako `anydb_ks{id}_slot_{id}` s prefixem keyspace.

`SYS_REPL_SNAPSHOT` ukládá na úrovni clusteru záznamy `SNAPSHOT 'export' | 'use' | 'nothing'`; `tablesync` worker na libovolném jádře může přečíst tutéž hodnotu `snapshot_ts`. Při exportu snímku se zároveň registruje bezpečnostní bod služby PD, aby snímek nebyl GC odstraněn před dokončením počátečního `COPY`.

## Rámy

`ResolvedHeap` slučuje datový tok a události `SYS_META_OBJ` / `SYS_DDL_JOB` do jedné sekvence podle pořadí `(commit_ts, start_ts)`.

- `TRUNCATE` v režimu A vydá při vlastním potvrzení `Truncate ('T')` s bity možností `CASCADE` a `RESTART IDENTITY` daného příkazu, zaregistruje vyřazený starý rozsah a zablokuje odkladné klíče mazání `old_scope_id`.
- Rozšířené typy (`i8..u128`, `vector`) odesílají `Type ('Y')` před prvním `Relation ('R')`, které je odkazuje.
- `Relation` nastavuje pouze příznak primárního klíče `0x01`; `NOT NULL` a výchozí hodnoty dodává katalog repliky.
- `OldValue` při studeném miss se dohledává v okamžiku `commit_ts - 1`; pokud stále chybí, vyvolá se chyba — aktualizace se nikdy nezpracuje jako vložení.
- Záznamy o zrušení ve verzi v4 nesou 24 bajtů `abort_lsn` / `abort_time`.
- Transakce se generují řádek po řádku; mezi řádky se odesílací fronta vyprazdňuje a jeden tok může mít v mezipaměti maximálně 64 MiB (`ReplConfig::max_buffer_len`).

## Směr dovnitř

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

`SslMode` přijímá `disable`, `allow`, `prefer`, `require`, `verify-ca` a `verify-full`.

`PgReplSubscriber` postupně provede `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, počáteční `COPY` a `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` udává poslední odložený bod potvrzení; volající jej může trvale uložit a po připojení znovu předat jako `resume_from`.

`InboundState` aplikuje přijaté zprávy do `InboundSink`. `Origin` zaznamenává nejnovější bod zdroje upstreamu a spotřebuje ho, `Message` se spotřebuje bez změny stavu, `BeginPrepare` zahájí transakci ve dvou fázích a `Prepare` se předá do `InboundSink::prepare`. Při narazení na sloupec `'u'` se nejprve přečte aktuální řádek v TiKV a poté se zapíše původní hodnota — nikdy se nezapisuje `NULL`.

Zápisový hook na disk současně obdrží `session_replication_role = replica`; engine označí každou transakci hodnotou `REPL_INBOUND_SOURCE = 1`, což spolu s venkovním `filter_loop` zajistí dvousměrný provoz s nulovou zpětnou smyčkou.

## Hranice backendu

`ReplBackend` je jediný kontrakt pro ukládání. Nasazovací vrstva jej implementuje pomocí klienta keyspace, mezipaměti katalogu a klienta PD; `pg/repl` leží pod `pg/server` a závisí pouze na `pg/spi`.

`PgReplService` implementuje `ReplHandlerSpi`; spojení drží nadále serverová strana, která podle požadavků PostgreSQL 19 `tablesync` směruje SQL i replikační příkazy.

## Omezení

- Odmítnout příkazy fyzické replikace (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` u tabulek s `REPLICA IDENTITY NOTHING` bude odmítnut: `pgoutput` nedokáže poskytnout klíčový tuple.
- `prefer` nejprve použije TLS a na nešifrované spojení přejde pouze tehdy, pokud server odmítne upgrade; `allow` nejprve použije nešifrované spojení a pokud ho server odmítne, znovu se pokusí s TLS. Při selhání autentizace se nezkouší znovu.
- Engine je oddělen od backendu; end-to-end testy adaptéru TiKV s kontejnerem PostgreSQL 19 patří do vrstvy nasazení a integrace.
