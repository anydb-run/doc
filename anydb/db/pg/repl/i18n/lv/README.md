# anydb_pg_repl

Standarta PostgreSQL 19 un TiKV divvirzu loģiskā replikācija.

Izplūdes virzienā TiKV CDC tiek pārveidots `pgoutput` v1–v4 formātā; nemainīts PostgreSQL 19 sekundārais serveris var tieši pret `anydb` izpildīt `CREATE SUBSCRIPTION`.

Ieplūdes virzienā tiek patērēts standarta galvenais serveris, saglabātas nemainītās TOAST kolonnas un katram ierakstam pievienots marķieris, lai izplūdes CDC neatgrieztu ierakstus galvenajā serverī.

## Izplūde

`LsnTsoCodec` attēlo vienu TiKV apstiprinājuma laika zīmogu trīs PostgreSQL pozīcijās:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Šis attēlojums veido pilnu sakārtošanu TSO zemākajos 59 bitos. Palaikšanas brīdī `assert_commit_ts` noraida laika zīmogus, kas pārsniedz logu.

`PrimaryKeepalive.wal_end` nepārsniedz `(min_unflushed_commit_ts - 1) << 1`; sirdssitiens neapstiprina darījumus, kas vēl nav piegādāti sekundārajam serverim.

`ReplHandlerSpi` apstrādā `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` un `START_REPLICATION ... LOGICAL`. `systemid` ir `hash64(pd_cluster_id, keyspace_id)`, kas neatklāj PD identifikatoru.

`START_REPLICATION` opcijas `streaming`, `two_phase` un `messages` nemainītas tiek nodotas `StreamSetup` un publicēšanas plūsmai. `streaming` prasa, lai `proto_version` būtu vismaz 2; `two_phase` — vismaz 3 un lai slots izveides laikā būtu iespējots `two_phase`, citādi tiek atgriezta protokola kļūda.

Slots stāvoklis tiek ierakstīts `SYS_REPL_SLOT`; nomas ēra monotoni pieaug. Iegūšana, apstiprināšana un atbrīvošana ir `compare-and-put` rakstījumi jau lasītās rindās — divi strādnieki nevar vienlaikus izcīnīt vienu un to pašu ēru; vecais strādnieks saņem `LeaseFenced` un nepārraksta jau apstiprināto pozīciju. Katrā `StandbyStatusUpdate` ar `confirmed_commit_ts - 1` tiek izsaukts PD `SetGCBarrier`, lai iestatītu GC barjeru; identifikators ir keyspace prefiksu nes `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` klastera līmenī saglabā ierakstus `SNAPSHOT 'export' | 'use' | 'nothing'`; jebkura kodola `tablesync` strādnieks var izlasīt vienu un to pašu `snapshot_ts`. Eksportējot momentuzņēmumu, tiek reģistrēts arī PD pakalpojuma drošības punkts, lai sākotnējais `COPY` pabeigšanai tas netiktu atbrīvots ar GC.

## Kadri

`ResolvedHeap` apvieno datu plūsmu un `SYS_META_OBJ` / `SYS_DDL_JOB` notikumus vienā secībā pēc `(commit_ts, start_ts)`.

- A režīma `TRUNCATE` savā apstiprinājuma laika zīmogā sūta `Truncate ('T')` ar izteiksmes `CASCADE` un `RESTART IDENTITY` opcijas bitiem, reģistrē izbeigtos vecos darbības diapazonus un bloķē `old_scope_id` aizkavēto dzēšanas atslēgu.
- Paplašinātie tipi (`i8..u128`, `vector`) tiek sūtīti ar `Type ('Y')` pirms pirmās `Relation ('R')` rindas, kas uz tiem atsaucejas.
- `Relation` iestata tikai galvenās atslēgas karogu `0x01`; `NOT NULL` un noklusējuma vērtības nodrošina sekundārā servera katalogs.
- Aukstos trūkums `OldValue` tiek meklēts pie `commit_ts - 1`; ja tā joprojām trūkst, tiek izraisīta kļūda — atjauninājums nekad netiek uzskatīts par ievietošanu.
- v4 pārtraukuma ierakstā ir 24 baiti `abort_lsn` / `abort_time`.
- Darījumi tiek ģenerēti pa rindām; starp rindām nosūtīšanas rinda tiek iztukšota, un vienā plūsmā tiek buferēti ne vairāk kā 64 MiB (`ReplConfig::max_buffer_len`).

## Ieplūde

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

`PgReplSubscriber` secīgi izpilda `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, sākotnējo `COPY` un `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` norāda pēdējo diskā ierakstīto apstiprinājuma pozīciju; izsaukējs to var saglabāt pastāvīgi un pēc atkārtotas savienojuma uzstādīšanas nodot `resume_from`.

`InboundState` piemēro saņemtās ziņas `InboundSink`. `Origin` reģistrē jaunāko augšuplūdes avota pozīciju un patērē ziņu; `Message` tiek patērēta, bet nemaina stāvokli; `BeginPrepare` sāk divfāžu darījumu, savukārt `Prepare` nodod tālāk `InboundSink::prepare`. Saticot `'u'` kolonnu, vispirms tiek izlasīta pašreizējā TiKV rinda, pēc tam atpakaļ ierakstīta sākotnējā vērtība; `NULL` nekad netiek ierakstīts.

Diska ierakstīšanas āķis vienlaikus saņem `session_replication_role = replica`; dzinējs katram darījumam piešķir `REPL_INBOUND_SOURCE = 1`, kas kopā ar izplūdes `filter_loop` nodrošina divvirzu nullas cikla atgriezenisko saiti.

## Aizmugures saskarne

`ReplBackend` ir vienīgā krātuves līguma specifikācija. Ieviešanas slānis to realizē, izmantojot keyspace klientu, kataloga kešatmiņu un PD klientu; `pg/repl` atrodas zem `pg/server` un ir atkarīgs tikai no `pg/spi`.

`PgReplService` realizē `ReplHandlerSpi`; savienojumu joprojām uztur serveris, kas saskaņā ar PostgreSQL 19 `tablesync` prasībām jaukti maršrutē SQL un replikācijas komandas.

## Ierobežojumi

- Noraidīt fiziskās replicēšanas komandas (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Komanda `DELETE` uz tabulām ar `REPLICA IDENTITY NOTHING` tiek noraidīta: `pgoutput` nevar nodrošināt atslēgas kārpu.
- `prefer` vispirms izmanto TLS un tikai tad, ja serveris noraida pāreju, atkāpjas uz nešifrētu savienojumu; `allow` vispirms izmanto nešifrētu savienojumu un, ja serveris to noraida, atkārtoti mēģina ar TLS. Autentifikācijas kļūdas gadījumā atkārtots mēģinājums netiek veikts.
- Dzinējs un aizmugurējā sistēma ir atdalīti; TiKV adaptera un PostgreSQL 19 konteinera end-to-end testi pieder izvietošanas un integrācijas slānim.
