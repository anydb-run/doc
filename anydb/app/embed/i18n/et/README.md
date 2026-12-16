# anydb

`anydb` on anydb sisseehitatud mootori kast: see koostab protsessis "ühe Infra/CDC/GC tuuma + N SQL-töötuuma", pöördudes otse kataloogi, täituri ja TiKV kliendi poole ning vältides PostgreSQL Wire kodeerimist ja dekodeerimist.

See lahendab kahe liigi probleeme:

- Rakendused või testid vajavad tõelise mitmeorganisatsiooni SQL-mootori käitamist samas protsessis, ilma võrgu- või protokoli lisakoormuseta;
- `anydbd` demon vajab taaskasutatavat käitaja keskkonda: tuumade valik, sidumine, tuumadevaheliste kehtetuks muutumiste levitamine, arveandmise koondamine ja korrektne lõpetamine on kõik siin tsentraliseeritud.

## Kiire alustamine

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // lisab 1 Infra tuuma, kokku 3 tuuma
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` omab lõime kohta ühe instantsisloti. Korduv loomine tagastab `Error::DuplicateInstance`; instantsi saab uuesti luua pärast esimese eemaldamist.

## Tuumatüübid

- `AnyDbInstance`: omab Infra tuuma ja `worker_core_cnt` töötajatuumi; vastutab tuumade valiku, järjestatud CDC kehtetuks muutmise levitamise, arveandmise ja juhtimiskäike eest.
- `SessionHandle`: `!Send` sisseehitatud SQL-ots, mis on seotud praeguse reaktoriga. Laused täidetakse teel `anydb_parser -> anydb_plan -> anydb_exec`; virtuaaltabelid sünteesib `anydb_sysview` ja `EXPLAIN` genereerib `anydb_gen`. Toetab mitme tabeli JOIN, `WHERE`, agregatsiooni, aknafunktsioone, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, ekspliitsseid transaktsioone ja laiendatud protokolliparameetreid.
- `PgOrgAuth`: sisselogimise lahendamine ja ühenduste vastuvõtmine `OrgPlane` põhjal, suunamine järjekorras TLS SNI, `org` parameeter, `user@org` ja vaikimisi organisatsioon, ning ühenduste piirangute kehtestamine organisatsiooni/andmebaasi/rolli tasandil `SYS_CONN_LEASE` kaudu.
- `EmbedSqlSession`: rakendab `SqlSessionSpi`-t, võimaldades `pg/server`-il seda otse PG Wire ühendustel juhtida.
- `EmbedReplBackend`: rakendab `ReplBackend`-i moduulist `pg/repl`; slotid ja pildi veebimärgid kasutavad optimistlikke Percolator transaktsioone aatoomseks võrdlemiseks ja kirjutamiseks, kus muutusvoog pärineb sama võtmepiirkonna CDC-st.
- `UsageFlushMsg`: `Copy` arveandmisviil, mida saadetakse töötajatuumadest Infra tuumale `hio::chan` kaudu.

## Funktsiooniväravad

`pg` funktsioon lubab täieliku SQL-i täitmisketi, 2. taseme, täistekstotsingu ja partitsioneerimisvõimalused, kaasates sõltuvused nagu `sql/*`, `anydb_fts` ja `anydb_partition`; `mariadb`, `oracle` ja `valkey` registreerivad praegu ainult oma vastavad `EngineModuleSpi` kirjeldused, ilma SQL-i kuhja kaasamata.

Kui on vaja ainult mitte-PostgreSQL'i mootorit, kasutage `--no-default-features --features valkey` (või `mariadb`, `oracle`): sisemine kiht pakub sel juhul ainult konfiguratsiooni, moodulikirjeldusi, käitusaja mõõdikuid ja arveldusviilud, samal ajal kui SQL-i tüübid nagu `AnyDbInstance` ja `EmbedSqlSession` jäetakse kompileerimisest välja.

## Konfiguratsioon

`AnyDbConfig` hõlmab võtmepinda, tuuma valikut, work_mem, TiKV 9 häälestust, gRPC-kompressiooni, AutoID vahemälu, TLS, arvelduse tühjendamist ja külmtaseme hoidlaid. Kui `pd_endpoint_li` on tühi, kasutatakse protsessisisest deterministlikku imiteerimisklasterit; kui see pole tühi, ühendatakse PD-ga, lahendatakse või luuakse võtmepind, tuvastatakse salvestid ja loodetakse reaalne TiKV klient.

`tls_mode_explicit` salvestab, kas režiim määrati operaatori poolt selgesõnaliselt: ainult tuletatud režiim tõstetakse `allow` tasemele, kui sertifikaadid on saadaval, samas kui selgesõnaline `disabled` jääb muutmata. `auto_create_keyspace` määrab, kas võtmepind luuakse, kui see puudub.

Võtmetähtsusega piirangud:

- `default_org_timeout` on ainult loomiseaegne mall käsu `CREATE ORG` jaoks; vaikimisi väärtus `0` tähendab, et piirangut pole. Käitusajal pole globaalset rangeid ajapiirangut.
- Istungi aegumisaeg määratakse, võttes nullist erineva minimaalse väärtuse organisatsiooni, andmebaasi, rolli ja istungi tasemete seast; `SET ... = 0` või liiga suur väärtus ei saa ümber kirjutada nullist erinevat kõrgema taseme piirangut.
- `autoid` vaikimisi väärtused: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` vaikimisi väärtus on `None`.

## Lausetäitmise semantika

- `SimpleQuery` võib sisaldada mitut lauset: `execute_simple` täidab neid ükshaaval parseri määratud piiridel, tagastab iga lause väljundi ja peatub esimese tõrke korral. Eksplitsiitsetes transaktsioonides esinev tõrke tagastab praeguse transaktsiooni ja toob süsteemi `Failed` olekusse. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` hoiavad salvestuspunkti sügavust praeguses transaktsioonis; neid kasutades väljaspool transaktsiooni tagastatakse `25P01`. `BEGIN ISOLATION LEVEL ...` alustab transaktsiooni soovitud isoleerimistasemel; serialiseeritavates transaktsioonides kirjutamise-skewe lükatakse tagasi kinnitamise ajal predikaadi valideerimise teel ning tagastatakse `40001`.
- Ootel oleval Portalil realiseeritakse ja kellebatakse kõik read esimesel `Execute` korral; järgnevad `Execute` kõned lõikavad ainult nihke järgi ega korrata DML-i. Aegumised kontrollitakse sidumise eel.
- Andmeid muudvad CTE-d täidavad esmalt `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, realiseerivad tagastatud read `VALUES` relatsiooniks ja seejärel täidavad põhilauset; muudvad CTE-d ilma `RETURNING`-ta ei ole toetatud. Implitsiitsete transaktsioonide korral kinnitatakse kogu lause sama transaktsiooni sees.
- SQL kursorid realiseeritakse transaktsiooni sees `DECLARE ... CURSOR FOR` kaudu. `FETCH`/`MOVE` toetavad `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` ja `BACKWARD`. `CLOSE` sulgeb ühe kursori või kõik kursorid. Mittehoitavad kursorid sulguvad kinnitamisel või tagasivõtmisel. `WITH HOLD` tagastab `0A000`.
- Lause ajatemplid nagu `now()` ja `current_timestamp` jäävad samas lauses kõigi ridade ja avaldiste suhtes järjepidevaks.
- DML ilma `RETURNING`-ta genereerib siiski `INSERT 0 N`, `UPDATE N` ja `DELETE N` tegeliku mõjutatud ridade arvu põhjal.
- `ON CONFLICT DO UPDATE` kirjutab üle ainult `SET` veerud konfliktsest readest. Nii `EXCLUDED` kui ka sihttabeli veerud võivad osaleda avaldistes. Kui `anydb.on_conflict_defer_autoid` on lubatud, tuvastatakse esmalt põhivõtme ja unikaalindeksi konfliktid enne AutoID määramist. Kirjutamise tõrke korral võetakse tagasi viimane AutoID määramine. Teine tabamine sama konflikti sihtmärgil sama käsu sees tagastab `21000`. `DO UPDATE`, `DO SELECT` ja `MERGE` kannavad igaüks oma PostgreSQLi natiivse tõrketeadet.

## 2. taseme võimekused

`SessionHandle` töötleb laienduslausetekomplekti enne planeerijat:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ja parameetriteta `SELECT func()` kompileeritakse ja täidetakse `anydb_plpgsql` poolt. Praegune võõrustaja täidab ainult juhtimisvoolu, omistusi, `RAISE`-i ja väljendeid. Funktsiooni kehasse sissepoletatud SQL tagastab `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registreerib `anydb_trigger` jaoks deskriptorid. Enne ja pärast `INSERT`/`UPDATE`/`DELETE` käivituvad lausetaseme `BEFORE`/`AFTER` käivitajad üks kord sündmuse kohta. Liht- ja laiendatud päringuprotokollid kasutavad sama käivitajateed. Ridade taseme ja üleminekutabeli käivitajad nõuavad endiselt täitja ridade torujuhet.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` loob `anydb_partition` kataloogi. `partition_for(table, key)` tagastab vastava füüsilise partitsiooni.
- `to_tsvector(...) @@ to_tsquery(...)` hinnatakse otse `anydb_fts` poolt. Parameetrid jagatakse peataseme komade järgi. Komad stringide sees ei jagata. `LISTEN`/`UNLISTEN`/`NOTIFY` suunatakse mootori seansi kuulamistabeli kaudu. `take_notification_li()` hankib ja tarnib teavitused. `NOTIFY` tarnitakse ainult transaktiooni kinnitamisel. Pooleliolevad üksused visatakse tagasivõtmise või lausungi ebaõnnestumisel ära. `rls_visible(table, cmd, ...)` määrab ridade nähtavuse, kasutades `RlsPolicy`/`RlsPlan`.

## Topoloogia ja väljalülitamine

`new()` valib tuuma `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` abil. Kui `pin_cpu_li` pole tühi, kasutatakse `Placement::PinList`-i. Kui protsessori sidumine on piiratud konteineris tagasi lükatud, jäetakse valitud tuum alles ja logitakse üks selgesõnaline hoiatus.

`run_topology()` kasutab `hio::run_each`-i tegelike `N + 1` sidutud jooksutööde käivitamiseks. Iga jooksutöö kutsub sisemiselt `pin_verify`-t. Infra tuum kogub kõigilt töötajatuumadelt `CoreState`, edastab `ChangeWatcher`-ist eraldatud vastuvõtupunktid vastavatele töötajatuumadele, lõpetab arveldusviilud ja liigutab GC turvalised punktid päris klastril edasi. Iga töötajatuum loob oma mootori ja käivitab kutsuja pakutud töötsükli.

Infra tuum omab eranditult järjekindla kataloogi CDC-piirvoolu, GC-koordineerimist ja arvelduste lõpetamist. Töötajatuumad ei jaga kirjutatavat äristaatust. `CdcPipeline` projitseerib kinnitatud muudatused kompaktseteks `InvalidationKey` kirjeteks. `ChangeWatcher` edastab need kinnitamise järjekorras iga töötajatuumade kataloogi, organisatsiooni, AutoID ja partitsiooni kehtetuks tunnistamise käsitlejatele. Kui töötajatuumade rõngasjärjekord on täis, ühendatakse uuendused üheks täielikuks kehtetuks tunnistamiseks ja edastatakse pärast taastumist, ilma vaiksena kadumiseta. Sisseehitatud ühejooneline koost ja `run_topology` jagavad samu `ChangeWatcher` lõpppunkte.

Singletoni koht on protsessitasandi aatoomiline lipp. Teine instants samas protsessis tagastab `Error::DuplicateInstance`. Lipp vabastatakse pärast esimese instantsi kukutamist. `shutdown()` lõpetab töö vastuvõtmise ja vabastab lipu. Jääkviiteid ei teki.
