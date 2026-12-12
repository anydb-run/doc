# anydb

`anydb` je vgrajena pogonska knjižnica anydb: v procesu sestavi »eno jedro Infra/CDC/GC + N delovnih jeder SQL« ter neposredno kliče katalog, izvrševalnik in odjemalca TiKV, pri čemer preskoči kodiranje in dekodiranje protokola PostgreSQL Wire.

Rešuje dve vrsti težav:

- aplikacija ali test mora v istem procesu izvajati pravi večnajemniški pogonski mehanizem SQL brez omrežnih in protokolskih stroškov;
- spremljevalni proces `anydbd` potrebuje ponovno uporabljivo izvedbeno osnovo: izbira jeder, vezanje, medjedrno oddajanje odpovedi, združevanje obračunov in elegantno izklopljanje so vsi zbrani tukaj.

## Hitri začetek

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Dodaj še eno jedro Infra, skupno 3 jeder
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ima v trenutnem vlaknu na voljo samo eno režo za instanco. Poskus ponovne ustvaritve vrne `Error::DuplicateInstance`; po uničenju prve instance jo je mogoče znova ustvariti.

## Ključne vrste

- `AnyDbInstance`: vsebuje jedro Infra in `worker_core_cnt` delovnih jeder; odgovorna je za izbiro jeder, urejeno oddajanje odpovedi CDC, obračun in nadzorne vrste.
- `SessionHandle`: vgrajena ročica SQL, ki ne podpira pošiljanja med vlakni (`!Send`) in je vezana na trenutni odzivnik. Navodila se izvajajo po verigi `anydb_parser -> anydb_plan -> anydb_exec`, navidezne tabele pa ustvarja `anydb_sysview`; `EXPLAIN` izrisuje `anydb_gen`. Podpira JOIN med več tabelami, `WHERE`, agregacije, funkcije z okni, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, eksplicitne transakcije in razširjene protokolske parametre.
- `PgTenantAuth`: razčlenjevanje prijave in dovolitev povezav na podlagi `TenantPlane`. Povezave usmerja po vrstnem redu TLS SNI, parametra `tenant`, `user@tenant` in privzetega najemnika, nato pa prek `SYS_CONN_LEASE` izvaja omejitve števila povezav na treh ravneh: najemnik, zbirka podatkov in vloga.
- `EmbedSqlSession`: implementira `SqlSessionSpi` in omogoča, da `pg/server` neposredno upravlja povezave PG Wire.
- `EmbedReplBackend`: implementira `ReplBackend` iz `pg/repl`; položaj rež in vodilni kazalnik posnetkov se z optimističnimi transakcijami Percolator izvajata atomsko s primerjavo in shranjevanjem (compare-and-put), tok sprememb pa prihaja iz CDC-ja istega keyspacea.
- `UsageFlushMsg`: rezina obračuna za `Copy`, ki se prek `hio::chan` pošilja iz delovnih jeder v jedro Infra.

## Nadzor funkcionalnosti z značkami

Značka `pg` omogoča celotno verigo izvrševanja SQL, Tier-2, celotno iskanje in zmogljivosti razdelitve ter vključuje odvisnosti, kot so `sql/*`, `anydb_fts` in `anydb_partition`. `mariadb`, `oracle` in `valkey` trenutno registrirajo le svoje deskriptorje `EngineModuleSpi` in ne vključujejo sklada SQL.

Če potrebujete samo pogonske mehanizme, ki niso PostgreSQL, lahko uporabite `--no-default-features --features valkey` (ali `mariadb` oziroma `oracle`): vgrajena plast takrat izpostavlja le konfiguracijo, deskriptorje modulov, metrike delovanja in rezine obračuna, medtem ko se SQL-vrste, kot sta `AnyDbInstance` in `EmbedSqlSession`, ne vključijo v kompilacijo.

## Konfiguracija

