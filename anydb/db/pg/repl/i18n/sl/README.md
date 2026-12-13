# anydb_pg_repl

Standardna dvosmerna logična replikacija med PostgreSQL 19 in TiKV.

V izhodni smeri se TiKV CDC pretvori v `pgoutput` v1–v4; nespremenjeni PostgreSQL 19 sekundarni primerki lahko neposredno za `anydb` izvedejo `CREATE SUBSCRIPTION`.

V vhodni smeri se porabljajo podatki iz standardnega primarnega primerka, ohranijo se nespremenjeni stolpci TOAST, vsakemu zapisu pa se doda oznaka, da izhodni CDC zapisa ne bi vrnil nazaj v primarni primerek.

## Izhodna smer

`LsnTsoCodec` preslika časovni žig potrditve TiKV v tri položaje PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Ta preslikava zagotavlja skupni vrstni red po spodnjih 59 bitih TSO. Ob zagonu `assert_commit_ts` zavrne časovne žige zunaj okna.

`PrimaryKeepalive.wal_end` ne preseže `(min_unflushed_commit_ts - 1) << 1`, zato srčni utrip ne potrdi transakcij, ki še niso bile dostavljene sekundarnemu primerku.

`ReplHandlerSpi` obravnava `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` in `START_REPLICATION ... LOGICAL`. `systemid` je `hash64(pd_cluster_id, keyspace_id)`, zato identifikator PD-ja ni izpostavljen.

Možnosti `streaming`, `two_phase` in `messages` iz `START_REPLICATION` se nespremenjene prenesejo v `StreamSetup` in tok objavljanja. `streaming` zahteva `proto_version` vsaj 2, `two_phase` pa vsaj 3 ter da je `two_phase` bil omogočen ob ustvarjanju reže; sicer se vrne napaka protokola.

Stanje reže se zapiše v `SYS_REPL_SLOT`, epoch najema pa se monotono povečuje. Pridobitev, potrditev in sprostitev so zapisi compare-and-put na že prebrani vrstici, zato si dva delavca ne moreta hkrati osvojiti istega epocha; stari delavec prejme `LeaseFenced` in ne prepisuje že potrjenega položaja. Vsak `StandbyStatusUpdate` s `confirmed_commit_ts - 1` v PD-ju izvede `SetGCBarrier` in namesti oviro za GC, označeno s predpono keyspaceja kot `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` na ravni klasterja hrani zapise `SNAPSHOT 'export' | 'use' | 'nothing'`, tako da lahko `tablesync` delavec na poljubnem jedru prebere isti `snapshot_ts`. Ob izvozu posnetka se registrira tudi varnostna točka storitve PD, da GC ne bi odstranil posnetka, preden se konča začetni `COPY`.

## Okvirji

`ResolvedHeap` združi podatkovni tok in dogodke `SYS_META_OBJ` / `SYS_DDL_JOB` v en zaporedni tok po `(commit_ts, start_ts)`.

- `TRUNCATE` v načinu A ob lastnem časovnem žigu potrditve izda `Truncate ('T')` z nastavljenimi bitoma za možnosti `CASCADE` in `RESTART IDENTITY` izraza, registrira umaknjeno staro območje ter blokira ključe za odloženo brisanje z `old_scope_id`.
- Razširjene vrste (`i8..u128`, `vector`) pred prvo `Relation ('R')`, ki nanje sklicuje, pošljejo `Type ('Y')`.
- `Relation` nastavi samo glavno ključno zastavico `0x01`; `NOT NULL` in privzete vrednosti zagotavlja imenik sekundarnega primerka.
- Za `OldValue`, ki manjka zaradi hladnega začetka, se izvede povratno iskanje pri `commit_ts - 1`; če še vedno manjka, se javi napaka, posodobitev pa se nikoli ne obravnava kot vstavljanje.
- Zapisi o prekinitvi v v4 vsebujejo 24 bajtov `abort_lsn` / `abort_time`.
- Transakcije se izdajajo po vrsticah, med vsako vrstico pa se pošiljalna vrstica izprazni; en sam tok lahko v predpomnilniku shrani največ 64 MiB (`ReplConfig::max_buffer_len`).

## Vhodna smer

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

`SslMode` sprejema `disable`, `allow`, `prefer`, `require`, `verify-ca` in `verify-full`.

`PgReplSubscriber` zaporedoma izvede `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, začetni `COPY` in `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` podaja zadnji trajno zapisan položaj potrditve, ki ga klicatelj lahko shrani in ob ponovni povezavi posreduje prek `resume_from`.

`InboundState` prejete sporočila uporabi v `InboundSink`. `Origin` zabeleži najnovejši položaj izvora na zgoraj in ga porabi, `Message` se porabi, ne da bi spremenil stanje, `BeginPrepare` začne dvofazno transakcijo, `Prepare` pa jo preda `InboundSink::prepare`. Ob stolpcu `'u'` se najprej prebere trenutna vrstica iz TiKV-ja, nato se vanjo zapiše prvotna vrednost; `NULL` se nikoli ne zapiše.

Ob zapisu na disk se hkrati prejme `session_replication_role = replica`; pogon vsaki transakciji doda oznako `REPL_INBOUND_SOURCE = 1`, kar skupaj z izhodnim `filter_loop` ustvari dvosmerno zanko brez povratnih zapisov.

## Meje zalednega dela

`ReplBackend` je edina pogodba za shranjevanje. Plast uvedbe ga implementira s klientom keyspaceja, predpomnilnikom imenika in klientom PD-ja; `pg/repl` je pod `pg/server` in je odvisen samo od `pg/spi`.

`PgReplService` implementira `ReplHandlerSpi`; povezavo obvladuje strežnik, ki v skladu z zahtevami PostgreSQL 19 `tablesync` mešano usmerja SQL in replikacijske ukaze.

## Omejitve

- Zavračanje navodil za fizično kopiranje (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Na tabelah z `REPLICA IDENTITY NOTHING` bo `DELETE` zavržen: `pgoutput` ne more zagotoviti ključnega tupleja.
- `prefer` najprej poskusi TLS in se vrne na nešifrirano povezavo le, če strežnik zavrne nadgradnjo; `allow` najprej poskusi nešifrirano povezavo, ob zavrnitvi pa poskusi znova z TLS. Neuspešna avtentikacija ne sproži ponovnega poskusa.
- Pogon in zaledni sistem sta ločena; end-to-end preizkusi adapterja TiKV s posodo PostgreSQL 19 sodijo v plast razporejanja in integracije.
