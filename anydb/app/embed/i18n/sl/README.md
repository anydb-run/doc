# anydb

`anydb` je vgrajena pogonska knjižnica za anydb: v istem procesu sestavlja »eno jedro Infra/CDC/GC + N delovnih jeder SQL«, neposredno kliče katalog, izvrševalnik in odjemalec TiKV ter zaobide kodiranje/dekodiranje protokola PostgreSQL Wire.

Rešuje dve vrsti težav:

- Aplikacije ali testi morajo v istem procesu zagnati pravi večorganizacijski SQL pogon brez omrežne ali protokolne dodatne obremenitve;
- Pokazatelj `anydbd` potrebuje ponovno uporabljivo izvedbeno osnovo: izbira jeder, vezanje, oddajanje neveljavnosti med jedri, združevanje obračunov in urejeno izklopno zaporedje so vsi centralizirani tukaj.

## Hitri začetek

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // doda 1 jedro Infra, skupno 3 jedra
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ima na vsaki nitki en sam utor za instanco. Poskus ponovne ustvaritve vrne `Error::DuplicateInstance`; instanco je mogoče znova ustvariti, ko je prva odstranjena.

## Vrste jeder

- `AnyDbInstance`: upravlja jedro Infra in `worker_core_cnt` delovnih jeder; odgovorna je za izbiro jeder, urejeno oddajanje neveljavnosti CDC, obračunavanje in nadzorne vrste.
- `SessionHandle`: vgrajen SQL-ročaj, ki ni pošiljljiv (`!Send`) in je vezan na trenutni odzivnik. Navodila se izvajajo prek `anydb_parser -> anydb_plan -> anydb_exec`; navidezne tabele ustvarja `anydb_sysview`, prikaz `EXPLAIN` pa oblikuje `anydb_gen`. Podpira povezave več tabel (`JOIN`), `WHERE`, agregacijo, funkcije z okni, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplicitne transakcije in razširjene parametre protokola.
- `PgOrgAuth`: določanje prijave in dovolitev za povezavo na podlagi `OrgPlane`, usmerjanje po vrstnem redu TLS SNI, parametra `org`, `user@org` in privzete organizacije ter uveljavljanje omejitev povezav na ravni organizacije/baze podatkov/vloge prek `SYS_CONN_LEASE`.
- `EmbedSqlSession`: implementira `SqlSessionSpi`, kar omogoča, da ga `pg/server` neposredno upravlja prek povezav PG Wire.
- `EmbedReplBackend`: implementira `ReplBackend` iz `pg/repl`; utori in vodne oznake posnetkov uporabljajo optimistične transakcije Percolator za atomsko primerjavo in shranjevanje, pri čemer je tok sprememb črpan iz CDC istega prostora ključev.
- `UsageFlushMsg`: izsek obračuna `Copy`, ki ga delovna jedra pošiljajo jedru Infra prek `hio::chan`.

## Preklopi funkcionalnosti

Funkcija `pg` omogoči celotno verigo izvajanja SQL, nivo Tier-2, iskanje po celotnem besedilu in zmogljivosti deljenja ter vključuje odvisnosti, kot so `sql/*`, `anydb_fts` in `anydb_partition`; `mariadb`, `oracle` in `valkey` trenutno samo registrirajo svoje opise `EngineModuleSpi` brez vključevanja SQL sklada.

Če je potreben le pogon, ki ni PostgreSQL, uporabite `--no-default-features --features valkey` (ali `mariadb`, `oracle`): vgrajeni sloj nato izpostavi samo konfiguracijo, opise modulov, metrike obratovanja in rezine obračuna, medtem ko so SQL tipi, kot so `AnyDbInstance` in `EmbedSqlSession`, izključeni iz kompilacije.

## Konfiguracija

`AnyDbConfig` pokriva keyspace, izbiro jedra, work_mem, prilagoditev TiKV 9, stiskanje gRPC, predpomnilnik AutoID, TLS, izpraznjevanje obračuna in polja za hladni nivo. Ko je `pd_endpoint_li` prazno, se uporabi determinističen simuliran zbirni sistem v procesu; ko ni prazno, se poveže s PD, reši ali ustvari keyspace, odkrije shranjevalnike in vzpostavi pravega TiKV odjemalca.

`tls_mode_explicit` zabeleži, ali je način izrecno določil operater: le izpeljani način se dvigne na `allow`, če so certifikati na voljo, izrecno `disabled` pa ostane nespremenjen. `auto_create_keyspace` določa, ali naj se keyspace ustvari, če manjka.

Ključne omejitve:

- `default_org_timeout` je le predlog ob ustvarjanju za `CREATE ORG`; privzeta vrednost `0` pomeni, da ni omejitve. V času obratovanja ni globalne trde zgornje meje za časovne omejitve.
- Časovna omejija seje se določi z najmanjšo nenulno vrednostjo na ravneh organizacije, baze podatkov, vloge in seje; `SET ... = 0` ali prevelika vrednost ne more prekiniti nenulne zgornje meje višje ravni.
- Privzeti `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` ima privzeto vrednost `None`.

## Semantika izvajanja stavkov