`AnyDbConfig` nadzoruje keyspace, izbiro jeder, `work_mem`, prilagoditve TiKV 9, stiskanje gRPC, predpomnjenje AutoID, TLS, praznjenje podatkov za obračun in mesto hladnega skladišča. Če je `pd_endpoint_li` prazen, se uporabi deterministična mock-gruča znotraj procesa; če ni prazen, se program poveže s PD, razčleni ali ustvari keyspace, odkrije strežnike in vzpostavi resnično povezavo z odjemalcem TiKV.

`tls_mode_explicit` beleži, ali je način delovanja eksplicitno določil uporabnik. Samo izpeljani način se ob popolnih potrdilih dvigne na `allow`, medtem ko eksplicitno nastavljena vrednost `disabled` ostane nespremenjena. `auto_create_keyspace` določa, ali je treba keyspace ustvariti, če ga ni.

Ključne omejitve:

- `default_tenant_timeout` je zgolj predloga za obdobje ustvarjanja pri `CREATE TENANT`; privredna vrednost `0` pomeni, da omejitev ni nastavljena. Med delovanjem ni nobene globalne stroge zgornje meje za časovno omejitev.
- Časovna omejitev seje določi najmanjšo nenulno vrednost med štirimi ravnmi: najemnikom, zbirko podatkov, vlogo in sejo. Niti `SET ... = 0` niti zelo velika vrednost ne moreta preseči nenulne zgornje meje višje ravni.
- Privredne vrednosti `autoid` so `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` in `max_step_i32 = 4096`.
- `cold_store` je privredno `None`.

## Semantika izvrševanja navodil

