# anydb

`anydb` pakêta motora entegre ya anydb e: ew di nav pêvajoyekê de "yek bingeha Infra/CDC/GC + N bingehên karkerên SQL" pêk tîne, rasterast katalog, cihkar û xerîdara TiKV bang dike û pêvajoya kodkirin/vekodkirinê ya PostgreSQL Wire derbas dike.

Ew du cureyên pirsgirêkan çareser dike:

- Sepan an ceribandin hewce ne ku motoreke rastîn a SQL-a pir-org di heman pêvajoyê de bêyî lêçûna torê an protokolê bixebitînin;
- Demona `anydbd` hewceyê substrateke runtime a ji nû ve bikaranînbar e: hilbijartina bingehan, girêdan, belavkirina bêederbûna di navbera bingehan de, berhevkirina hesabkirinê û girtina nerm, hemû li vir navendîkirî ne.

## Destpêka Zû

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // 1 bingeha Infra zêde dike, bi tevahî 3 bingeh
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ji bo her têlekê tenê yek cihê instanceyê heye. Afirandina dubare `Error::DuplicateInstance` vedigerîne; piştî ku instanceya yekem tête avêtin, dikare ji nû ve were afirandin.

## Cureyên Bingehan

- `AnyDbInstance`: xwediyê bingeha Infra û `worker_core_cnt` bingehên karker e; ji hilbijartina bingehan, belavkirina rêzkirî ya bêederbûna CDC, hesabkirinê û rêzên kontrolê berpirsiyar e.
- `SessionHandle`: desthilateke SQL-a entegre ya `!Send` e ku bi reaktora heyî ve girêdayî ye. Gotin bi rêya `anydb_parser -> anydb_plan -> anydb_exec` tên cihkirin; tabloyên virtual ji aliyê `anydb_sysview` ve tên çêkirin û `EXPLAIN` ji aliyê `anydb_gen` ve tê pêşkêşkirin. Ew JOIN-a tabloyên pir, `WHERE`, berhevkirin, fonksiyonên pencereyê, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, tranzaksiyonên eşkere û parametreyên berfirehkirî yên protokolê piştgirî dike.
- `PgOrgAuth`: çareserkirina têketinê û pejirandina girêdanê li gorî `OrgPlane` e; li gorî rêza TLS SNI, parametreya `org`, `user@org` û orga standard rê dike û bi rêya `SYS_CONN_LEASE` sînorên girêdanê di astên org/ango/rol de ferz dike.
- `EmbedSqlSession`: `SqlSessionSpi` pêk tîne, ku dihêle `pg/server` rasterast bi rêya girêdanên PG Wire wê bixebitîne.
- `EmbedReplBackend`: `ReplBackend` ji `pg/repl` pêk tîne; slot û nîşaneyên avê yên snapshotê tranzaksiyonên Percolator ên optimîstîk ji bo berawirdkirin û danîna atomîk bi kar tînin, û herikîna guhertinan ji CDC-a heman keyspacê tê.
- `UsageFlushMsg`: parçeyeke hesabkirinê ya `Copy` e ku ji bingehên karker ve bi rêya `hio::chan` ji bo bingeha Infra tê şandin.

## Dergehên Taybetmendiyan

Taybetmendiya `pg` zincîra tevahî ya pêkanîna SQL, Asta-2, lêgerîna tevahî-tekst û karbidestiyên parçekirinê çalak dike û girêdayîbûnên wekî `sql/*`, `anydb_fts` û `anydb_partition` dikişîne; `mariadb`, `oracle` û `valkey` niha tenê danasînên xwe yên `EngineModuleSpi` tomar dikin, bêyî ku staka SQL bikişînin.

Dema ku tenê enjineke ne-PostgreSQL pêwîst be, `--no-default-features --features valkey` (an `mariadb`, `oracle`) bi kar bînin: wê demê qata hundirîn tenê mîheng, danasînên modulê, pîvanên dema pêkanînê û parçeyên hesabkirinê pêşkêş dike, dema ku cureyên SQL yên wekî `AnyDbInstance` û `EmbedSqlSession` ji berhevkirinê tên derxistin.

## Mîheng

