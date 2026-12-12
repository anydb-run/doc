# anydb_pg_repl

Standardne kahepoolne loogiline replikatsioon PostgreSQL 19 ja TiKV vahel.

Väljuvas suunas teisendatakse TiKV CDC vormingusse `pgoutput` v1–v4; muutmata PostgreSQL 19 järelkoopia suudab `anydb` jaoks otse täita käsu `CREATE SUBSCRIPTION`.

Sisenevas suunas tarbitakse standardsest põhikoopiast, säilitatakse muutumatuid TOAST-i veergu ja märgistatakse iga kirjutamine, et väljuv CDC ei tagastaks kirjutusi põhikoopiale.

## Väljuv suund

`LsnTsoCodec` kaardistab ühe TiKV kinnituse ajatempli kolme PostgreSQL-i asukoha:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Kaardistus loob TSO madalaima 59 bitti põhjal täieliku järjestuse. Käivitamisel lükkab `assert_commit_ts` tagasi aknast välja jäävad ajatemplid.

`PrimaryKeepalive.wal_end` ei ületa väärtust `(min_unflushed_commit_ts - 1) << 1`; südamelöögid ei kinnita transaktioone, mis pole veel järelkoopiale jõudnud.

`ReplHandlerSpi` töötleb `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` ja `START_REPLICATION ... LOGICAL`. `systemid` võetakse väärtusest `hash64(pd_cluster_id, keyspace_id)`; PD identifikaatorit ei avaldata.

Valikud `streaming`, `two_phase` ja `messages` käskudest `START_REPLICATION` lähevad muutumatult `StreamSetup`-i ja avaldamisvoogu. `streaming` nõuab `proto_version` vähemalt 2, `two_phase` aga vähemalt 3 ning see peab olema lubatud juba sloti loomisel; vastasel juhul tagastatakse protokolli viga.

Sloti olek kirjutatakse `SYS_REPL_SLOT`-i; lease'i epoch kasvab monotoonselt. Hankimine, kinnitamine ja vabastamine toimuvad juba loetud rea compare-and-put-kirjutustena – kaks workerit ei saa sama epoch'i korraga võita; vanem worker saab vea `LeaseFenced` ega kirjuta üle juba kinnitatud asukohta. Iga `StandbyStatusUpdate` kutsub PD-sse `SetGCBarrier` väärtusega `confirmed_commit_ts - 1`, et paigaldada GC tõkke, mille tuvastusmärk on keyspace'i eesliitega `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` salvestab klasteri tasemel kirjeid `SNAPSHOT 'export' | 'use' | 'nothing'`; iga tuuma `tablesync` worker suudab lugeda sama `snapshot_ts`-i. Pildi eksportimisel registreeritakse ka PD-teenuse turvapunkt, et seda ei vabastataks GC poolt enne algse `COPY`-töö lõppemist.

## Kaadrid

`ResolvedHeap` ühendab andmevoo ja sündmused `SYS_META_OBJ` / `SYS_DDL_JOB` üheks järjestuseks võtme `(commit_ts, start_ts)` järgi.

- Režiimi A `TRUNCATE` saadab omaenda kinnituse ajatempli juures `Truncate ('T')`, kaasates käsu valikud `CASCADE` ja `RESTART IDENTITY`, registreerib kasutusest kõrvaldatud vanad ulatused ning blokeerib `old_scope_id` viivitatud kustutamise võtmed.
- Lahtitüüpide (`i8..u128`, `vector`) kohta saadetakse `Type ('Y')` enne esimest neid viitavat `Relation ('R')`-i.
- `Relation` seab ainult põhi võtme märgi `0x01`; `NOT NULL` ja vaikeväärtused tagab järelkoopia kataloog.
- Külmalt puuduv `OldValue` otsitakse tagasi ajatempli `commit_ts - 1` juures; kui see on endiselt puudu, tekitatakse viga – uuendust ei käsitata kunagi sisestusena.
- v4 tühistusmärge kannab 24 baiti andmeid `abort_lsn` / `abort_time`.
- Transaktsioonid genereeritakse read kaupa; iga rea vahel tühjendatakse saatmisjärjekord. Üks voog võib puhverdada maksimaalselt 64 MiB (`ReplConfig::max_buffer_len`).

## Sisenev suund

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

`SslMode` aktsepteerib väärtusi `disable`, `allow`, `prefer`, `require`, `verify-ca` ja `verify-full`.

`PgReplSubscriber` täidab järjest `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, algse `COPY`-töö ja `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` annab viimase kettale kirjutatud kinnituse asukoha; kutsuja võib selle püsivalt salvestada ja pärast ühenduse taastamist edastada parameetrina `resume_from`.

`InboundState` rakendab vastu võetud sõnumeid `InboundSink`-is. `Origin` salvestab viimase ülemvoolu allika asukoha ja tarbib selle; `Message` tarbitakse, kuid ei muuda olekut; `BeginPrepare` alustab kaheastmelist transaktiooni, mille `Prepare` edastab seejärel `InboundSink::prepare`-le. Kui kohatakse veergu `'u'`, loetakse kõigepealt TiKV-i praegune rida ja kirjutatakse tagasi algne väärtus – `NULL`-i ei kirjutata kunagi.

Kui kettalekirjutamise haak saab samal ajal `session_replication_role = replica`, märgistab mootor iga transaktiooni väärtusega `REPL_INBOUND_SOURCE = 1`, mis koos väljuva `filter_loop`-iga moodustab kahepoolse null-tsüklilise lahenduse.

## Backendi piir

`ReplBackend` on ainus salvestuslehe. Paigalduskiht rakendab seda keyspace'i kliendi, kataloogipuhvri ja PD kliendi abil; `pg/repl` asub `pg/server` all ja sõltub ainult `pg/spi`-st.

`PgReplService` rakendab `ReplHandlerSpi`-d. Ühenduse hoiab endiselt server, mis segab PostgreSQL 19 `tablesync`-i nõuete kohaselt SQL-i ja replikatsioonikäsklusi.

## Piirangud

- Füüsilise replikatsiooni käsklused (`BASE_BACKUP`, `UPLOAD_MANIFEST`) keelatakse.
- Tabelitel, kus on määratud `REPLICA IDENTITY NOTHING`, keelatakse `DELETE`: `pgoutput` ei suuda esitada võtmekogumit.
- `prefer` kasutab esmalt TLS-i ja langeb tagasi avatud ühendusele ainult siis, kui server keeldub ülesviimisest; `allow` kasutab esmalt avatud ühendust ja kui server seda keeldub, proovitakse TLS-i abil uuesti. Autentimise ebaõnnestumisel katsetust ei korrata.
- Mootor on tagaosast lahti seotud; TiKV adapteri ja PostgreSQL 19 konteineri otsast otsani testid kuuluvad paigaldus- ja integratsioonitasandile.