- Eno navodilo `SimpleQuery` lahko vsebuje več navodil: `execute_simple` jih izvršuje eno za drugim glede na meje, ki jih določi razčlenjevalnik, vrne izhod vsakega navodila in se ustavi ob prvi napaki. Napaka v eksplicitni transakciji povzroči razveljavitev trenutne transakcije in prehod v stanje `Failed`. `SAVEPOINT`, `RELEASE SAVEPOINT` in `ROLLBACK TO SAVEPOINT` znotraj trenutne transakcije spreminjajo globino točk ohranjanja; uporaba zunaj transakcije vrne kodo `25P01`. `BEGIN ISOLATION LEVEL ...` začne transakcijo z zahtevano ravnjo izolacije; pri serializiranih transakcijah se pisalna pristranskost ob oddaji zavrne s preverjanjem predikatov in vrne kodo `40001`.
- Ob prvem `Execute` se vse vrstice odloženega Portala materializirajo in shranijo v predpomnilnik; pri poznejših klicih `Execute` se uporabljajo le rezine glede na pomik in DML se ne ponovi. Časovna omejitev se preveri pred vezanjem.
- CTE, ki spreminjajo podatke, najprej izvedejo `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, materializirajo vrnjene vrstice kot relacijo `VALUES` in nato izvedejo glavno navodilo. Spreminjajoči CTE brez `RETURNING` niso podprti. V neeksplicitni transakciji se celotno navodilo odda v isti transakciji.
- SQL-predikali se v okviru transakcije materializirajo s `DECLARE ... CURSOR FOR`; `FETCH`/`MOVE` podpirajo `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` in `BACKWARD`, `CLOSE` pa zapre posamezen ali vse predikale; ob potrditvi ali preklicu se zaprejo predikali, ki niso v lasti transakcije, `WITH HOLD` pa vrne `0A000`.
- Časi stavkov, kot sta `now()` in `current_timestamp`, ostanejo dosledni med vsemi vrsticami in izrazi v istem stavku.
- DML brez `RETURNING` še vedno ustvari `INSERT 0 N`, `UPDATE N` oziroma `DELETE N` glede na dejansko število prizadetih vrstic.
- `ON CONFLICT DO UPDATE` iz vrstice s konfliktom nadpiše samo stolpce v `SET`; `EXCLUDED` in stolpci ciljne tabele lahko hkrati sodelujejo v izrazih; kadar je vklopljen `anydb.on_conflict_defer_autoid`, se najprej zaznata konflikt primarnega ključa in edinstvenega indeksa, nato se dodeli AutoID, ob neuspehu zapisovanja pa se nazadnje dodeljena vrednost razveljavi. Drugi zadetek istega cilja konflikta v istem ukazu vrne `21000`; `DO UPDATE`, `DO SELECT` in `MERGE` vsaka prenašata izvorno opozorilo PostgreSQLa.

## Zmogljivosti druge ravni

`SessionHandle` pred načrtovalnikom obravnava sklop razširjenih stavkov:

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` in `SELECT func()` brez parametrov prevede in izvrši `anydb_plpgsql`. Trenutni gostitelj izvaja le nadzor pretoka, dodelitve, `RAISE` in izraze; vdelan SQL v telesu funkcije vrne `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` registrira deskriptor v `anydb_trigger`; pred in za `INSERT`/`UPDATE`/`DELETE` se po dogodu enkrat sprožijo stavkovna sprožilec `BEFORE`/`AFTER`; preprosti in razširjeni poizvedbeni protokol sledita isti poti sprožilev, medtem ko vrstični in sprožilec prehodnih tabel še vedno zahtevajo cevovod vrstic v izvrševalniku.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` ustvari imenik `anydb_partition`; `partition_for(table, key)` vrne zadeto fizično particijo.
- `to_tsvector(...) @@ to_tsquery(...)` neposredno ovrednoti `anydb_fts`; parametri se razdelijo po zgornjeravenskih vejicah, vejice znotraj nizov pa ne povzročijo delitve; `LISTEN`/`UNLISTEN`/`NOTIFY` se posredujejo prek seje-poslušne tabele v pogonskem sistemu, `take_notification_li()` pa jih prevzame in dostavi. `NOTIFY` se dostavi le ob potrditvi transakcije; preklic ali neuspeh stavka zavrne shranjene elemente. `rls_visible(table, cmd, ...)` z `RlsPolicy`/`RlsPlan` določi vidnost vrstic.

## Topologija in izklop

`new()` izbere jedro prek `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`; ko `pin_cpu_li` ni praznega, se uporabi `Placement::PinList`. Ko omejena vsebnik zavrne vezavo na CPU, se izbrano jedro ohrani in zabeleži eno eksplicitno opozorilo.

`run_topology()` z `hio::run_each` zažene dejanskih `N + 1` vezanih niti: vsaka nit notranje pokliče `pin_verify`, jedro Infra zbere `CoreState` vseh delovnih jeder, sprejemne končne točke, izločene iz `ChangeWatcher`, preda ustreznim delovnim jederom, skoncentrira razdelke zaračunavanja in na dejanskem klasterju napreduje varne točke GC. Vsako delovno jedro vzpostavi svoj pogonski sistem in izvaja delovni cikel, ki ga zagotovi klicatelj.

Jedro Infra izključno upravlja urejen cevovod CDC kataloga, usklajevanje GC in koncentracijo zaračunavanja; delovna jedra si ne delijo zapisljivega poslovnega stanja. `CdcPipeline` že potrjene spremembe projicira v kompaktne `InvalidationKey`; `ChangeWatcher` jih po vrstnem redu potrjevanja dostavi neveljavnim procesorjem kataloga, najemnikov, AutoID in particij v vsakem delovnem jedru; ko kolobarne vrste delovnih jeder napolnijo, se dogodki združijo v eno celotno neveljavitev, po obnovitvi pa se dostava nadaljuje brez tihega zavrnjenja paketov. Vdelana enonitna sestava in `run_topology` uporabljata isti sklop končnih točk `ChangeWatcher`.

Enojni utor je atomsko procesno označevanje: drugi primerek v istem procesu vrne `Error::DuplicateInstance`; po odstranitvi prvega primera se označevanje sprosti. `shutdown()` preneha sprejemati delo in sprosti to označevanje; ne povzroči nobenih preostalih ročajev.