`AnyDbConfig` cihê keyspace, hilbijartina bingehîn, work_mem, sazkirina TiKV 9, kompresyona gRPC, bîra AutoID, TLS, valakirina hesabkirinê û cihgirên ast-a sar vedihewîne. Dema ku `pd_endpoint_li` vala be, komeke taklîdî ya diyarkirî ya di nav pêvajoyê de tê bikaranîn; dema ku vala nebe, ew bi PD ve girêdide, keyspace çareser an diafirîne, depoyan vedîtin û xerîdekî rastîn ê TiKV ava dike.

`tls_mode_explicit` tomar dike ka mod bi awayekî eşkere ji aliyê operator ve hatiye diyarkirin an na: tenê modê xweber-derxistî dema ku belgeyên îmzekirinê hebin tê bilindkirin bo `allow`, lê `disabled`-a eşkere bê guherîn dimîne. `auto_create_keyspace` kontrol dike ka keyspace dema ku tune be were afirandin an na.

Sînordariyên sereke:

- `default_org_timeout` tenê şabloneke di dema afirandinê de ji bo `CREATE ORG` e; nirxa bingehîn `0` tê wê wateyê ku tu sînordariy tune ye. Di dema pêkanînê de tu sînorê hişk ê giştî ji bo dema qutbûnê tune ye.
- Dema qutbûna danûstandinê bi girtina nirxa herî kêm a ne-sifir di navbera astên org, bingeha daneyan, rol û danûstandinê de tê diyarkirin; `SET ... = 0` an nirxeke meztir ji heqî nikare sînorê jorîn ê ne-sifir biguherîne.
- Nirxên bingehîn ên `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` bi awayê bingehîn `None` e.

## Mantiqa Pêkanîna Daxuyaniyan

