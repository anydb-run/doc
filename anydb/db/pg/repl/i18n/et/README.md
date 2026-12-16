# anydb_pg_repl

Kahepoolne loogiline replikatsioon standardse PostgreSQL 19 ja TiKV vahel.

Väljuv suund teisendab TiKV CDC vormingusse `pgoutput` v1–v4; muutmata PostgreSQL 19 repliik võib otse `anydb` vastu käsu `CREATE SUBSCRIPTION` täita.

Sisenev suund töötleb standardset primaarinstantsi, säilitab muutumatuna TOAST-veerud ja märgistab iga kirjutise, et väljuv CDC ei tagasta kirjutisi primaarse instantsi poole.

## Väljuv suund

`LsnTsoCodec` kaardistab TiKV kinnituse ajatempli kolmele PostgreSQL asukohale:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Kaardistus moodustab TSO madalaima 59 biti täieliku järjestuse. Käivitamisel lükkab `assert_commit_ts` tagasi ajatemplid, mis jäävad määratletud aknast väljapoole.

`PrimaryKeepalive.wal_end` ei ületa väärtust `(min_unflushed_commit_ts - 1) << 1`; südamelöögid ei kinnita kunagi transaktsioone, mida repliik pole veel vastu võtnud.

`ReplHandlerSpi` töötleb käske `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` ja `START_REPLICATION ... LOGICAL`. `systemid` seatakse väärtusele `hash64(pd_cluster_id, keyspace_id)`, ilma et PD identiteet avalikustataks.

Käsul `START_REPLICATION` olevad valikud `streaming`, `two_phase` ja `messages` edastatakse sõna-sõnalt struktuurile `StreamSetup` ja avaldamisvoole. `streaming` eeldab `proto_version` ≥ 2; `two_phase` eeldab ≥ 3 ning seda, et `two_phase` oleks sloti loomisel lubatud, vastasel juhul tagastatakse protokolli viga.

Sloti olek kirjutatakse andmestikusse `SYS_REPL_SLOT`; liisingu ajastu suureneb monotoonselt. Omandamine, kinnitamine ja vabastamine on kõik võrdlus-ja-panek-kirjutised varem loetud rea suhtes, mistõttu ei saa kaks töötajat kunagi sama ajastu korraga võita; aegunud töötaja saab tõrke `LeaseFenced` ja ei kirjuta üle juba kinnitatud positsiooni. Iga `StandbyStatusUpdate` kutsub PD-sse `SetGCBarrier` väärtusega `confirmed_commit_ts - 1`, et paigaldada prügikoguri tõke, mida identifitseerib klahvipiirkonna eesliitega nimi `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` salvestab klasteritasemelisi kirjeid väärtustest `SNAPSHOT 'export' | 'use' | 'nothing'`, nii et `tablesync`-töötaja mis tahes tuumas suudab lugeda sama `snapshot_ts`. Pildi eksportimisel registreeritakse ka PD-teenuse turvapunkt, et algset `COPY`-operatsiooni ei eemaldaks prügikogur enne selle lõppu.

## Kaader

`ResolvedHeap` ühendab andmevood sündmustega `SYS_META_OBJ` / `SYS_DDL_JOB` üheks järjestuseks, mis on korrastatud paarina `(commit_ts, start_ts)`.

- Režiimi A `TRUNCATE` väljastab `Truncate ('T')` oma kinnituskellaajamiga, edendades lause `CASCADE` ja `RESTART IDENTITY` valikubitsid, registreerides taandunud vanad ulatused ning surudes alla edasilükatud kustutamise võtme `old_scope_id` jaoks.
- Laienenud tüübid (`i8..u128`, `vector`) saadavad `Type ('Y')` enne esimest `Relation ('R')`-t, mis neid viitab.
- `Relation` seab ainult `0x01` põhvõtme lipu; `NOT NULL` ja vaikimisi väärtused tarnitakse dubleerija kaataloogist.
- Külm puudujääk `OldValue` otsitakse aegts `commit_ts - 1` hetkel; kui see endiselt puudub, tõstetakse viga – uuendusi ei käsitleta kunagi sisestustena.
- v4 katkestuse salvestused kannavad 24 baiti `abort_lsn` / `abort_time`.
- Tehingud väljastatakse rida kaupa; saatmisjärjekorda tühjendatakse ridade vahel ja üksik voo puhul on puhverdatav maht kõige rohkem 64 MiB (`ReplConfig::max_buffer_len`).

## Sissetulev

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

`SslMode` aktsepteerib `disable`, `allow`, `prefer`, `require`, `verify-ca` ja `verify-full`.

`PgReplSubscriber` teostab järjest `IDENTIFY_SYSTEM`i, `CREATE_REPLICATION_SLOT`i, algse `COPY` ja `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` näitab viimast püsiasse salvestatud kinnituspunkti, mille kutsuja võib püsiasse kirjutada ja ühenduse taastamisel edastada `resume_from`i.

`InboundState` rakendab vastu võetud sõnumeid `InboundSink`ule. `Origin` registreerib viimase ülesvoolu allika positsiooni ja tarbitakse; `Message` tarbitakse olekut muutmata; `BeginPrepare` avab kahefaasilise tehingu ja `Prepare` edastab `InboundSink::prepare`ile. Kui kohtab `'u'` veergu, loetakse eelkõige jooksev rida TiKV-st ja kirjutatakse tagasi algne väärtus – seda ei kirjutata kunagi `NULL`-ina.

Püsiasse salvestamise käsi saab ka `session_replication_role = replica`; mootor paneb iga tehingule märkuse `REPL_INBOUND_SOURCE = 1`, mis koos väljumise `filter_loop`-iga moodustab kaksiksuunalise nulltsükli.

## Tagariba piir

`ReplBackend` on ainus salvestusleping. Paigutuse kiht realiseerib selle võtmealuse klienti, kaataloogu puhvre ja PD klient; `pg/repl` asub `pg/server` all ja sõltub ainult `pg/spi`-st.

`PgReplService` rakendab `ReplHandlerSpi`. Ühenduse hoiab endale serveri pool, mis segab ja suunab SQL- ning replikatsioonikäsureid vastavalt PostgreSQL 19 `tablesync` nõuetele.

## Piirangud

- Füüsilised replikatsioonikäsuread (`BASE_BACKUP`, `UPLOAD_MANIFEST`) lükkatakse tagasi.
- `DELETE` tabelitel, millel on `REPLICA IDENTITY NOTHING`, lükatakse tagasi: `pgoutput` ei suuda pakkuda võtmekorpet.
- `prefer` üritab esmalt TLS-i ja lülitub krüpteerimata ühendusele alles siis, kui server keeldub ühenduse uuendamisest; `allow` üritab esmalt krüpteerimata ühendust ja kordab TLS-iga siis, kui server lükkab krüpteerimata ühenduse tagasi. Autentimise ebaõnnestumisi ei korrata.
- Mootor on tagarakendusest lahkutatud; TiKV adapteri lõpust lõpuni testimine PostgreSQL 19 kontaineriga kuulub implementatsiooni- ja integreerimiskihini.
