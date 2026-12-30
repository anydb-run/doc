# anydb_ddl

Sloj za online DDL i osvježavanje materijaliziranih prikaza u anydb-u.

`DdlJob` se raspodjeljuje prema `hash64(org_id)` na više particija `SYS_DDL_JOB`; `CREATE`, `ALTER` i `DROP` različitih organizacija koriste zasebne ključeve, bez globalnih zaključavanja ni vrućih redaka.

`TRUNCATE` i `DROP TABLE` u okviru jedne transakcije kataloga zamjenjuju fizički broj tablice ili opseg, uklanjaju opis tablice te upišu stare intervale redaka i sve intervale indeksa u GC red. Uništavanje intervala pokreće `GcCoordinator` svakog Keyspacea: `unsafe_destroy_range` poziva se tek nakon što i GC sigurnosna točka PD API-ja v2 i sigurnosna točka usluge prijeđu `drop_ts`, pa vrijeme izvršavanja na prednjem kraju ne ovisi o veličini tablice.

`CREATE INDEX` napreduje kroz četiri faze: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; u fazi `WriteOnly` novo pisanje održava indeks, tijekom `WriteReorg` postojeći redovi vraćaju se u okviru ograničenih transakcija, samo je `Public` vidljiv optimizatoru, a napredak svake faze zapisuje se u `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <konstanta>` samo ažurira `ColumnMeta::default_val` i povećava `table_version`; čitanja dopunjavaju stupac prema zadanoj vrijednosti, bez skeniranja. Promjenjive zadane vrijednosti poput `random()` i nizova zamjenjuju se vraćanjem u ograničenim paketima.

`ALTER TABLE` prepiše samo opis kataloga i preslikavanje OID-ova; promjena fizičkog broja tablice ili opsega zabranjena je, a promjena fizičkog identiteta mora se izvesti pomoću `TRUNCATE`.

Tablice u Modu A koje dijele Region koriste `StaleRead(target_ts)` uz vraćanje transakcijskih razlika, bez zamrzavanja Regiona; flashback na razini Regiona poziva se samo za tablice s zasebnim fizičkim prostorom, uz odobrenje administratora i kada vrijedi `target_ts >= gc_safe_point`.

Materijalizirani prikazi podržavaju atomsku zamjenu tablice radi potpunog osvježavanja te paralelno osvježavanje temeljeno na vanjskim spojevima po jedinstvenim ključevima. Paralelno osvježavanje stranicira čitanje snimaka s obje strane prema jedinstvenim ključevima i u okviru ograničenih transakcija primjenjuje minimalne razlike, bez učitavanja cijelog snimka u memoriju. Inkrementalno održavanje CDC-a prihvaća samo upite čija se algebarska struktura može održavati te pomoću jednopisateljskog zakupa `SYS_IVM_LEASE` ograničava osvježavanje na više čvorova.

Svi zapisi u katalogu podnose se u istoj transakciji kao njihov `commit_ts`, a promjene strukture i DML koje CDC opaža strogo su poredane prema redu podnošenja.

## Korištenje

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // DDL iste organizacije izvršava se serijski; ostale particije nisu pogođene.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Sučelja

### Redovi particija

- `DdlQueue::new`, `shard_of`: raspršuju prema organizaciji na fiksne particije.
- `DdlQueue::submit`, `next`, `pending`, `complete`: upisuju, čitaju i brišu zadatke unutar particije.
- `DdlQueue::try_lease`: zakupljuju jednu particiju; različite particije mogu se zakupiti istodobno.

### Ponovna izgradnja i povrat tablica

- `DdlExecutor::truncate_table`: u Modu B dodjeljuje novi fizički broj tablice, a u Modu A pomiče opseg; vraća GC zadatke koji odgovaraju starim intervalima.
- `DdlExecutor::drop_table`: uklanja opis tablice i preslikavanje OID-ova te registrira sve intervale.
- `DdlExecutor::alter_table`: povećava verziju tablice i atomski prepiše opis te preslikavanje OID-ova; promjena fizičkog identiteta odbija se.
- `DdlExecutor::create_index`: izvodi online izradu indeksa i vraća konačni opis, broj vraćenih redova, `job_id` i particiju; u slučaju neuspjeha zadatak se označava kao `Failed`, a već odrađene faze mogu se nastaviti na temelju te oznake.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: pri podnošenju `DROP` ili `TRUNCATE` nulašte logički broj bajtova odgovarajuće tablice, pa obračun troškova ne mora čekati usklađivanje odstupanja.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: brišu intervale tek nakon što sigurnosna točka prijeđe `drop_ts`.
- `GcQueue::acquire_lease`: stječe ili obnavlja zakup usporednim zapisivanjem redaka kataloga; pri istodobnoj konkurenciji uspijeva samo jedan čvor, a istekli zakup ograničava se višom vrijednošću `lease_epoch`.
- `prefix_next`, `table_range`: gornja granica intervala bez preljeva; kada iznosi `i64::MAX`, interval završava na `b'u'`.

