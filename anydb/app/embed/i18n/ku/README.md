# anydb

`anydb` crate-a motorê yekbûyî yê anydb e: ew di hundirê pêvajoyê de «yek bingeha Infra/CDC/GC + N bingehên karê SQL» pêk tîne, rasterast katalog, cihkar û xerîdarê TiKV-yê bang dike û kodkirin/vekodkirina PostgreSQL Wire-ê derbas dike.

Ew du cureyên pirsgirêkan çareser dike:

- Sepan an ceribandin hewce dike ku di heman pêvajoyê de motoreke rastîn a SQL a pir-kiryeran bixebitîne, bêyî ku barê torê an protokolan hilgire;
- Pêvajoya paşxaneyê ya `anydbd` hewceyê bingeheke demjimêrî ya ji nû ve bikaranînbar e: hilbijartina bingehê, girêdan, belavkirina bê-derxistinê di navbera bingehan de, berhevkirina hesabkirinê û

## Destpêka bilez

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 1 coreyê Infra zêde dike, bi giştî 3 core hene
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

Her thread tenê yek cihê instanceyê ji bo `AnyDbInstance` heye. Avakirina dubare `Error::DuplicateInstance` vedigerîne; piştî berdana instanceya yekem, dîsa dikare were avakirin.

## Cureyên Bingehan

- `AnyDbInstance`: xwediyê coreyê Infra û `worker_core_cnt` coreyên kar e; ji hilbijartina coreyan, belavkirina rêkûpêk a têkçûna CDC, hesabkirin û safana kontrolê berpirs e.
- `SessionHandle`: handleya SQL-ê ya veqetandî ya `!Send` e ku bi Reactorê heyî ve girêdayî ye. Gotar bi rêya `anydb_parser -> anydb_plan -> anydb_exec` tên bicihkirin; tabloyên virtual ji aliyê `anydb_sysview` ve tên sentezkirin, û `EXPLAIN` ji aliyê `anydb_gen` ve tên nîşandan. JOIN-a gelek tabloyan, `WHERE`, komkirin, fonksiyonên pencereyê, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, transaksiyonên eşkera û parametreyên protokola berfirehkirî piştgirî dike.
- `PgOrgAuth`: şîfrekirina têketinê û pejîrandina girêdanê ya li ser bingeha `OrgPlane` ye; li gorî rêza TLS SNI, parametreya `org`, `user@org`, tenantê standard rêya girêdanê diyar dike, û bi `SYS_CONN_LEASE` sînorên girêdanê di asta tenant/verdana daneyan/rolê de bi tundî pêk tîne.
- `EmbedSqlSession`: `SqlSessionSpi` pêk tîne, da ku `pg/server` rasterast bi rêya girêdana PG Wire were ajotin.
- `EmbedReplBackend`: `ReplBackend` di `pg/repl` de pêk tîne; cih û asta avabûna snapshotê bi transaksiyonên Percolator ên optimîstîk CAS-a atomî (berawirdkirin û danîn) pêk tîne, û herikîna guhertinan ji CDC-ya heman valahiya mifteyan tê.
- `UsageFlushMsg`: parçeyên hesabkirina `Copy` in ku ji aliyê coreyên kar ve bi `hio::chan` tên şandin bo coreyê Infra.

## Dergehên fonksiyonan

Fonksiyona `pg` dikare zincîra bicihkirina SQL-ê ya tam, Tier-2, lêgerîna nivîsar û fonksiyonên parçebandinê çalak bike, û girêdayîbûnên wekî `sql/*`, `anydb_fts` û `anydb_partition` tîne; lê `mariadb`, `oracle` û `valkey` niha tenê deskriptorên xwe yên `EngineModuleSpi` qeyd dikin û staka SQL-ê nayên anîn.

Dema ku tenê motorên ne-PostgreSQL pêwîst bin, ji kerema xwe `--no-default-features --features valkey` (an `mariadb`, `oracle`) bi kar bînin: di vê rewşê de, qata veqetandî tenê mîheng, deskriptorên modulê, pîvanên dema-rijîn û parçeyên hesabkirinê eşkere dike; lê cureyên SQL-ê wekî `AnyDbInstance` û `EmbedSqlSession` nayên kompîlkirin.

## Mîheng

