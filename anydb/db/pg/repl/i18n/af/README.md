# anydb_pg_repl

Twee rigtingse logiese replikasie tussen standaard PostgreSQL 19 en TiKV.

Die uitgaande rigting skakel TiKV CDC om na `pgoutput` v1–v4; 'n ongewysigde PostgreSQL 19-slaaf kan regstreeks `CREATE SUBSCRIPTION` teen `anydb` uitvoer.

Die ingangsigting verbruik die standaard meester, behoue ongewysigde TOAST-kolomme, en stempel elke skryf om te verhoed dat uitgaande CDC die skryf terug na die meester stuur.

## Uitgaande

`LsnTsoCodec` karteer 'n TiKV-kommitstempel na drie PostgreSQL-posisies:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Hierdie kaarteerding vorm 'n totale orde op die lae 59 bits van TSO. Tydens opstart word `assert_commit_ts` gebruik om stempels buite die venster te weier.

`PrimaryKeepalive.wal_end` oortref `(min_unflushed_commit_ts - 1) << 1` nie; hartkloppe bevestig nie transaksies wat nog nie by die slaaf aangekom het nie.

`ReplHandlerSpi` hanteer `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` en `START_REPLICATION ... LOGICAL`. `systemid` word as `hash64(pd_cluster_id, keyspace_id)` geneem en openbaar nie die PD-identiteit nie.

Die `streaming`, `two_phase` en `messages`-opsies van `START_REPLICATION` gaan ongewysig na `StreamSetup` en die publikasiestroom. `streaming` vereis `proto_version` minstens 2, `two_phase` minstens 3 en dat `two_phase` by slot-skepping geaktiveer was, anders word 'n protokolfout teruggegee.

Slot-status word in `SYS_REPL_SLOT` geskryf; die huuroorkop-epoch styg monotoon. Verwerving, bevestiging en vrylating is almal compare-and-put-skrywings na die geleesde ry; twee werkers kan nie gelyktyd dieselfde epoch wen nie. 'n Ouer werker sal `LeaseFenced` kry en sal nie 'n bevestigde posisie oorskryf nie. Elke `StandbyStatusUpdate` roep PD se `SetGCBarrier` aan met `confirmed_commit_ts - 1` om 'n GC-berm te installeer, geïdentifiseer as `anydb_ks{id}_slot_{id}` met 'n keyspace-voorvoegsel.

`SYS_REPL_SNAPSHOT` stoor op kluster-vlak die rekord van `SNAPSHOT 'export' | 'use' | 'nothing'`; enige kern se `tablesync`-werker kan dieselfde `snapshot_ts` lees. Tydens snaphede-eksport word ook 'n PD-diensteveiligtepunt geregistreer om te verhoed dat die inisiële `COPY` deur GC opgeruim word.

## Raam

`ResolvedHeap` kombineer datastroming met `SYS_META_OBJ` / `SYS_DDL_JOB`-gebeurtenisse volgens `(commit_ts, start_ts)` tot een opeenvolging.

- Patsien A se `TRUNCATE` stel op sy eie kommitstempel `Truncate ('T')` uit, met die sin se `CASCADE`- en `RESTART IDENTITY`-opsiebits, registreer die ou, ontslae-omgewing, en filter `old_scope_id` se vertraagde verwyderingstikettes.
- Uitgebreide tipes (`i8..u128`, `vector`) word as `Type ('Y')` gestuur voordat hulle in die eerste `Relation ('R')` verwys word.
- `Relation` stel slegs die `0x01`-primêrsleutel-vlag; `NOT NULL` en verstelhoeke word verskaf deur die slaaf se katalogus.
- 'n Koue ontbrekende `OldValue` word by `commit_ts - 1` teruggesoek; indien steeds afwesig, word 'n fout gerapporteer — 'n opdatering word nooit as 'n invoeg hanteer nie.
- Die v4-afbrekmerk dra 24 baye van `abort_lsn` / `abort_time`.
- Transaksies word ry-per-ry geproduseer; tussen elke ry word die stuurkoeëronderhouf leeg, en 'n enkel stroom buffeer maksimaal 64 MiB (`ReplConfig::max_buffer_len`).

## Ingaande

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

`SslMode` aanvaar `disable`, `allow`, `prefer`, `require`, `verify-ca` en `verify-full`.

`PgReplSubscriber` voer in volgorde `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, die inisiële `COPY` en `START_REPLICATION ... (origin 'none', proto_version '4')` uit. `applied_lsn` gee die laaste tot skiksel gebringe kommitposisie aan; die aanroeper kan dit blywend maak en na herkoppel aan `resume_from` oordra.

`InboundState` pas ontvangde boodskappe toe op `InboundSink`. `Origin` registreer die nuutste boorgoed-bronposisie en word verbruik, `Message` word verbruik sonder toestandverandering, `BeginPrepare` begin 'n tweefasies transaksie, en `Prepare` word aan `InboundSink::prepare` oorgee. By 'n `'u'`-kolom word eers TiKV se huidige ry gelees en die oorspronklike waarde teruggeskryf — nooit as `NULL` nie.

Die skikselhaak kry gelyktyds `session_replication_role = replica`; die enjin stempel elke transaksie met `REPL_INBOUND_SOURCE = 1`, wat saam met die uitgaande `filter_loop` 'n tweerigtingse nullus-siklus vorm.

## Agterkant-grens

`ReplBackend` is die enigste bergkontrak. Die implementasievlak gebruik 'n keyspace-kliënt, katalogusgelykstemming en 'n PD-kliënt om dit te implementeer; `pg/repl` lê onder `pg/server` en is slegs afhanklik van `pg/spi`.

`PgReplService` implementeer `ReplHandlerSpi`; die verbinding word steeds deur die bediener gehou, wat volgens PostgreSQL 19 `tablesync` se vereistes SQL- en replikasie-instruksies gemeng routeer.

## Beperkinge

- Weier fisiese replikasie-instruksies (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` op tafels met `REPLICA IDENTITY NOTHING` word geweier: `pgoutput` kan nie die sleuteltupel verskaf nie.
- `prefer` begin met TLS en val slegs terug op platteks wanneer die bediener die opgradering weier; `allow` begin met platteks en probeer met TLS wanneer die bediener platteks weier. Authentikasiefoute word nie herprobeer nie.
- Die enjin is ontkoppel van die agterkant; TiKV-aanpaslae en PostgreSQL 19-konteiner einde-tot-einde-toetse behort tot die uitrol- en integrasievlak.
