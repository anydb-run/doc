# anydb_autoid

Adaptivna dodjela ID-ova s automatskim povećanjem i ograničeni memorijski prozor u anydb-u.

Svaki niz zadržava u memoriji raspon već preuzetih ID-ova, pa obične umetke više ne pristupaju TiKV-u; tek kad se prozor iscrpi, jednim uvjetnim ažuriranjem preuzima se sljedeći raspon. Korak počinje od 8, a ako se iscrpi unutar minute, udvostručuje se; nakon isteka neaktivnosti smanjuje se prema stvarnoj potrošnji – time se uz grupne umetke održava mali broj RPC-ova, a praznine nakon ponovnog pokretanja ili izbacivanja svode na najmanju moguću mjeru.

Prozori se pohranjuju u LRU fiksne kapaciteta, a na jednoj jezgri može trajno boraviti najviše `65536` nizova, pa povećanje broja najamnika ne podiže potrošnju hrpe.

## Korištenje

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Pri ponovnom pokušaju zbog sukoba posljednji neiskorišteni ID preuzima se natrag na mjestu, bez ostavljanja praznina.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Višeredni INSERT jednim preuzimanjem dobiva neprekidni raspon.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` proslijeđuje ga pozivatelj, pa se u testovima granice TTL-a mogu precizno kontrolirati; u produkcijskom okruženju koristi se monotoni sat u milisekundama.

## Sučelja

### Prozori i koraci

- `AutoIdKey`: konstruira se pomoću `AutoIdKey::system(kind, tenant_id, db_id)` ili `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; kodom niza za stupac u `seq_id` se kodiraju 31-bitni identifikator tablice i 32-bitni identifikator stupca, dok se najviši bit koristi za označavanje sustavnog identifikacijskog područja. `from_raw(tenant_id, db_id, seq_id)` iz trojke izdvojene iz `SYS_AUTOID` ponovno izgrađuje isti ključ.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` odgovaraju SQL nizovima; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` odgovaraju globalnim identifikacijskim područjima klastera.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Pri hladnom pokretanju `step = 8`; ako se prozor iscrpi unutar TTL-a, postaje `step = (step * 2).min(max_step)`.
- Ako TTL istekne, ali prozor još nije iscrpljen, preostali ID-ovi odbacuju se: ako su neiskorišteni ili neaktivni dulje od dva TTL-a, korak se resetira na 8; ako je više od polovice već iskorišteno, zadržava se prvotni korak kako bi se izbjegle oscilacije oko praga; u suprotnom se korak smanjuje za jednu razinu prema `used.next_power_of_two()`.
- Svaki se preuzeti raspon ograničava vrijednošću `type_max - current` i nikada ne smije prijeći gornju granicu tipa stupca; nakon stvarnog iscrpljivanja vraća se `AutoIdErr::Overflow`, uz SQLSTATE `22003`.

### Ograničena predmemorija

- `BoundedAutoIdCache`: utori `hio_slab::Slab`, intruzivni dvostruko povezani popis s `u32` elementima te indeks `ihash::HashMap`; pronalazak, umetanje i izbacivanje imaju složenost O(1).
- Registrira se `hio::try_register_reclaim` pa se pri memorijskom opterećenju kapacitet smanjuje na polovicu; `reclaim(target_cnt)` omogućuje i ručno smanjenje.
- `sweep_expired(now_ms)` briše neaktivne prozore; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` koriste se za nevaženje nakon DROP-a i udaljenog DDL-a, a `clear()` briše cijelu predmemoriju.
- Konkurentne dodjele istog popularnog ključa spajaju se lokalnim `SingleFlight` u jedan RPC pohrane, a čekaoci dijele novi prozor.

### Grupne dodjele i životni ciklus

- `alloc_batch(key, kind, count, now_ms)`: ako u predmemoriji ima dovoljno preostalog raspona, ID-ovi se izravno dijele; u suprotnom se jednom preuzima raspon prema `step.max(count.next_power_of_two()).max(count)`, čime se zajamčuju neprekidnost i strogo rastući redoslijed; ako preostali raspon tipa nije dovoljan, vraća se `Overflow`, dok se preostali ID-ovi u predmemoriji zadržavaju za dodjele pojedinačnih redaka.
- `try_rollback_last(key, allocated_id)`: vraća `next` samo ako je taj ID još uvijek posljednja lokalno isporučena vrijednost u prozoru, radi ponovnog pokušaja uz `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: monotono pomiče vodostaj pohrane i sinkronizira lokalni prozor s vraćenim vodostajem; nakon eksplicitnog `INSERT`, `setval` ili `RESTART` neće doći do sukoba. Kraj lokalnog prozora podiže se do vodostaja, a nakon dosezanja gornje granice tipa više se ne šalju beskorisni zahtjevi pohrani.

### Pohrana

- Ključ je `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: na `SYS_AUTOID` uz isti `start_ts` najprije čita, a zatim piše; za nedostajuće retke koristi `Assertion::NotExist`, a za postojeće `Assertion::Exist`; nakon sukoba ponavlja pokušaje uz ograničenu slučajnu pauzu od 1–16 milisekundi, najviše 16 puta, a nakon iscrpljivanja vraća `40001`.
- `AutoIdStore::fetch_add_budget`: proslijeđuje `TimeoutBudget` pozivatelja čitanju, predpisanju i potvrđivanju te prije svakog pokušaja provjerava rok; pri isteku vraća `57014`.
- `MemAutoIdStore`: implementacija s jednom nitom, u potpunosti u memoriji, namijenjena testiranju i radu na jednom čvoru; `pause_next_fetch()` deterministička je testna kukica dostupna samo u memorijskoj implementaciji.
- `SysIdAllocator`: na temelju iste adaptivne predmemorije prozora omogućuje dodjelu identifikatora tablica, shema, prikaza, nizova, OID-ova, brojeva redaka, GIN dokumenata, GC zadataka i DDL poslova; svi čvorovi bez stanja dijele isti redak vodostaja.
