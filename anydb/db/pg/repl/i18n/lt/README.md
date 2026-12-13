# anydb_pg_repl

Standartinis dvikryptis loginis kopijavimas tarp „PostgreSQL 19" ir TiKV.

Išorinė kryptis konvertuoja TiKV CDC į `pgoutput` v1–v4; nekeistas „PostgreSQL 19" pakopos mazgas gali tiesiogiai vykdyti `CREATE SUBSCRIPTION` prieš `anydb`.

Vidinė kryptis suvartoja standartinį pagrindinį mazgą, išsaugo nepakeistus TOAST stebmenis ir kiekvienam įrašui priskiria ženklą, kad išorinis CDC neatsuktų įrašų atgal į pagrindinį mazgą.

## Išorinė kryptis

`LsnTsoCodec` atvaizduoja TiKV komitavimo laiko žymuo į tris „PostgreSQL" pozicijas:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Šis atvaizdavimas apatiniais 59 TSO bitais sudaro pilną eiliškumą. Paleidimo metu `assert_commit_ts` atmeta laiko žymus, išeinančius iš lango.

`PrimaryKeepalive.wal_end` neviršija `(min_unflushed_commit_ts - 1) << 1`; širdies plakimas nepatvirtina dar nepasiekusių pakopos mazgo transakcijų.

`ReplHandlerSpi` apdoroja `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` ir `START_REPLICATION ... LOGICAL`. `systemid` yra `hash64(pd_cluster_id, keyspace_id)`, neatleidžiant PD tapatybės.

`START_REPLICATION` parinktais `streaming`, `two_phase` ir `messages` nekeisti perduodamos į `StreamSetup` ir publikavimo srautą. `streaming` reikalauja, kad `proto_version` būtų ne mažiau kaip 2, `two_phase` – ne mažiau kaip 3 ir kad lizdo sukūrimo metu būtų įgalinta `two_phase`, kitaip grąžinama protokolo klaida.

Lizdo būsena rašoma į `SYS_REPL_SLOT`, nuomos epocha didėja monotoniskai. Gaunimas, patvirtinimas ir atleidimas yra compare-and-put rašymai į perskaitytą eilutę; du darbuotojai negali vienu metu laimėti tos pačios epochos; senasis darbuotojas gauna `LeaseFenced` ir neperrašys patvirtintos pozicijos. Kiekvienas `StandbyStatusUpdate` su `confirmed_commit_ts - 1` kviečia PD `SetGCBarrier`, kad įdiegtų GC barjerą, identifikuojamą kaip `anydb_ks{id}_slot_{id}` su keyspace priekiniu priedu.

`SYS_REPL_SNAPSHOT` klasterio lygmenyje saugo `SNAPSHOT 'export' | 'use' | 'nothing'` įrašus; bet kuris `tablesync` darbuotojas bet kuriame branduolyje gali perskaityti tą patį `snapshot_ts`. Eksportuojant snapshothą taip pat registruojamas PD paslaugos saugus taškas, kad pradinis `COPY` prieš užbaigimą nebūtų surinktas GC.

## Rėmelis

`ResolvedHeap` sujungia duomenų srautą su `SYS_META_OBJ` / `SYS_DDL_JOB` įvykiais į vieną seką pagal `(commit_ts, start_ts)`.

- A režimo `TRUNCATE` savo komitavimo laiko žymyje išsiunčia `Truncate ('T')`, nešdamas sakinio `CASCADE` ir `RESTART IDENTITY` parinkčių bitus, registruodamas išvestą seną veiklos sritį ir uždengdamas `old_scope_id` vėluojančių ištrynimų raktus.
- Ištęstiniai tipai (`i8..u128`, `vector`) prieš pirmą `Relation ('R')`, kuris juos cituoja, siunčia `Type ('Y')`.
- `Relation` nustato tik `0x01` pagrindinio rakto ženklu; `NOT NULL` ir numatytosios reikšmės pateikiamos pakopos mazgo katalogo.
- Šalto trūkumo `OldValue` ieškoma `commit_ts - 1` pozicijoje; jei vis dar trūksta, rodoma klaida, niekada atnaujinimas nelaikomas įdėjimu.
- v4 nutraukimo užrašai turi 24 baitų `abort_lsn` / `abort_time`.
- Transakcijos generuojamos eilutė po eilutę; tarp kiekvienos eilutės ištuštinama siuntimo eilė; vienas srautas buferizuoja ne daugiau kaip 64 MiB (`ReplConfig::max_buffer_len`).

## Vidinė kryptis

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

`SslMode` priima `disable`, `allow`, `prefer`, `require`, `verify-ca` ir `verify-full`.

`PgReplSubscriber` iš eilės vykdo `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, pradinį `COPY` ir `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` parodo paskutinę į diską įrašytą komitavimo poziciją; kviestysis gali ją išsaugoti ir po perklijavimo perduoti į `resume_from`.

`InboundState` taiko gautas žinutes į `InboundSink`. `Origin` įrašo naujausią viršutinės srities pradinės poziciją ir yra suvartojamas, `Message` suvartojamas, bet nepakeičia būsenos, `BeginPrepare` pradeda dviejų etapų transakciją, `Prepare` perduodamas į `InboundSink::prepare`. Susitaikius `'u'` stebmenį, pirmiausia perskaioma dabartinė TiKV eilutė, tada atgal įrašoma originali reikšmė, niekada nesirašoma `NULL`.

Disko įrašymo kabliukas taip pat gauna `session_replication_role = replica`; variklis kiekvienai transakcijai priskiria `REPL_INBOUND_SOURCE = 1`, kartu su išoriniu `filter_loop` sudaro dvikryptį be atšokimo kopijavimą.

## Galinių mazgų riba

`ReplBackend` yra vienintelė saugyklos sutartis. Diegimo sluoksnis ją įgyvendina naudodamas keyspace klientą, katalogo kešą ir PD klientą; `pg/repl` yra po `pg/server`, priklauso tik nuo `pg/spi`.

`PgReplService` įgyvendina `ReplHandlerSpi`; ryšys vis tiek laikomas serverio pusėje, kuris pagal „PostgreSQL 19" `tablesync` reikalavimus maišto maršrutuoja SQL ir kopijavimo komandas.

## Apribojimai

- Atsisakoma fizinio kopijavimo instrukcijoms (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Lentelėse, kurioms nustatyta `REPLICA IDENTITY NOTHING`, `DELETE` bus atmesta: `pgoutput` negali pateikti raktų tuplio.
- `prefer` pirmiausia naudojamas su TLS ir perjungiamas į nešifruotą ryšį tik tada, kai serveris atsisako atnaujinti; `allow` pirmiausia naudojamas be TLS, o kai serveris atmeta nešifruotą ryšį, bandoma iš naujo su TLS. Autentifikavimo klaida nebus kartojama.
- Variklis atskirtas nuo galinės sistemos; TiKV adapterio ir PostgreSQL 19 konteinerio „galas į galą" testai priklauso diegimo ir integracijos sluoksniui.
