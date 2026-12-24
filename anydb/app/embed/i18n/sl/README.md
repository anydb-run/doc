# anydb

`anydb` je vgrajeni pogonski crate v anydb: znotraj procesa sestavi "enoto Infra/CDC/GC + N delovnih jeder SQL", neposredno klicanje imenika, izvajalca in stranke TiKV ter obide kodiranje/razkodiranje na PostgreSQL Wire.

Rešuje dve vrsti težav:

- Aplikacija ali test v istem procesu potrebuje zagon pravega večstanarskega SQL pogona brez omrežnih ali protokolskih stroškov;
- Postrežnik `anydbd` potrebuje ponovno uporabljljivo podlago za delovanje: izbor jedra, vezanje, širjenje neveljavnosti med jedri, agregiranje obračuna in urejen izklop so vse centralizirane tukaj.

## Hitri začetek

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // doda 1 jedro Infra, skupaj 3 jedra
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ima na nit samo eno vrsto za instanco. Ponovno ustvarjanje vrne `Error::DuplicateInstance`; ponovno ustvarjanje je mogoče šele po sprostitvi prve instance.

## Vrste jeder

- `AnyDbInstance`: poseduje jedro Infra in `worker_core_cnt` delovnih jeder; odgovoren za izbor jedra, urejeno širjenje neveljavnosti CDC, obračun in kontrolno vrsto.
- `SessionHandle`: `!Send` vgrajen SQL ročaj, vezan na trenutni Reaktor. Stavki se izvajajo prek `anydb_parser -> anydb_plan -> anydb_exec`; virtualne tabele sintetizira `anydb_sysview`, `EXPLAIN` pa se prikaže prek `anydb_gen`. Podpira večtablični JOIN, `WHERE`, agregacije, funkcijska okna, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplicitne transakcije in parametre razširjenega protokola.
- `PgOrgAuth`: prijava in dovoljenje povezave na podlagi `OrgPlane`, usmerjanje po vrstnem redu TLS SNI, parameter `org`, `user@org`, privzeti stanar, ter s tem `SYS_CONN_LEASE` strogo uveljavljanje omejitev povezav na ravni stanarja/baze/vloge.
- `EmbedSqlSession`: implementira `SqlSessionSpi`, da `pg/server` lahko neposredno poganja prek PG Wire.
- `EmbedReplBackend`: implementira `ReplBackend` v `pg/repl`; vrsta in mejnik snapshota uporabita optimistične Percolator transakcije za atomsko primerjanje-in-postavljanje (CAS), tok sprememb pa izvira iz CDC istega ključnega prostora.
- `UsageFlushMsg`: `Copy` rezina obračuna, ki delovno jedro pošlje na jedro Infra prek `hio::chan`.

## Preklopi funkcionalnosti

Funkcija `pg` omogoči celoten SQL izvajalna veriga, Tier-2, polno besedilno iskanje in funkcije razdelitev ter uvede odvisnosti `sql/*`, `anydb_fts` in `anydb_partition`; `mariadb`, `oracle` in `valkey` pa trenutno registrirajo le svoje opisnike `EngineModuleSpi` in SQL verige ne uvedejo.

Ko je potreben le pogon, ki ni PostgreSQL, uporabite `--no-default-features --features valkey` (ali `mariadb`, `oracle`): vgrajena plast bo izpostavila le nastavitve, opisnike modulov, kazalnike delovanja in rezine obračuna, SQL tipi pa kot `AnyDbInstance` in `EmbedSqlSession` ne bodo prevedeni.

## Konfiguracija

`AnyDbConfig` zajema ključni prostor, izbiro jedra, delovni pomnilnik, 9 nastavitev TiKV, stiskanje gRPC, predpomnilnik AutoID, TLS, izpis obračuna in nadomestni znak za hladno skladišče. Ko je `pd_endpoint_li` prazno, se uporabi deterministična znotrajprocesa simulirana zbirka; ko ni prazno, se poveže s PD, razloži ali ustvari ključni prostor, odkrije shranjevalna vozla in vzpostavi resno TiKV stranko.

`tls_mode_explicit` beleži, ali je način eksplicitno določil operater: ko so potrdila na voljo, se samo izpeljani način dvigne na `allow`, eksplicitno določeno `disabled` pa ostane nespremenjeno. `auto_create_keyspace` nadzoruje, ali se ključni prostor samodejno ustvari, ko manjka.

Omejitve ključev:

