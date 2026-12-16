# anydb_pg_repl

Divvirzienu loģiskā replikācija starp standarta PostgreSQL 19 un TiKV.

Izejas virziens pārveido TiKV CDC par `pgoutput` v1–v4; nemodificēta PostgreSQL 19 replika var tieši izpildīt `CREATE SUBSCRIPTION` pret `anydb`.

Ieejas virziens apstrādā standarta primāro instanci, saglabā nemainītas TOAST kolonnas un marķē katru rakstīšanu, lai izvades CDC neatgrieztu rakstījumus atpakaļ primārajā instancē.

## Izejas virziens

`LsnTsoCodec` kartē TiKV fiksācijas laika zīmogu uz trim PostgreSQL pozīcijām:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Šī kartēšana veido pilnīgu secību TSO zemajiem 59 biti. Starta laikā `assert_commit_ts` noraida laika zīmešus, kas atrodas aiz loga.

`PrimaryKeepalive.wal_end` nepārsniedz `(min_unflushed_commit_ts - 1) << 1`; sirdsdarbības signāli nekad neapstiprina darījumus, kas vēl nav piegādāti kopijai.

`ReplHandlerSpi` apstrādā `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` un `START_REPLICATION ... LOGICAL`. `systemid` ir iestatīts kā `hash64(pd_cluster_id, keyspace_id)`, neatklājot PD identitāti.

`START_REPLICATION` opcijas `streaming`, `two_phase` un `messages` tiek pārsūtītas nemainītas uz `StreamSetup` un publicēšanas plūsmu. `streaming` prasa `proto_version` ≥ 2; `two_phase` prasa ≥ 3 un ka `two_phase` bija iestatīts slotu veidošanas brīdī, pretējā gadījumā tiek atgriezta protola kļūda.

Slotu stāvoklis tiek rakstīts `SYS_REPL_SLOT`; nomas epohe monotoni palielinās. Iegūšana, apstiprināšana un atbrīvošana ir salīdzinājuma-ieraksta rakstīšanas operācijas pret iepriekš nolasīto rindu, tāpēc divi strādnieki nekad nevar vienlaikus gūt to pašu epohu; novecojis strādnieks saņem `LeaseFenced` un neatrisinās jau apstiprinātu pozīciju. Katrs `StandbyStatusUpdate` izsauk PD `SetGCBarrier` ar `confirmed_commit_ts - 1`, lai ierakstītu GC barjeru, kura identificēta ar atslēgas telpas prefiksētu `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` saglabā klastera līmeņa ierakstus `SNAPSHOT 'export' | 'use' | 'nothing'`, lai jebkuras kodola `tablesync` strādnieks varētu nolasīt to pašu `snapshot_ts`. Eksportējot snapšotu, tiek reģistrēta arī PD pakalpojuma drošā punkta vērtība, lai sākotnējais `COPY` netiktu GC atbrīvots pirms tā pabeigšanas.

## Rāmjs

`ResolvedHeap` sapulcē datu plūsmas kopā ar `SYS_META_OBJ` / `SYS_DDL_JOB` notikumiem vienā secībā, kas sakārtota pēc `(commit_ts, start_ts)`.

- A režīma `TRUNCATE` izdod `Truncate ('T')` ar savu komitēšanas laika zīmogu, pārnēsājot teikuma `CASCADE` un `RESTART IDENTITY` opciju bitus, reģistrē atceļotos vecos apgabalus un nomāc atlikto dzēšanas atslēgu `old_scope_id`.
- Paplašinājuma tipi (`i8..u128`, `vector`) nosūta `Type ('Y')` pirms pirmā `Relation ('R')`, kas tos atsauc.
- `Relation` iestata tikai `0x01` primārās atslēgas flagu; `NOT NULL` un noklusējuma vērtības nodrošina replikas katalogs.
- Kālda trūkuma `OldValue` tiek meklēts pie `commit_ts - 1`; ja tas joprojām nav pieejams, tiek izraisīta kļūda—atjauninājumi nekad netiek uzskatīti par ievietošanas operācijām.
- V4 atcelšanas ieraksti nes 24 baitus `abort_lsn` / `abort_time`.
- Transakcijas tiek izsūtītas rinda pēc rindas; nosūtīšanas rindiņa tiek iztukšota starp rindām, un viena plūsma buferē maksimāli 64 MiB (`ReplConfig::max_buffer_len`).

## Ienākošā plūsma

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

`SslMode` pieņem `disable`, `allow`, `prefer`, `require`, `verify-ca` un `verify-full`.

`PgReplSubscriber` secīgi izpilda `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, sākotnējo `COPY` un `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` sniedz pēdējo saglabāto komitēšanas pozīciju, ko izsaucejs var saglabāt un nodot `resume_from` pēc pārsasaistes.

`InboundState` piemēro saņemtos ziņojumus `InboundSink`. `Origin` reģistrē jaunāko augšplūsmas avota pozīciju un tiek patērēts; `Message` tiek patērēts, nemainot stāvokli; `BeginPrepare` atver divu fāžu transakciju, un `Prepare` deleģē uz `InboundSink::prepare`. Kad tiek saskarts `'u'` slēdziens, esošā rinda vispirms tiek nolasīta no TiKV, un sākotnējā vērtība tiek ierakstīta atpakaļ—tā nekad netiek ierakstīta kā `NULL`.

Saglabāšanas kārta arī saņem `session_replication_role = replica`; dzinulis katru transakciju apzīmē ar `REPL_INBOUND_SOURCE = 1`, kas, kombinēts ar izejošo `filter_loop`, veido divvirzienu nulles ciklu.

## Apakšlomas robeža

`ReplBackend` ir vienīgā krātuves kontrace. Ievietošanas slānis to implementē, izmantojot keyspace klientu, kataloga kešatmiņu un PD klientu; `pg/repl` atrodas zem `pg/server` un ir atkarīgs tikai no `pg/spi`.

`PgReplService` implementē `ReplHandlerSpi`. Savienojumu tur servera puse, kas saskaņā ar PostgreSQL 19 `tablesync` prasībām sajauc un maršrutē SQL un replikācijas komandas.

## Ierobežojumi

- Noraida fiziskās replikācijas komandas (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- `DELETE` darbības tabulās ar `REPLICA IDENTITY NOTHING` tiek noraidītas: `pgoutput` nevar nodrošināt atslēgas kārpu.
- `prefer` vispirms mēģina izmantot TLS un pāriet uz nešifrētu savienojumu tikai tad, ja serveris noraida pāreju; `allow` vispirms mēģina izmantot nešifrētu savienojumu un, ja serveris to noraida, atkārtoti mēģina izmantot TLS. Autentifikācijas kļūdas netiek atkārtotas.
- Dzinis ir atdalīts no aizmugurējās sistēmas; TiKV adaptera galu-galā testēšana ar PostgreSQL 19 konteineru ietilpst nodarbināšanas un integrācijas slānī.
