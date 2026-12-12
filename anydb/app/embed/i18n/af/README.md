# anydb

anydb is die ingebedde enjin-crate van anydb: binne die proses word “een Infra/CDC/GC-kern + N SQL-werkkerns” saamgestel; die katalogus, uitvoerder en TiKV-kliënt word direk aangeroep en PostgreSQL Wire-enkodering/-dekodering word oorgeslaan.

Dit los twee soorte probleme op:

- Toepassings of toetse moet ’n werklike multi-huurder-SQL-enjin in dieselfde proses laat loop, sonder om netwerk- en protokoloorhoof in te voer;
- Die agtergrondproses `anydbd` benodig ’n herbruikbare runtime-grondslag: kernkeuse, binding, kernoorkoepelende ongeldigmaking-uitsending, verbruikversameling en grasieuse afsluiting is alles hier gekonsentreer.

## Vinnige begin

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Voeg nog 1 Infra-kern by, altesaam 3 kerns
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` het slegs een instansiesplek in die huidige draad. Herhaalde skepping gee `Error::DuplicateInstance` terug; nadat die eerste instansie ontslaan is, kan ’n nuwe een geskep word.

## Kerntipes

- `AnyDbInstance`: besit die Infra-kern en `worker_core_cnt` werkkerns; verantwoordelik vir kernkeuse, geordende CDC-ongeldigmaking-uitsending, verbruik en beheertouye.
- `SessionHandle`: ’n `!Send` ingebedde SQL-handvatsel wat aan die huidige reactor gebind is. Stellings word via `anydb_parser -> anydb_plan -> anydb_exec` uitgevoer, virtuele tabelle deur `anydb_sysview` saamgestel, en `EXPLAIN` deur `anydb_gen` gerender; ondersteun multi-tabel JOIN, `WHERE`, aggregasie, vensterfunksies, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplisiete transaksies en uitgebreide protokolparameters.
- `PgTenantAuth`: aanmeldingontleding en verbindingstoelating gebaseer op `TenantPlane`, roeteer volgens die volgorde TLS SNI, `tenant`-parameter, `user@tenant`, verstek-huurder, en handhaaf verbindingslimiete op die drie vlakke huurder/databasis/rol via `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementeer `SqlSessionSpi`, sodat `pg/server` dit direk op ’n PG Wire-verbinding kan aandryf.
- `EmbedReplBackend`: implementeer `ReplBackend` van `pg/repl`; gleuf- en snapshot-watermerke word via optimistiese Percolator-transaksies as atoom compare-and-put gedoen, en die veranderingstroom kom van CDC in dieselfde keyspace.
- `UsageFlushMsg`: `Copy`-verbruiksnit, gestuur via `hio::chan` van die werkkern na die Infra-kern.

## Kenmerkbeheer

`pg`-kenmerk aktiveer die volledige SQL-uitvoeringsketting, Tier-2, volteksoek en partisionering, en trek afhanklikhede soos `sql/*`, `anydb_fts`, `anydb_partition` in; `mariadb`, `oracle`, `valkey` registreer tans slegs hul eie `EngineModuleSpi`-beskrywers en bring nie die SQL-stapel in nie.

Wanneer slegs ’n nie-PostgreSQL-enjin nodig is, kan `--no-default-features --features valkey` (of `mariadb`, `oracle`) gebruik word: die ingebedde laag stel slegs konfigurasie, modulebeskrywings, runtime-maatstawwe en verbruiksnitte bloot; SQL-tipes soos `AnyDbInstance`, `EmbedSqlSession` neem nie aan kompilering deel nie.

## Konfigurasie

`AnyDbConfig` dek keyspace, kernkeuse, work_mem, TiKV 9-afstemming, gRPC-kompressie, AutoID-kas, TLS, verbruikuitflits en koue-laag-plekhouer. Wanneer `pd_endpoint_li` leeg is, word ’n deterministiese mock-groepering binne die proses gebruik; wanneer dit nie leeg is nie, word daar aan PD gekoppel, die keyspace ontleed of geskep, stores ontdek en ’n werklike TiKV-kliënt opgerig.

`tls_mode_explicit` teken aan of die modus uitdruklik deur die operateur gegee is: slegs afgeleide modusse word na `allow` bevorder wanneer die sertifikate volledig is; uitdruklike `disabled` bly onveranderd. `auto_create_keyspace` beheer of ’n keyspace geskep word wanneer dit ontbreek.

Kernbeperkings:

- `default_tenant_timeout` is slegs ’n skeppingstydsjabloon vir `CREATE TENANT`; die verstek `0` beteken onbeperk; daar is tydens looptyd geen globale harde boonste tydlimiet nie.
- Sessie-tydlimiete word op die vier vlakke huurder, databasis, rol en sessie as die kleinste nie-nul waarde geneem; `SET ... = 0` of ’n buitensporig groot waarde kan nie die nie-nul boonste limiet van ’n hoër vlak deurbreek nie.
- `autoid` is by verstek `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` is by verstek `None`.

## Semantiek van stellinguitvoering