### Stupci i oporavak

- `DdlExecutor::add_column`: konstantne zadane vrijednosti izravno se zapisuju u katalog; promjenjive zadane vrijednosti vraćaju `BackfillJob`.
- `DdlExecutor::run_backfill`: dijeli zadatke skeniranja prema lokalnom predmemoriranom Regionu i u paketima prepiše postojeće redove; zahtjevi nose oznake `not_fill_cache` i `internal_ddl`, pri sukobima pri upisu paket se smanjuje i pokušaj ponavlja, a između ciklusa izvršavanje se prepušta drugim zadacima; ukupno izvršavanje ograničava `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: skenira pomoću `StaleRead` i vraća razlike; redovi i svi sekundarni indeksi oporavljaju se u istoj transakciji, bez zamrzavanja Regiona.
- `DdlExecutor::flashback_isolated`: provjerava odobrenje administratora i sigurnosnu točku, a zatim poziva `RegionFlashbackHook`.
- `load_table`: čita najnoviji opis tablice prema ključu objekta kataloga.

### Materijalizirani prikazi i inkrementalno održavanje

- `MatView`: identifikator prikaza, naziv, vidljiva fizička tablica, monotono povećavana algebra osvježavanja, oznaka je li prikaz već popunjen te popis kandidatskih jedinstvenih indeksa; `MatView::new` stvara popunjeni prikaz, a `MatView::new_without_data` stvara nepopunjeni prikaz.
- `UniqueIndex`, `UniqueIndexSpec`: opis jedinstvenog indeksa potrebnog za paralelno osvježavanje; za usklađivanje razlika mogu se koristiti samo valjani, potpuni, ne odgođeni i neizražajni jednostavni jedinstveni indeksi stupaca.
- `validate_concurrent`: odbija paralelno osvježavanje nepopunjenih prikaza ili prikaza bez prikladnog jedinstvenog indeksa i vraća `55000`.
- `refresh_full`: atomski zamjenjuje `phys_table_id`, stare intervale tablice prepušta `DestroyHost` na odgođeno povlačenje te povećava algebru osvježavanja.
- `refresh_concurrently`: stranicito čitanje novih i starih snimaka prema jedinstvenom ključu, s prijavom minimalnih razlika unutar ograničene transakcije; `begin_refresh` najprije zauzima ogradu osvježavanja za prikaz, a drugo istodobno osvježavanje izravno prima `RefreshEpochChanged`; u slučaju neuspjeha usred postupka ograda se oslobađa, a prikaz se označava kao potreban za potpuno ponovno učitavanje, čime se sprječava da vidljiva tablica ostane u stanju polu-osvježavanja bez oznake.
- `MatViewHost`: domaća uloga za zamjenu tablica, zajednički vremenski pečat za čitanje, stranicno skeniranje snimaka, primjenu razlika u jednoj transakciji te zauzimanje ograde osvježavanja i oslobađanje pri neuspjehu; primjena razlika mora provjeriti `expected_phys_table_id` i `expected_refresh_epoch`.
- `ViewShape`, `action_for`: određuju može li se upit inkrementalno održavati; filtriranje i projekcija za jednu tablicu, ograničene unutarnje veze primarnih i stranih ključeva te izračuni `COUNT`/`SUM`/`AVG` generiraju `Delta`, dok se u svim ostalim slučajevima prelazi na potpuno osvježavanje.
- `ivm_lease_key`: zakup za inkrementalno održavanje nalazi se u `SYS_IVM_LEASE`, a ključ se sastoji od organizacije, baze podataka i prikaza.
- `acquire`, `renew`, `mark_applied`, `release`: zakup se održava usporedbom i zapisom; `acquire` odbija nulti čuvar vlasnika (vraća `22023`), a istekli zakup preuzima se višom epochom; stari pisac sljedećim zapisom stavlja se pod ogradu.