- `SimpleQuery` lahko vsebuje več stavkov: `execute_simple` jih izvršuje enega za drugim na mejah, ki jih določi parser, vrne izhodni rezultat vsakega stavka in se ustavi ob prvi napaki. Napaka znotraj eksplicitne transakcije povrne trenutno transakcijo in preide v stanje `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` ohranjajo globino točk ohranjanja znotraj trenutne transakcije; uporaba zunaj transakcije vrne `25P01`. `BEGIN ISOLATION LEVEL ...` začne transakcijo na zahtevani ravni izolacije; pisavni izkrivljenosti v serializiranih transakcijah se ob potrditvi zavrnejo s validacijo predikatov in vrnejo `40001`.
- Čakajoči Portal ob prvem `Execute` materializira in predpomni vse vrstice; naslednji klici `Execute` le izrežejo dele glede na pomik in ne ponovno izvajajo DML-ja. Časovni izteki se preverjajo pred vezanjem.
- CTE-ji, ki spreminjajo podatke, najprej izvršijo `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializirajo vrnjene vrstice v relacijo `VALUES` in nato izvršijo glavni stavek; CTE-ji, ki spreminjajo podatke brez `RETURNING`, niso podprti. Pri implicitnih transakcijah se celoten stavek potrdi znotraj iste transakcije.
- SQL-kazalci se materializirajo znotraj transakcije prek `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` podpirata `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` in `BACKWARD`. `CLOSE` zapre en kazalec ali vse kazalce. Kazalci brez `WITH HOLD` se ob potrditvi ali povrnitvi zaprejo. `WITH HOLD` vrne `0A000`.
- Časovni žigi stavkov, kot sta `now()` in `current_timestamp`, ostajajo dosledni za vse vrstice in izraze znotraj istega stavka.
- DML brez `RETURNING` še vedno ustvari `INSERT 0 N`, `UPDATE N` in `DELETE N` glede na dejansko število prizadetih vrstic.
- `ON CONFLICT DO UPDATE` nadomesti samo stolpce `SET` iz konfliktnih vrstic. Tako stolpci `EXCLUDED` kot stolpci ciljne tabele lahko sodelujejo v izrazih. Ko je `anydb.on_conflict_defer_autoid` omogočen, se konflikti primarnih ključev in edinstvenih indeksov najprej zaznajo pred dodelitvijo AutoID. Neuspeh pisanja povrne zadnjo dodelitev AutoID. Drugi zadetek na isti cilj konflikta znotraj istega ukaza vrne `21000`. `DO UPDATE`, `DO SELECT` in `MERGE` imajo vsak svoje izvorno sporočilo o napaki PostgreSQL.

## Zmogljivosti druge stopnje

`SessionHandle` obdeluje sklop razširjenih stavkov pred načrtovalcem:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` in `SELECT func()` brez parametrov se kompilirajo in izvršujejo z `anydb_plpgsql`. Trenutni gostitelj izvršuje le nadzor pretoka, dodelitve, `RAISE` in izraze. SQL, vdelan v telo funkcije, vrne `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrira deskriptorje za `anydb_trigger`. Pred in po `INSERT`/`UPDATE`/`DELETE` se sprožijo sprožilci na ravni stavka `BEFORE`/`AFTER` enkrat na dogodek. Preprosti in razšireni protokol za poizvedbi uporabljata isto pot sprožilca. Sprožilci na ravni vrstic in prehodne tabele še vedno zahtevajo cevovod vrstic izvrševalnika.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` ustvari imenik `anydb_partition`. `partition_for(table, key)` vrne ustrezno fizično particijo.
- `to_tsvector(...) @@ to_tsquery(...)` neposredno ovrednoti `anydb_fts`. Parametri se razdelijo po vejicah na najvišji ravni. Vejice znotraj nizov se ne razdelijo. `LISTEN`/`UNLISTEN`/`NOTIFY` se usmerjajo prek poslušalske tabele seje mehanizma. `take_notification_li()` pridobi in dostavi obvestila. `NOTIFY` se dostavi le ob potrditvi transakcije. Odložene postavke se zavrnejo ob povrnitvi ali neuspehu stavka. `rls_visible(table, cmd, ...)` določa vidnost vrstic z uporabo `RlsPolicy`/`RlsPlan`.

## Topologija in izklop

`new()` izbere jedro prek `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Če `pin_cpu_li` ni prazno, se uporabi `Placement::PinList`. Če je vezanje na CPU zavrnjeno v omejeni vsebnosti, se izbrano jedro ohrani in zabeleži eno izrecno opozorilo.

`run_topology()` uporabi `hio::run_each`, da zažene dejanske vezane niti `N + 1`. Vsaka nit interno pokliče `pin_verify`. Infra jedro zbere `CoreState` iz vseh delovnih jeder, ustreznim delovnim jedrom preda končne točke prejemanja, razdeljene iz `ChangeWatcher`, dokonča obračunske reze in premakne varne točke GC v resničnem klasterju. Vsako delovno jedro ustvari svoj mehanizem in izvaja delovno zanko, ki jo zagotovi kličalec.

Infra jedro izključno upravlja CDC-potek urejenega kataloga, usklajevanje GC-ja in dokončanje obračunavanja. Delovna jedra si ne delijo zapisljivega poslovnega stanja. `CdcPipeline` projicira potrjene spremembe v kompaktne vnose `InvalidationKey`. `ChangeWatcher` jih v vrstnem redu posredovanja posreduje upravljavcem neveljavnosti kataloga, organizacije, AutoID-ja in particij vsakega delovnega jedra. Ko je krožna vrsta delovnega jedra polna, se posodobitve združijo v eno samo polno neveljavitev in se po obnavljanju posredujejo brez tihe izgube. Vgrajeno enonitno sestavljanje in `run_topology` uporabljata enake končne točke `ChangeWatcher`.

Enojni utor je atomski zastavek na ravni procesa. Druga instanca v istem procesu vrne `Error::DuplicateInstance`. Zastavek se sprosti po sprostitvi prve instance. `shutdown()` preneha sprejemati delo in sprosti zastavek. Ne nastanejo nobeni preostali ročaji.
