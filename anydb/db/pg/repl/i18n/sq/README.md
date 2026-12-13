# anydb_pg_repl

Replikim logjik dydrejtimësh midis PostgreSQL 19 standard dhe TiKV.

Në drejtimin dalës, TiKV CDC shndërrohet në `pgoutput` v1–v4; një kopje e përditësuar PostgreSQL 19 e pandryshuar mund të ekzekutojë drejtpërdrejt `CREATE SUBSCRIPTION` mbi `anydb`.

Në drejtimin hyrës, konsumohet kopja e përditësuar e burimit standard, ruhen kolonat TOAST të pandryshuara dhe i vihet një shenjë çdo shkrimi, për të shmangur që CDC-ja dalëse t'i kthejë shkrimet në burimin kryesor.

## Dalës

`LsnTsoCodec` mapon një vulë kohore të komituar të TiKV në tri pozicione PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Ky mapim krijon një rend të plotë mbi 59 bitët e poshtëm të TSO-së. Gjatë nisjes, `assert_commit_ts` refuzon vulat kohore që dalin jashtë dritares.

`PrimaryKeepalive.wal_end` nuk e tejkalon `(min_unflushed_commit_ts - 1) << 1`; mesazhet e zemrës nuk do të konfirmojnë transaksione që ende nuk i janë dorëzuar kopjes së përditësuar.

`ReplHandlerSpi` trajton `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` dhe `START_REPLICATION ... LOGICAL`. `systemid` merr vlerën `hash64(pd_cluster_id, keyspace_id)` dhe nuk zbulon identifikuesin e PD-së.

Opsionet `streaming`, `two_phase` dhe `messages` të `START_REPLICATION` kalojnë siç janë në `StreamSetup` dhe në rrjedhën e publikuar. `streaming` kërkon që `proto_version` të jetë të paktën 2; `two_phase` kërkon të paktën 3 dhe që `two_phase` të jetë aktivizuar gjatë krijimit të slot-it, përndryshe kthehet një gabim protokollimi.

Gjendja e slot-it shkruhet në `SYS_REPL_SLOT`; epoka e qirasë rritet në mënyrë monotone. Marrja, konfirmimi dhe çlirimi kryhen të gjitha si shkrime compare-and-put mbi rreshtin e lexuar; dy punëtorë nuk mund ta fitojnë njëkohësisht të njëjtën epokë. Punëtori i vjetër merr `LeaseFenced` dhe nuk e mbulon pozicionin e konfirmuar. Çdo `StandbyStatusUpdate` thërret `SetGCBarrier` të PD-së me `confirmed_commit_ts - 1` për të vendosur një barrierë GC, identifikuar me `anydb_ks{id}_slot_{id}` me pararendësin e keyspace-it.

`SYS_REPL_SNAPSHOT` ruan regjistrime `SNAPSHOT 'export' | 'use' | 'nothing'` në nivel klasteri; çdo punëtor `tablesync` në cilëndo bërthamë mund të lexojë të njëjtën `snapshot_ts`. Gjatë eksportimit të snapshot-it regjistrohet gjithashtu një pikë sigurie e shërbimit PD, për të shmangur që GC-ja ta fshijë përpara përfundimit të `COPY`-së fillestare.

## Kuadra

`ResolvedHeap` bashkon rrjedhën e të dhënave me ngjarjet `SYS_META_OBJ` / `SYS_DDL_JOB` në një rend të vetëm sipas `(commit_ts, start_ts)`.

- Një `TRUNCATE` i skemës A lëshon `Truncate ('T')` në vulën e vet kohore të komitimit, duke përfshirë bitet e opsioneve `CASCADE` dhe `RESTART IDENTITY` të porosisë, duke regjistruar skopet e vjetra të tërhequra dhe duke bllokuar çelësat e fshirjes së vonuar të `old_scope_id`.
- Llojet e zgjeruara (`i8..u128`, `vector`) dërgojnë `Type ('Y')` përpara `Relation ('R')`-së së parë që i referohet.
- `Relation` vendos vetëm shenjën e çelësit kryesor `0x01`; `NOT NULL` dhe vlerat e paracaktuara sigurohen nga katalogu i kopjes së përditësuar.
- Një `OldValue` që mungon në mënyrë të ftohtë kërkohet sërish në `commit_ts - 1`; nëse ende mungon, raportohet gabim dhe përditësimi nuk trajtohet kurrë si futje.
- Regjistrimet e anulimit të v4 mbartin 24 baitë `abort_lsn` / `abort_time`.
- Transaksionet prodhohen rresht pas rreshti; radha e dërgimit boshitet midis çdo rreshti dhe një rrjedhë e vetme tamponon deri në 64 MiB (`ReplConfig::max_buffer_len`).

## Hyrës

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

`SslMode` pranon `disable`, `allow`, `prefer`, `require`, `verify-ca` dhe `verify-full`.

`PgReplSubscriber` ekzekuton radhazi `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY`-në fillestare dhe `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` jep pozicionin e fundit të komituar të shkruar në disk; thirrësi mund ta ruajë dhe ta përcjellë në `resume_from` pas rikontaktimit.

`InboundState` zbaton mesazhet e marra në `InboundSink`. `Origin` regjistron pozicionin më të fundit të burimit sipërmarrës dhe e konsumon atë; `Message` konsumohet pa ndryshuar gjendjen; `BeginPrepare` nis një transaksion me dy faza, ndërsa `Prepare` përcjellt te `InboundSink::prepare`. Kur haset një kolonë `'u'`, lexohet fillimisht rreshti aktual i TiKV dhe shkruhet vlera origjinale; kurrë nuk shkruhet `NULL`.

Kukaku i shkruarjes në disk merr njëkohësisht `session_replication_role = replica`; motori i vë çdo transaksionit shenjën `REPL_INBOUND_SOURCE = 1`, e cila së bashku me `filter_loop` dalës formon zero cikla dydrejtëse.

## Kufiri i backend-it

`ReplBackend` është kontrata e vetme e ruajtjes. Shtresa e depërtimit e implementon me klientin e keyspace-it, koshin e katalogut dhe klientin e PD-së; `pg/repl` ndodhet poshtë `pg/server` dhe mbështetet vetëm te `pg/spi`.

`PgReplService` implementon `ReplHandlerSpi`; lidhjen e mban ende ana servere, e cila rrugëzon në mënyrë të ndërthurur SQL-in dhe udhëzimet e replikimit sipas kërkesave të `tablesync` të PostgreSQL 19.

## Kufizime

- Refuzohen udhëzimet e replikimit fizik (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE`-t mbi tabelat me `REPLICA IDENTITY NOTHING` refuzohen: `pgoutput` nuk mund të kthejë tuplën e çelësit.
- `prefer` fillon me TLS dhe kthehet te teksti i thjeshtë vetëm kur serveri refuzon ngritjen në TLS; `allow` fillon me tekst të thjeshtë dhe, kur serveri e refuzon, riprovon me TLS. Dështimi i autentifikimit nuk riprovohet.
- Motori është i ndarë nga backend-u; testet fund-në-fund të adapterit TiKV dhe të kontejnerit PostgreSQL 19 bëjnë pjesë në shtresën e vendosjes dhe të integrimit.