- `default_org_timeout` služi le kot predlog pri `CREATE ORG`; privzeto `0` pomeni neomejeno. Med delovanjem ne obstaja globalna trda zgornja meja časa čakanja.
- Čas čakanja seje določa najmanjša vrednost, različna od nič, med ravmi stanarja, baze, vloge in seje; `SET ... = 0` ali pretirano velika vrednost ne more prekriti zgornjega limit višje ravni, ki ni nič.
- Privzete vrednosti `autoid`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` privzeto `None`.

## Semantika izvajanja stavkov

- `SimpleQuery` lahko vsebuje več stavkov: `execute_simple` po mejah, ki jih zagotovi razčlenjevalnik, izvede te stavke enega za drugim, vrne izpis vsakega stavka in ustavi pri prvem neuspehu. Neuspeh v eksplicitni transakciji povrne trenutno transakcijo in jo pripelje v stanje `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` vzdržuje globino točk shranjevanja v trenutni transakciji; uporaba izven transakcije vrne `25P01`. `BEGIN ISOLATION LEVEL ...` odpre transakcijo z zahtevano stopnjo izolacije; odstop pri pisanju v serializable transakciji se ob oddaji zavrne s preverjanjem predikata in vrne `40001`.
- Portal v obdelavi ob prvem `Execute` materializira in predpomni vse vrstice; nadaljnji klici `Execute` izrežejo rezultate le po odmiku, brez ponovnega izvajanja DML. Čas čakanja se preveri pred vezanjem.
- CTE za spreminjanje podatkov najprej izvede `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, vrnjene vrstice materializira v `VALUES` relacijo, nato izvede glavni stavek; CTE za spreminjanje brez `RETURNING` ni podprt. V implicitni transakciji se celoten stavek odda v isti transakciji.
- SQL-predikala se v okviru transakcije materializirajo z `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` podpirata `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` in `BACKWARD`. `CLOSE` zapre posamezno predikalo ali vsa predikala. Ne-zadržana predikala se zaprejo ob potrditvi ali preklicu transakcije. `WITH HOLD` vrne `0A000`.
- Časovni žig izjave (na primer `now()` in `current_timestamp`) ostane konsistenten med vsemi vrsticami in izrazi znotraj iste izjave.
- DML brez `RETURNING` še vedno ustvari `INSERT 0 N`, `UPDATE N` in `DELETE N` glede na dejansko število prizadetih vrstic.
- `ON CONFLICT DO UPDATE` v podstavku `SET` nadomesti stolpce samo z vrednostmi iz vrstic, ki prinašajo konflikt. Stolpci iz `EXCLUDED` in iz ciljne tabele se lahko uporabljajo pri izračunu izrazov. Ko je `anydb.on_conflict_defer_autoid` omogočen, se najprej preverijo konflikti s primarnimi ključi in edinstvenimi indeksi, nato pa se dodeli AutoID. Neuspešen zapis prekliče zadnjo dodelitev AutoID. Drugo ujemanje s istim konfliktnim ciljem v istem ukaz vrne `21000`. `DO UPDATE`, `DO SELECT` in `MERGE` vsak prenaša izvorno sporočilo o napaki sistema PostgreSQL.

## Drugorazredne zmogljivosti

`SessionHandle` pred načrtovalcem obravnava sklop razširjenih izjav:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` in `SELECT func()` brez parametrov kompilira in izvrši `anydb_plpgsql`. Trenutni gostitelj izvaja le nadzor pretoka, dodelitve, `RAISE` in izraze. SQL, vdelan v telo funkcije, vrne `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` registrira deskriptorje za `anydb_trigger`. Pred in po `INSERT`/`UPDATE`/`DELETE` se sprožilci na ravni izjave `BEFORE`/`AFTER` sprostijo enkrat za vsak dogodek. Protokol preprostih poizvedb in protokol razširjenih poizvedb delita isto pot sprožilcev. Sprožilci na ravni vrstic in s prehodnimi tabelami še vedno potrebujejo podporo cevi za obdelavo vrstic v izvrševalniku.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` ustvari imenik `anydb_partition`. `partition_for(table, key)` vrne ustrezno fizično particijo.
- `to_tsvector(...) @@ to_tsquery(...)` neposredno ovrednoti `anydb_fts`. Parametri so ločeni z vejicami na najvišji ravni; vejice znotraj nizov ne povzročijo razdelitve. `LISTEN`/`UNLISTEN`/`NOTIFY` se posredujejo prek tabele za poslušanje sej mehanizma. `take_notification_li()` pridobi in dostavi obvestila. `NOTIFY` se dostavi šele ob potrditvi transakcije. Ob preklicu ali neuspehu izjave se čakajoči elementi zavrnejo. `rls_visible(table, cmd, ...)` z uporabo `RlsPolicy`/`RlsPlan` določi vidnost vrstic.

## Topologija in izklop

`new()` prek `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` izbere jedro. Če `pin_cpu_li` ni prazen, se uporabi `Placement::PinList`. Če je vezanje na CPU v omejenem vsebniku zavrnjeno, se izbrano jedro ohrani in zabeleži jasno opozorilo.

`run_topology()` s pomočjo `hio::run_each` zažene dejanskih `N + 1` vezanih niti. Vsaka nit v notranjosti pokliče `pin_verify`. Infra-jedro od vseh delovnih jeder zbira `CoreState`, sprejemne končne točke iz `ChangeWatcher` prenese ustreznim delovnim jedrom, zaključi razdelke za obračun in na dejanskem klasterju napreduje do varnostnih točk za GC. Vsako delovno jedro sestavi svoj mehanizem in izvrši delovni cikel, ki ga zagotovi klicatelj.

Infra-jedro izključno upravlja urejeni katalog in cevovod CDC, usklajevanje GC ter obračunanje stroškov. Delovna jedra si med seboj ne delijo zapisljivega poslovnega stanja. `CdcPipeline` potrjene spremembe projicira v kompaktne vnose `InvalidationKey`. `ChangeWatcher` vnose po vrstnem redu potrjevanja posreduje obdelovalcem neveljavnosti katalogov, organizacij, AutoID in particij posameznih delovnih jeder. Ko se krožna vrstica določenega delovnega jedra napolni, se posodobitve združijo v eno samo obvestilo o popolni neveljavnosti, ki se po obnovitvi dostavi in ne izgubi neopaženo. Vdelani enonitni asembler deli s `run_topology` iste končne točke `ChangeWatcher`.

Enojnostni slot je atomska zastavica na ravni procesa. Poskus ustvariti drugo instanco v istem procesu vrne `Error::DuplicateInstance`. Ko se prva instanca sprosti, se zastavica odstrani. `shutdown()` preneha sprejemati naloge in sprosti zastavico, pri tem ne pušča nobenih preostalih ročkov.
