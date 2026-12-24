# anydb

`anydb` is die ingeboude enjin-crate van anydb: dit stel binne-in die proses "een Infra/CDC/GC-kern + N SQL-werkkerns" saam, roep die katalogus, uitvoerder en TiKV-kliënt direk aan en omseil die PostgreSQL Wire-kodering/-ontkodering.

Dit hanteer twee kategorieë probleme:

- Toepassings of toetse benodig om ’n werklike multi-tenant SQL-enjin binne dieselfde proses uit te voer, sonder om netwerk- of protokoloorhead te dra;
- Die `anydbd`-wagproses benodig ’n herbruikbare tydraakbasis: kernkeuse, binding, kernoorskrydende mislukkingseindkennisgewings, koste-aggregering en ordelike afsluiting word altesaam hier gekonsentreer.

## Vinnige begin

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Voeg 1 Infra-kern by, altesaam 3 kerne
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` het per draad slegs een instansiesgleuf. Herhaalde skepping lewer `Error::DuplicateInstance` terug; die eerste instansie moet eers vrygestel word voordat dit weer

## Kerntipes

- `AnyDbInstance`: beskik oor die Infra-kern en `worker_core_cnt` werkkerns; verantwoordelik vir kernkeuse, geordelde CDC-uitvalbreeddings, fakturering en beheertogte.
- `SessionHandle`: 'n `!Send`-ingeboude SQL-handvat wat aan die huidige Reaktor gekoppel is. Stellings word deur `anydb_parser -> anydb_plan -> anydb_exec` uitgevoer; virtuele tabelle word deur `anydb_sysview` saamgestel, en `EXPLAIN` word deur `anydb_gen` gerender. Ondersteun JOIN's oor verskeie tabelle, `WHERE`, aggregasie, vensterfunksies, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplisiete transaksies en uitgebreide protokolparameters.
- `PgOrgAuth`: Aanmeldingsontleding en verbindings-toelating gebaseer op `OrgPlane`; roetering volgens die volgorde TLS SNI, `org`-parameter, `user@org`, verstek-huurder, met afdwinging van verbindingsbeperkings op huurder-/databasis-/rolvlak deur `SYS_CONN_LEASE`.
- `EmbedSqlSession`: Implementeer `SqlSessionSpi` sodat `pg/server` direk deur 'n PG Wire-verbinding aangedryf kan word.
- `EmbedReplBackend`: Implementeer `ReplBackend` in `pg/repl`; slotte en snapshotwatermerke gebruik optimistiese Percolator-transaksies om atoom-vergelyk-en-stel (CAS) te implementeer; die veranderingsstroom stam uit CDC binne dieselfde sleutelruimte.
- `UsageFlushMsg`: 'n `Copy`-faktureringskyfie wat deur werkkerns via `hio::chan` na die Infra-kern gestuur word.

## Funksieskakelaars

Die `pg`-funksie kan die volledige SQL-uitvoeringsketting, Tier-2, volteksoek en partisionering aktiveer en bring afhanklikhede soos `sql/*`, `anydb_fts` en `anydb_partition` in; `mariadb`, `oracle` en `valkey` registreer tans slegs hul onderskeie `EngineModuleSpi`-beskrywers en bring nie die SQL-stapel in nie.

Wanneer slegs nie-PostgreSQL-enjins benodig word, gebruik `--no-default-features --features valkey` (of `mariadb`, `oracle`): die ingeboude laai bloot slegs konfigurasie, modulbeskrywers, uitvoeringstye-metre en faktureringskyfies, terwyl SQL-tipes soos `AnyDbInstance` en `EmbedSqlSession` nie gekompileer word nie.

## Konfigurasie

`AnyDbConfig` dek sleutelruimte, kernkeuse, werksgeheue, TiKV 9-afstemming, gRPC-kompressie, AutoID-kas, TLS, fakturering-spoeling en koue-bergingsaanwysers. Wanneer `pd_endpoint_li` leeg is, word 'n deterministiese kluster binne die proses nageboots; wanneer dit nie leeg is nie, word PD gekoppel, die sleutelruimte ontleed of geskep, bergingsknoppies ontdek en 'n werklike TiKV-kliënt opgerig.

`tls_mode_explicit` word gebruik om aan te teken of hierdie modus eksplisiet deur die bediener gespesifiseer is: wanneer sertifikate beskikbaar is, word slegs die afgeleide modus na `allow` opgegradeer, terwyl die eksplisiet gespesifiseerde `disabled` ongewysig bly. `auto_create_keyspace` beheer of 'n sleutelruimte outomaties geskep word wanneer dit ontbreek.

Sleutelbeperkings:

- `default_org_timeout` dien slegs as 'n sjabloon by die skepping deur `CREATE ORG`; die verstekwaarde `0` beteken geen beperking nie. Tydens uitvoering bestaan geen globale harde boorgrens vir tydperke nie.
- Die sessie-tydperk word bepaal deur die kleinste nie-nulwaarde op die organisasie-, databasis-, rol- en sessieniveaus; `SET ... = 0` of 'n buitensporig groot waarde kan nie 'n nie-nulboorgrens op 'n hoër vlak oorskryf nie.
- `autoid`-verstekwaardes: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` is verstek `None`.

## Stelling-uitvoeringsemantika

- `SimpleQuery` kan meer as een stelling bevat: `execute_simple` voer hierdie stellings een vir een uit volgens die grense wat deur die ontleder verskaf word, gee die uitvoer van elke stelling terug en stop by die eerste mislukking. 'n Mislukking binne 'n eksplisiete transaksie rol die huidige transaksie terug en bring die status na `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` handhaaf die bewaarplek-diepte binne die huidige transaksie; gebruik daarvan buite 'n transaksie lewer `25P01` terug. `BEGIN ISOLATION LEVEL ...` begin 'n transaksie op die versoekte isolasieniveau; skryfafwykings in serialiseerbare transaksies word by vastestelling deur predikaatvalidering geweier en lewer `40001` terug.
- Uitstaande portale word by die eerste `Execute` gematerialiseer en alle rye in kas gestoor; daaropvolgende `Execute`-aanroepe sny die resultaat slegs volgens die verskuifingswaarde en speel DML nie weer af nie. Tydperke word voor binding nagegaan.
- CTE's wat data wysig, voer eers `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` uit en materialiseer die teruggegee rye as 'n `VALUES`-relasie, waarna die hoofstelling uitgevoer word; wysigende CTE's sonder `RETURNING` word nie ondersteun nie. Binne 'n implisiete transaksie word die hele stelling in dieselfde transaksie vasgestel.
- SQL-kursors word binne ’n transaksie gematerialiseer deur `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` ondersteun `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` en `BACKWARD`. `CLOSE` sluit ’n enkele kursor of alle kursors. Kursors wat nie gehou word nie, word by commit of rollback gesluit. `WITH HOLD` gee `0A000` terug.
- Uitspraaktydstempels (soos `now()` en `current_timestamp`) bly konsekwent oor alle rye en uitdrukkings binne dieselfde uitspraak.
- DML sonder `RETURNING` genereer steeds `INSERT 0 N`, `UPDATE N` en `DELETE N` volgens die werklike aantal geraakte rye.
- `ON CONFLICT DO UPDATE` oorskry slegs die kolomme in die `SET`-klausule met die waardes van die botsende ry. Sowel `EXCLUDED` as die kolomme van die teikentabel kan aan uitdrukkingsberekening deelneem. Wanneer `anydb.on_conflict_defer_autoid` ingeskakel is, word botsings met primêre sleutels en unieke indekse eers ondersoek voordat AutoID toegeken word. ’n Skryfverspaling roep die mees onlangse AutoID-toekenning terug. ’n Tweede tref op dieselfde botsingsteiken binne dieselfde opdrag gee `21000` terug. `DO UPDATE`, `DO SELECT` en `MERGE` dra elk PostgreSQL se oorspronklike foutboodskappe.

## Sekondêre vermoëns

`SessionHandle` verwerk ’n reeks uitgebreide uitsprake voor die beplanner:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` en parameterlose `SELECT func()` word deur `anydb_plpgsql` gekompileer en uitgevoer. Die huidige gasheer voer slegs beheervloei, toekenning, `RAISE` en uitdrukkings uit. SQL wat in die funksielichaam ingebed is, gee `0A000` terug.
- `CREATE TRIGGER`/`DROP TRIGGER` registreer beskrywers vir `anydb_trigger`. Voor en ná `INSERT`/`UPDATE`/`DELETE` word uitspraakvlak-`BEFORE`/`AFTER`-aanvallers een keer per gebeurtenis geaktiveer. Die eenvoudige navraagprotokol en die uitgebreide navraagprotokol deel dieselfde aanvallerspad. Ryvlak- en oorgangstabelaanvallers vereis steeds die uitvoerder se ry-pipeliningondersteuning.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` skep ’n `anydb_partition`-gids. `partition_for(table, key)` gee die ooreenstemmende fisieke partisie terug.
- `to_tsvector(...) @@ to_tsquery(...)` word direk deur `anydb_fts` geëvalueer. Die parameters word volgens komma’s op die boonste vlak geskei; komma’s binne stringe word nie as skeiers behandel nie. `LISTEN`/`UNLISTEN`/`NOTIFY` word deur die enjin se sessie-luistertabel versprei. `take_notification_li()` haal kennisgewings op en lewer hulle af. `NOTIFY` word slegs tydens transaksiecommit afgelewer. Uitgestelde items word by rollback of uitspraakverspaling weggegooi. `rls_visible(table, cmd, ...)` bepaal ry-sigbaarheid met behulp van `RlsPolicy`/`RlsPlan`.

## Topologie en sluiting

`new()` kies ’n kern deur `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` te gebruik. Wanneer `pin_cpu_li` nie leeg is nie, word `Placement::PinList` gebruik. Indien CPU-binding in ’n beperkte houer geweier word, bly die gekose kern behou en word ’n duidelike waarskuwing aan die logboek toegevoeg.

`run_topology()` gebruik `hio::run_each` om die werklike `N + 1` gebonde draade te begin. Binne elke draad word `pin_verify` aangeroep. Die Infra-kern versamel `CoreState` van alle werkkerns, lewer die ontvangeindpunte wat deur `ChangeWatcher` afgesonder is aan die toepaslike werkkerns, voltooi die faktureringsskyfies en vorder die GC-veiligheidspunte op die werklike kluster voort. Elke werkkern bou sy eie enjin en voer die werkslus uit wat deur die oproeper verskaf word.

Die Infra-kern beheer eksklusief die geordende gids-CDC-pyplyn, GC-koördinering en faktureringsafrekening. Werkkerns deel nie skryfbare besigheidsstatusse nie. `CdcPipeline` projekteer bevestigde veranderings as kompakte `InvalidationKey`-inskrywings. `ChangeWatcher` versprei die inskrywings volgens commit-volgorde na die gids-, organisasie-, AutoID- en partisie-ongeldigheidsverwerkers van elke werkkern. Wanneer ’n werkkern se ringkoeël vol raak, word opdaterings saamgevoeg tot een volledige ongeldigheidskennisgewing en ná herstel afgelewer, sonder dat hulle stilweg verlore gaan. Die ingeboude enkeldraad-assembly deel dieselfde `ChangeWatcher`-eindpunt met `run_topology`.

’n Enkelvoudige sleuf dien as ’n prosesvlak-atoomvlag. Indien ’n tweede instansie binne dieselfde proses geskep word, word `Error::DuplicateInstance` teruggegee. Nadat die eerste instansie vrygestel is, word die vlag ook opgehef. `shutdown()` stop die ontvangs van take en stel die vlag vry, sonder om enige oorblywende handvatsels agter te laat.