`AnyDbConfig` valahiya mifteyan, hilbijartina coreyan, bîra kar, baştirkirina TiKV 9, kompresyona gRPC, depoya AutoID, TLS, nivîsandina hesabkirinê û cihê vala yê depoya sar dihewîne. Dema `pd_endpoint_li` vala be, klustereke simulasyonê ya determinîstîk a di nav pêvajoyê de tê bikaranîn; dema vala nebe, bi PD-ê tê girêdan, valahiya mifteyan tê şîfrekirin an afirandin, nodeyên depokirinê tên dîtin û klientsa TiKV ya rastîn tê avakirin.

`tls_mode_explicit` ji bo tomarkirina wê ye ka ev moda bi awayê eşkerayî ji aliyê operatorê ve hatiye diyarkirin an na: dema sertîfîka hebe, tenê moda ku hatiye xulasîkirin dibe `allow`, lê `disabled`-a bi awayê eşkerayî hatiye diyarkirin bêguherîn dimîne. `auto_create_keyspace` ji bo kontrolkirina wê ye ku dema valahiya mifteyan tune be, bi awayê xweber were afirandin an na.

Sînordariyên mifteyan:

- `default_org_timeout` tenê wekî şablonê ji bo dema afirandina `CREATE ORG` tê bikaranîn; nirxa standard `0` bê sînordarî ye. Di dema-rijînê de sînoreke hişk a giştî ya demdirêjî tune ye.
- Dema dirêjahiya rûniştinê ji aliyê nirxa herî biçûk a ne-sifir di her asta rêxistin, verdana daneyan, rol û rûniştinê de tê diyarkirin; `SET ... = 0` an nirxên pir mezin nikarin sînordariyên ne-sifir ên astên jorîn biguherînin.
- Nirxên standard ên `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` bi standardê `None` e.

## Mantiqa Pêkanîna Daxuyaniyan

- `SimpleQuery` dikare gelek gotaran dihewîne: `execute_simple` van gotaran li gorî sînorên ku parserê peyda dike yek bi yek bicih tîne, derana her gotarê vedigerîne û li ser têkçûna yekem raweste. Têkçûna di nav transaksiyonek eşkerayî de transaksiyona heyî paşve dixe û dike rewşa `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` di nav transaksiyona heyî de kûrahiya xalên parastinê diparêzin; bikaranîna wan derveyî transaksiyonê `25P01` vedigerîne. `BEGIN ISOLATION LEVEL ...` transaksiyonê bi asta îzolasyona daxwazkirî dest pê dike; deviasyonên nivîsandinê di transaksiyonên serialîzekirî de di dema commitkirinê de bi kontrola predîkatan tên redkirin û `40001` vedigerîne.
- Portalên ku hîn tên çareserkirin di `Execute`-a yekem de hemû rêzan materyalîze û di cacheê de diparêzin; bangên `Execute` yên paşîn tenê li gorî offsetê encamê qut dikin û DML-ê ji nû ve naxebitînin. Kontrola demdirêjî berî girêdanê tê kirin.
- CTE-ya guhertina daneyan pêşî `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` pêk tîne, rêzên vegerandî wekî têkiliya `VALUES` materyalîze dike, paşê gotara sereke pêk tîne; CTE-ya guhertinê ya bê `RETURNING` nayê piştgirîkirin. Di transaksiyona veşartinî de, tevahiya gotarê di heman transaksiyonê de tê commitkirin.
- Cursorên SQL bi `DECLARE ... CURSOR FOR` di nav danûstandinê de tên materyalkirin. `FETCH`/`MOVE` piştgirî didin `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` û `BACKWARD`. `CLOSE` yek cursorê an hemû cursoran digire. Cursorên bê ragirtin dema commit an rollback tên girtin. `WITH HOLD` nirxa `0A000` vedigere.
- Timestampên daxuyanîyê (wek `now()` û `current_timestamp`) di nav hemû rêz û îfadeyên heman daxuyanîyê de yekparçe dimînin.
- DML-ya bê `RETURNING` jî li gorî hejmara rastîn a rêzên bandorkirî `INSERT 0 N`, `UPDATE N` û `DELETE N` çêdike.
- `ON CONFLICT DO UPDATE` tenê bi nirxên rêzên nakok stûnên di beşa `SET` de vediguherîne. Hem stûnên `EXCLUDED` û hem jî yên tabloya hedef dikarin di hesabkirina îfadeyan de beşdar bibin. Dema `anydb.on_conflict_defer_autoid` tê çalak kirin, pêşî nakokiyên kilîta sereke û indeksên yekta tên kontrolkirin, paşê AutoID tê veqetandin. Şikandina nivîsandinê veqetandina dawî ya AutoID vedigere. Di heman fermanê de, dîtina duyemîn li heman hedefa nakokiyê `21000` vedigere. `DO UPDATE`, `DO SELECT` û `MERGE` her yek bi peyamên şaşiyê yên xwezayî yên PostgreSQL re tên.