- `SimpleQuery`-ek dikarin çend daxuyaniyan dihewîne: `execute_simple` wan yek bi yek li ser sînorên ku parserê diyar dike pêk tîne, derana her daxuyaniyê vedigere û li têkçûna yekem raweste. Têkçûneke di nav transekseke eşkere de transekseke heyî paşve dixe û rewşa `Failed` çalak dike. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` kûrahiya savepointan di nav transekseke heyî de diparêzin; bikaranîna wan derveyî transeksekê `25P01` vedigere. `BEGIN ISOLATION LEVEL ...` transeksekê di asta îzolasyonê ya daxwazkirî de dest pê dike; write-skew di transekseke serializable de di dema commitê de bi validasyona predicateyan tê redkirin û `40001` vedigere.
- Portalêke pending di `Execute`-ya pêşîn de hemû rêzan materyalîze û cache dike; bangkirinên `Execute` yên paşîn tenê li gorî offsetê parçe dikin û DML-ê ji nû ve nayê çalakkirin. Timeout berî bindingê tên kontrolkirin.
- CTE-yên guhertina daneyan pêşî `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` pêk tînin, rêzên vegerandî di relasyoneke `VALUES` de materyalîze dikin, paşê daxuyaniya sereke pêk tînin; CTE-yên guhertinê yên bê `RETURNING` nayên piştgirîkirin. Di bin transekseke implicit de, tevahiya daxuyaniyê di heman transeksekê de commit dibe.
- Cursorên SQL-ê di nav transeksekê de bi `DECLARE ... CURSOR FOR` materyalîze tên kirin. `FETCH`/`MOVE` `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` û `BACKWARD` piştgirî dikin. `CLOSE` cursorêkê yekane an hemû cursoran digire. Cursorên ne-held di dema commit an rollbackê de tên girtin. `WITH HOLD` `0A000` vedigere.
- Timestampên daxuyaniyê wekî `now()` û `current_timestamp` di nav hemû rêz û expressionên heman daxuyaniyê de yekreng dimînin.
- DML-ya bê `RETURNING` hîn jî li gorî hejmara rastîn a rêzên bandorkirî `INSERT 0 N`, `UPDATE N` û `DELETE N` çêdike.
- `ON CONFLICT DO UPDATE` tenê stûnên `SET` ji rêza nakokker derbas dike. Hem stûnên `EXCLUDED` hem jî yên tabloya hedef dikarin di expressionan de beşdar bibin. Dema `anydb.on_conflict_defer_autoid` çalak be, nakokiyên primary-key û unique-index pêşî tên tespîtkirin berî ku AutoID were diyarkirin. Têkçûneke nivîsandinê dawîn tayînkirina AutoID-ê paşve dixe. Dîtinên duyemîn li heman hedefa nakokiyê di heman fermanê de `21000` vedigere. `DO UPDATE`, `DO SELECT` û `MERGE` her yek peyama xeletiyê ya PostgreSQL-native ya xwe digire.

## Kapasîteyên Tier-2

`SessionHandle` berî plannerê komeke daxuyaniyên extensionê pêk tîne:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL`, û `SELECT func()` bê parametre ji hêla `anydb_plpgsql` ve tê berhevkirin û sepandin. Xozêr êdî tenê axeza biryarê, veavakirin, `RAISE` û îfadeyan diyar dike. SQL a di laşê fonksiyonê de `0A000` vedigere.
- `CREATE TRIGGER`/`DROP TRIGGER` nîşanderan ji bo `anydb_trigger` tînin kaydê. Berî û piştî `INSERT`/`UPDATE`/`DELETE`, tetîkên asta gotinê yên `BEFORE`/`AFTER` carek li ser bûyerê fêr dibin. Protokolên guftûgotina sade û fireh heman rêya tetîkê parve dikin. Tetîkên asta rêzê û tabloyên guherînê hîn jî pêdiviya wan bi holana rêza xwezêrê ye.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` pûçeke `anydb_partition` diafirîne. `partition_for(table, key)` beşa fîzîkî ya hevwate vedigere.
- `to_tsvector(...) @@ to_tsquery(...)` bi rasterast ji hêla `anydb_fts` ve tê nirxandin. Parametreyan li ser virgulên asta jorîn parçeyî dikin. Virgulên di nav mînakên nivîsê de nayên parçeyîkirin. `LISTEN`/`UNLISTEN`/`NOTIFY` bi tabloya guhdarîkirina seyşonê ya motorê tên birîndarîn. `take_notification_li()` agahdariyan derdixe û belav dike. `NOTIFY` tenê dema ku guherîn bê temamkirin tê belavkirin. Xalên çaverêkirî dema vegerandina zûrê an jî kenasîna gotinê tên avêtin. `rls_visible(table, cmd, ...)` dîtina rêzan bi bikaranîna `RlsPolicy`/`RlsPlan` diyar dike.

## Topoloji û rawestandin

`new()` bi `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` ve nexweyekê hilbijêre. Dema ku `pin_cpu_li` ne valî be, `Placement::PinList` tê bikaranîn. Heke girandina CPU di qutiya sînordar de were redîn, nexweyê hilbijartî tên parastin û agahdariyeke têrî ya zelal tê kaydkirin.

`run_topology()` bi `hio::run_each` ve helanên girêdayî yên `N + 1` rastîn destpêk dike. Her helanek bi navxweyî `pin_verify` dixwîne. Nexweya Infra `CoreState` ji hemû nexweyên xebatkarê kom dike, xalwên wergirtinê yên ji `ChangeWatcher` veqetandî dide nexweyên xebatkarê guncav, parçeyên hesabkirinê qonçim dike, û xalên ewlehiya GC li ser klastera rastîn pêşvedî dike. Her nexweya xebatkarê motorê xwe diafirîne û dangeyê karê ji hêla bixwîner ve hatî peyda kirin dike.

Navenda Infra bi serûçavî xwediyê pipeline-a CDC ya kataloga rêzkirî, hevahengkirina GC û temamkirina hesabkirinê ye. Navendên karker rewşa bazirganî ya dinîsbar parve nakin. `CdcPipeline` guhertinên pejirandî vediguherîne ketên kompakt ên `InvalidationKey`. `ChangeWatcher` wan bi rêza komkirinê dişîne destendamên betalkirina kataloga, organîzasyona, AutoID û parçeyên her navenda karker. Dema ku kuyriya zengilê ya navenda karker tijî be, nûvekirin tên yekxistina di yek betalkirina tijî de û piştî vegerînê tên şandin, bêyî windabûna bêdeng. Montaja yek-riyê ya hundirvekirî û `run_topology` heman xalên dawî yên `ChangeWatcher` parve dikin.

Slot-a singleton alayekî atomîk ê asta pêvajoyê ye. Nimûneyeke duyemîn di heman pêvajoyê de `Error::DuplicateInstance` vedigere. Alayê piştî ku nimûneya yekem were valakirin tê berdan. `shutdown()` wergirtina kar rawestîne û alayê beride. Tu desthilatên mayî nayên çêkirin.