- Een `SimpleQuery` kan verskeie stellings bevat: `execute_simple` voer hulle een vir een uit volgens die stellinggrense wat die ontleder gee, gee die uitset van elke stelling terug en stop by die eerste mislukking. ’n Mislukking in ’n eksplisiete transaksie rol die huidige transaksie terug en gaan in die `Failed`-toestand in. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` handhaaf die stoorpuntdiepte in die huidige transaksie; gebruik buite die transaksie gee `25P01` terug; `BEGIN ISOLATION LEVEL ...` begin ’n transaksie volgens die versoekte isolasievlak; skryfvertekening in serialiseerbare transaksies word by vaslegging deur predikaatvalidring verwerp en gee `40001` terug.
- ’n Hangende Portal materialiseer alle rye en kas dit by die eerste `Execute`; daaropvolgende `Execute` sny slegs volgens offset en herhaal nie DML nie. Tydlimiete word voor binding nagegaan.
- Data-wysigende CTE’s voer eers `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` uit, materialiseer die teruggegewe rye as ’n `VALUES`-relasie en voer daarna die hoofdstelling uit; wysigende CTE’s sonder `RETURNING` word nie ondersteun nie. Onder ’n implisiete transaksie word die hele stelling in dieselfde transaksie vasgelê.
- SQL-kurser word binne 'n transaksie gematerialiseer deur `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` ondersteun `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` en `BACKWARD`, en `CLOSE` sluit een of alle kurser; nie-aangehoue kurser word tydens commit of rollback gesluit, en `WITH HOLD` gee `0A000` terug.
- Die aanwysingstyd soos `now()` en `current_timestamp` bly konsekwent oor alle rye en uitdrukkings binne dieselfde aanwysing.
- DML sonder `RETURNING` genereer steeds `INSERT 0 N`, `UPDATE N` en `DELETE N` volgens die werklike aantal geraakte rye.
- `ON CONFLICT DO UPDATE` begin by die botsende ry en oorskry slegs die `SET`-kolomme; `EXCLUDED` en die teikentabel se kolomme kan albei aan die uitdrukking deelneem. Wanneer `anydb.on_conflict_defer_autoid` aangeskakel is, word eers botsings met primêre sleutels en unieke indekse opgespoor, waarna AutoID toegeken word; as die skryf misluk, word die laaste toekenning teruggerol. As dieselfde botsingstarget binne dieselfde opdrag 'n tweede keer getref word, word `21000` teruggegee; `DO UPDATE`, `DO SELECT` en `MERGE` dra elk hul oorspronklike PostgreSQL-aanwysing.

## Tier-2-vermoëns

`SessionHandle` verwerk 'n reeks uitgebreide aanwysings voor die plannemaker:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` en `SELECT func()` sonder parameters word deur `anydb_plpgsql` gekompileer en uitgevoer. Die huidige gasheer voer slegs beheervloei, toewysings, `RAISE` en uitdrukkings uit; ingebedde SQL binne 'n funksieliggaam gee `0A000` terug.
- `CREATE TRIGGER`/`DROP TRIGGER` registreer beskrywers vir `anydb_trigger`; voor en na `INSERT`/`UPDATE`/`DELETE` word 'n enkele `BEFORE`- of `AFTER`-aanwyser op aanwysingsvlak volgens die gebeurtenis geaktiveer. Eenvoudige navrae en die uitgebreide navraeprotokol volg dieselfde aanwyserpad, terwyl ryvlak- en oorgangstabelaanwysers steeds die uitvoerder se ry-pipeline benodig.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` skep 'n `anydb_partition`-gids, en `partition_for(table, key)` gee die getrefde fisieke partisie terug.
- `to_tsvector(...) @@ to_tsquery(...)` word direk deur `anydb_fts` geëvalueer; parameters word volgens die komma's op die hoogste vlak verdeel, maar komma's binne stringe word nie afsonderlik behandel nie. `LISTEN`/`UNLISTEN`/`NOTIFY` word deur die sessie-luistertabel binne die enjin versprei, en `take_notification_li()` haal en lewer die kennisgewings uit. `NOTIFY` word slegs tydens transaksiecommit afgelewer; tydens rollback of wanneer 'n aanwysing misluk, word voorlopige items weggegooi. `rls_visible(table, cmd, ...)` bepaal rysigbaarheid met `RlsPolicy`/`RlsPlan`.

## Topologie en afsluiting

`new()` kies 'n kern deur `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; as `pin_cpu_li` nie leeg is nie, word `Placement::PinList` gebruik. Wanneer 'n beperkte houder CPU-binding weier, bly die gekose kern behoue en word een duidelike waarskuwing aangeteken.

`run_topology()` gebruik `hio::run_each` om werklike `N + 1` gebonde draade te begin: binne elke draad word `pin_verify` aangeroep; die Infra-kern versamel die `CoreState` van elke werkkern, gee die ontvangsendpunte wat deur `ChangeWatcher` afgesonder is aan die toepaslike werkkern, druk die faktuurskyfies saam en vorder veiligheidskennisgewings vir GC in die werklike kluster vorentoe. Elke werkkern stig sy eie enjin en voer die werkslus uit wat deur die oproeper verskaf word.

Die Infra-kern beheer eksklusief die geordende katalogus-CDC-pipeline, GC-koördinering en faktuursamevoeging; werkkerns deel nie skryfbare diensstatus nie. `CdcPipeline` projekteer bevestigde veranderings as kompakte `InvalidationKey`, en `ChangeWatcher` lewer dit volgens commit-volgorde aan die katalogus-, tenant-, AutoID- en partisie-ongeldigheidsverwerkers van elke werkkern. Wanneer die werkkerns se ringkoele vol is, word hulle saamgevoeg tot een volledige ongeldigheidsuitstoot en ná herstel weer afgelewer, sonder om pakkette stilweg te verloor. Die ingeboude enkeldraad-opstelling en `run_topology` gebruik dieselfde `ChangeWatcher`-endpunte.

'n Enkelfoorkiesplek is 'n atemiese merker op prosesvlak: 'n tweede instansie binne dieselfde proses gee `Error::DuplicateInstance` terug, en die merker word vrygestel nadat die eerste instansie ontmantel is. `shutdown()` staak die ontvangs van werk en stel dié merker vry; geen oorblywende handvatsels word agtergelaat nie.
