# anydb_autoid

Adaptívna priradba auto-increment ID v anydb a ohraničené pamäťové okno.

Každá sekvencia si v pamäti drží blok vydaných ID, bežné vloženie už nepristupuje k TiKV; ďalší blok sa vyžiada jednou podmienenou aktualizáciou až po vyčerpaní okna. Krok štartuje na 8, ak sa vyčerpá do jednej minúty, zdvojnásobí sa, po vypršaní nečinnosti sa zmenší podľa skutočného použitia – tak sa hromadné vloženie drží na minimálnom počte RPC, pričom diery po reštarte alebo vyhnaní zostávajú malé.

Okná sú uložené v LRU so fixnou kapacitou; jadro trvalo drží v pamäti maximálne `65536` sérií, takže rast počtu tenantov nerozširuje kôpkovú pamäť.

## Použitie

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Pri opätovnom skúšaní konfliktu sa nezkonzumované posledné ID rekurzuje na mieste bez ponechania diery.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Viacradičný INSERT si raz vezme spojitý rozsah.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` prechádza volajúca strana, testy tak presne ovládajú hranicu TTL; v produkcii sa používa monotónny milisekundový časomery.

## Rozhranie

### Okno a krok

- `AutoIdKey`: konštruuje sa cez `AutoIdKey::system(kind, tenant_id, db_id)` alebo `AutoIdKey::column(tenant_id, db_id, table_id, col_id)`; stĺpcová sekvencia zakóduje 31-bitové číslo tabuľky a 32-bitové číslo stĺpca do `seq_id`, systémový identifikátor sa označí najvyšším bitom. `from_raw(tenant_id, db_id, seq_id)` z trojice rozbaľovanej z `SYS_AUTOID` rekonštruuje ten istý kľúč.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` zodpovedajú SQL sekvenciám; `Oid`, `PhysTable`, `Tenant`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` zodpovedajú globálnym identifikačným priestorom klastra.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Pri studenom štarte `step = 8`; ak sa okno vyčerpá v rámci TTL, `step = (step * 2).min(max_step)`.
- Keď TTL vyprší, ale okno nie je vyčerpané, zostávajúce ID sa zahodia: nezkonzumované alebo nečinné dlhšie ako dva TTL sa resetujú na 8; ak je spotreba nad polovicou, krok zostane nezmenený, aby sa predišlo oscilácii okolo prahu; inak sa zmenší o jednu úroveň podľa `used.next_power_of_two()`.
- Každé vyžiadanie sa striktne ohraničí na `type_max - current`, nikdy neprekročí hornú hranicu typu stĺpca; po skutočnom vyčerpaní sa vráti `AutoIdErr::Overflow` so SQLSTATE `22003`.

### Ohraničená keš

- `BoundedAutoIdCache`: sloty `hio_slab::Slab`, invazívny `u32` dvojzoznam a index `ihash::HashMap`; trefa, vloženie aj vyvrhávanie majú složitkosť O(1).
- Registrovaním `hio::try_register_reclaim` sa pri tlake na pamäť odstrihne na polovicu kapacity; `reclaim(target_cnt)` umožňuje proaktívne odstrihanie.
- `sweep_expired(now_ms)` upratuje nečinné okná; `invalidate(key)` / `invalidate_tenant(tenant_id)` / `invalidate_table(tenant_id, db_id, table_id)` slúžia na neplatnosť po DROP a vzdialenej DDL, `clear()` vymaže celú keš.
- Súbežné priradenia pre ten istý horúci kľúč sa cez lokálne `SingleFlight` zlúčia do jedného RPC do úložiska; čakajúci zdieľajú nové okno.

### Hromadové a životný cyklus

- `alloc_batch(key, kind, count, now_ms)`: ak keš má dostatok prebytku, hneď ho rozdelí; ak nie, vezme raz podľa `step.max(count.next_power_of_two()).max(count)`, čím zaručí späť spojitý a striktne rastúci rozsah; pri nedostatočnom type sa vráti `Overflow`, pričom v keši zostávajúce ID sa ponechávajú pre jednoradičnú priradbu.
- `try_rollback_last(key, allocated_id)`: stiahne `next` späť len vtedy, keď dané ID je stále posledná doručená hodnota lokálneho okna – slúži pre opätovné skúsenie pri `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: monotónne posunie úložiskovú hladinu a synchronizuje lokálne okno podľa vrátenej hladiny; po explícitnom `INSERT`, `setval` alebo `RESTART` sa nedeje kolízia. Koniec lokálneho okna sa synchronne zdvihne na hladinu; po dosiahnutí hornice typu sa už neposielajú zbytočné požiadavky do úložiska.

### Úložisko

- Kľúč je `b't' || encode_i64(SYS_AUTOID=133) || b\"_r\" || tenant_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: na `SYS_AUTOID` sa najprv číta a potom zapisuje pri rovnakom `start_ts`; chýbajúce riadky sa overujú pomocou `Assertion::NotExist`, existujúce pomocou `Assertion::Exist`; po konflikte sa opakuje s ohraničeným náhodným odstupom 1–16 ms, maximálne 16 kol; po vyčerpaní sa vráti `40001`.
- `AutoIdStore::fetch_add_budget`: prechádza volajúcu stranu `TimeoutBudget` príkazu do čítania, prebehu a komitovania; na začiatku každého kola sa skontroluje časový limit, po jeho prekročení sa vráti `57014`.
- `MemAutoIdStore`: jednovlákňová pamäťová implementácia pre testovanie a jednonódoý spustenie; `pause_next_fetch()` je deterministické testovacie háčikovanie dostupné len v pamäťovej implementácii.
- `SysIdAllocator`: na rovnakej adaptívnej oknovej keši poskytuje priradenie čísiel tabuľiek, schém, pohľadov, sekvencií, OID, riadkov, GIN dokumentov, GC úloh a DDL zadaní; všetky bezstavové uzly zdieľajú ten istý riadok hladiny.