## Kapasîteyên asta duyemîn

`SessionHandle` berî planerê komek daxuyanîyên berfirehkirî pêk tîne:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` û `SELECT func()` ya bê parametre ji aliyê `anydb_plpgsql` ve tên kompîlkirin û pêkanîn. Hostê heyî tenê herikîna kontrolê, dayîna nirxan, `RAISE` û îfadeyan pêk tîne. SQL-ya di laşê fonksiyonê de veşartî `0A000` vedigere.
- `CREATE TRIGGER`/`DROP TRIGGER` ji bo `anydb_trigger` desenderan tomar dike. Berî û piştî `INSERT`/`UPDATE`/`DELETE`, triggerên asta daxuyanîyê yên `BEFORE`/`AFTER` ji bo her bûyerê carekê tên çalak kirin. Protokolên daxuyanîyên hêsan û berfirehkirî heman rêya triggeran parve dikin. Triggerên asta rêzê û triggerên tabloya derbasbûnê hîn jî ji bo pipeline-a rêzan a pêkanîner hewce ne.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` peldanek `anydb_partition` diafirîne. `partition_for(table, key)` partitiona fizîkî ya lihevhatî vedigere.
- `to_tsvector(...) @@ to_tsquery(...)` rasterast ji aliyê `anydb_fts` ve tê nirxandin. Parametre bi koma asta herî jorîn tên veqetandin; komayên di nav stîrneyan de nayên veqetandin. `LISTEN`/`UNLISTEN`/`NOTIFY` bi rêya tabloya guhdarîkirina danûstandinê ya motorê tên belavkirin. `take_notification_li()` agahdariyan digire û radigihîne. `NOTIFY` tenê dema commit-a danûstandinê tê radigihandin. Dema rollback an şikandina daxuyanîyê, hêmanên li bendê tên avêtin. `rls_visible(table, cmd, ...)` bi `RlsPolicy`/`RlsPlan` dîtinbarbûna rêzan diyar dike.

## Topolojî û girtin

`new()` bi `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` coreyek hilbijêre. Dema `pin_cpu_li` vala nebe, `Placement::PinList` tê bikaranîn. Ger di konteynerekî sînorî de girêdana CPU-yê were redkirin, coreya hilbijartî tê parastin û tomarkirineke hişyariyê ya zelal tê çêkirin.

`run_topology()` bi `hio::run_each` bi rastî `N + 1` têlên girêdayî dest pê dike. Di hundirê her têlê de `pin_verify` tê gazîkirin. Coreya Infra ji hemû coreyên kar `CoreState` berhev dike, xalên wergirtinê yên ji `ChangeWatcher` hatine veqetandin radestî coreyên kar ên têkildar dike, parçeyên hesabkirinê temam dike û xalên ewlehiyê yên GC-yê li ser komeke rastîn pêş dixe. Her coreya kar motorê xwe ava dike û çerxa kar a ji aliyê gazîker ve hatî peşxistin dimeşîne.

Coreya Infra bi awayekî yekdest kanalên CDC-yê yên peldanekê, hevahengkirina GC-yê û hesabkirina darayî bi kar tîne. Di navbera coreyên kar de rewşên bazirganî yên ku dikarin bên nivîsandin nayên parvekirin. `CdcPipeline` guhertinên hatine commitkirin wek ketinên kompakt ên `InvalidationKey` pêşkêş dike. `ChangeWatcher` ketinan li gorî rêza commitkirinê belavî pêvajoyerên bêbandorkirina peldanek, rêxistin, AutoID û partitionan ên coreyên kar dike. Dema ku kuyreya çerxî ya coreyekê karibe, nûvekirin wek agahdariyeke yekcarî ya bêbandorkirina giştî tên yekxistin û piştî vegerandinê tên radestkirin; bêdeng winda nabin. Assembly-ya yek-têl a veşartî û `run_topology` heman xala `ChangeWatcher` parve dikin.

Slot-a singleton nîşaneyeke atomî ya asta pêvajoyê ye. Dema di heman pêvajoyê de nimûneyeke duyemîn tê afirandin, `Error::DuplicateInstance` tê vegerandin. Piştî ku nimûneya yekem tê berdan, ev nîşane jî tê rakirin. `shutdown()` wergirtina peywiran rawestîne û nîşaneyê berde; tu handle mayî namîne.
