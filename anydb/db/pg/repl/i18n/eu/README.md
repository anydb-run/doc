# anydb_pg_repl

PostgreSQL 19 estandarraren eta TiKV-ren arteko erreplikazio logiko bikoitza.

Kanpora-noranzkoan TiKV CDC `pgoutput` v1–v4 bihurtzen da, eta aldatu gabeko PostgreSQL 19 sekundarioak zuzenean `anydb`-n `CREATE SUBSCRIPTION` exekutatu dezake.

Sarrera-noranzkoan primario estandarra kontsumitzen da, aldatu gabeko TOAST zutabeak gordeta, eta idazketa bakoitzari marka jarri, kanporako CDC-k idazketak primarioko itzulik ez izan ezartzeko.

## Kanporatzea

`LsnTsoCodec`-k TiKV konpromiso-ordu-marka bat PostgreSQL kokapen hamaietara mapatzen du:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Mapa horrek TSO-ren beheko 59 bitetan ordena totala osatzen du. Abioan `assert_commit_ts` erabiltzen da atalasea gainditzen duten ordu-markak baztertzeko.

`PrimaryKeepalive.wal_end` ez da `(min_unflushed_commit_ts - 1) << 1` gainditzen; pultsuek ez dute sekundarioa iristen ari den transakzioa berresten.

`ReplHandlerSpi`-k `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` eta `START_REPLICATION ... LOGICAL` kudeatzen ditu. `systemid`-k `hash64(pd_cluster_id, keyspace_id)` balioa du, eta ez du PD identifikatzailea erakusten.

`START_REPLICATION`-en `streaming`, `two_phase` eta `messages` aukerak zehazki `StreamSetup` eta argitalpen-fluxuari pasatzen zaizkio. `streaming`-k `proto_version` gutxienez 2 izatea eskatzen du, `two_phase` gutxienez 3 eta slot sortzean `two_phase` gaituta egotea; bestela, protokolo-errorea itzultzen da.

Slot-egoera `SYS_REPL_SLOT`-en idazten da, eta litzun-epoka monotoneki handitzen da. Eskuratu, onartu eta askatu eginak irakurri den erraldean compare-and-put idazketak dira; ezin dute bi lan-kideak berezki epoka bera irabazi, zaharrengo lan-kideak `LeaseFenced` jaten du eta ez du berretutako kokapena gainbidetzen. `StandbyStatusUpdate` bakoitzak `confirmed_commit_ts - 1` balioa erabiliz PD `SetGCBarrier` deitzen du GC Barrier instalatzeko, identifikatzailea keyspace aurreratuko duen `anydb_ks{id}_slot_{id}` dena.

`SYS_REPL_SNAPSHOT`-ek cluster mailako `SNAPSHOT 'export' | 'use' | 'nothing'` erregistroa gordetzen du, nukleo edonakoen `tablesync` lan-kideak `snapshot_ts` bera irakur dezakeena. Snapshot esportatzean PD segurtasun-puntu bat erregistratzen da, lehenengo `COPY` osatzen den arte GC-k ez dezakozun berreskuratu.

## Koadroak

`ResolvedHeap`-k datu-fluxua eta `SYS_META_OBJ` / `SYS_DDL_JOB` gertakiak `(commit_ts, start_ts)` arabera ordena bakar batean elkartzen ditu.

- A moduko `TRUNCATE`-k bere konpromiso-ordu-markan `Truncate ('T')` bidaltzen du, adierazmenaren `CASCADE` eta `RESTART IDENTITY` aukera-bitoiok zartatik, erretiratu diren lehenengo esparruak erregistratuz eta `old_scope_id`-ren atzerapeneko ezabaketa-gakoak blokeatuz.
- Mota hedatuen (`i8..u128`, `vector`) kasuan, lehen `Relation ('R')` aipamendua baino lehen `Type ('Y')` bidaltzen da.
- `Relation`-k `0x01` gakotik leheneko bandera soilik ezartzen du; `NOT NULL` eta balio lehenetsiak sekundioko katalogoak ematen ditu.
- Hotzetik hutsik dagoen `OldValue`-a `commit_ts - 1`-ean berreskuratzen da; oraindik hutsik badago errorea ematen du, inoiz ez da eguneratzeak txertaketa gisa hartzen.
- v4 abortu-erregistroak 24 byteko `abort_lsn` / `abort_time` darama.
- Transakzioak lerroz-lerro sortzen dira, lerro bakoitzaren artean bidalketa-ilara hutsik egiten da, eta fluxu bakarrak gehienez 64 MiB (`ReplConfig::max_buffer_len`) buferatu ditzake.

## Sarrera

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

`SslMode`-k `disable`, `allow`, `prefer`, `require`, `verify-ca` eta `verify-full` onartzen ditu.

`PgReplSubscriber`-k `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY` hasierakoa eta `START_REPLICATION ... (origin 'none', proto_version '4')` jarraian exekutatu egiten ditu. `applied_lsn`-k azkeneko diskoan idatzitako konpromiso-puntu ematen du; deitzailoak iraungarri gorde eta berrerakin `resume_from`-ri pasa dezake.

`InboundState`-k jaso diren mezuak `InboundSink`-n aplikatzen ditu. `Origin`-k goiko-berriko jatorri-puntura berenesten eta kontsumitzen du, `Message`-a kontsumitzen da baina egoera ez da aldatzen, `BeginPrepare`-k bi-fasiko transakzioa hasten du, eta `Prepare`-ak gero `InboundSink::prepare`-ri ematen dio. `'u'` zutabea aurkitzen denean, lehen TiKVko lerro unekoa irakurri eta balio jatorria idazten da; inoiz ez da `NULL` bezala idazten.

Diskoan idazteko hookak `session_replication_role = replica` jaso egiten du aldi berean; engineak transakzio bakoitzari `REPL_INBOUND_SOURCE = 1` markatzen dio, kanporako `filter_loop`-arekin batera norabide bikoitzeko loop zero sortuz.

## Backend-muga

`ReplBackend`-a biltegiratzeko kontratu bakarra da. Deploy mailak keyspace bezeroak, katalogu-cachea eta PD bezeroak erabiltzen ditu hori inplementatzeko; `pg/repl` `pg/server`-en azpian dago, eta soilik `pg/spi`-en menpe dago.

`PgReplService`-k `ReplHandlerSpi` inplementatzen du; konekzioa zerbitzariak mantentzen du, eta PostgreSQL 19 `tablesync`-ren eskaera arabera SQL eta erreplikazio-agintzak nahasketa-bideaturatzen ditu.

## Mugak

- Erreplikazio fisikoko aginduak (`BASE_BACKUP`, `UPLOAD_MANIFEST`) ukatzen dira.
- `REPLICA IDENTITY NOTHING` duen taula bateko `DELETE` eragiketak ukatuko dira: `pgoutput`-ek ezin du gako-tupla eman.
- `prefer` moduak lehenik TLS erabiltzen du, eta zerbitzariak TLSra bihurtzea ukatzen duenean soilik aldatzen da testu arruntera; `allow` moduak lehenik testu arrunta erabiltzen du, eta zerbitzariak testu arrunta ukatzen duenean TLS erabiliz berriro saiatzen da. Autentifikazioak huts eginez gero, ez da berriro saiatuko.
- Motorra eta atzealdea desakoplatuta daude; TiKV egokitzailearekin eta PostgreSQL 19 edukiontziarekin egindako muturretik muturrerako probak zabalketa- eta integrazio-geruzari dagozkio.
