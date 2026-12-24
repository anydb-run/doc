# anydb_autoid

Adaptacyjne przydzielanie identyfikatorów auto-increment w anydb oraz ograniczone okno pamięci.

Każda sekwencja przechowuje w pamięci zakres już pobranych identyfikatorów, dzięki czemu zwykłe operacje INSERT nie wymagają kontaktu z TiKV; dopiero po wyczerpaniu okna następuje jednorazowa aktualizacja warunkowa w celu pobrania kolejnego zakresu. Rozmiar kroku startuje od 8; jeśli wyczerpie się w ciągu 1 minuty, jest podwajany, a po upływie czasu bezczynności zmniejszany według faktycznego zużycia. Dzięki temu masowe wstawiania zachowują niewielką liczbę wywołań RPC, a luki po ponownym uruchomieniu lub usunięciu są minimalne.

Okna są przechowywane w buforze LRU o stałej pojemności, a na pojedynczym rdzeniu może stale przebywać maksymalnie `65536` sekwencji, dlatego wzrost liczby organizacji nie zwiększa zużycia pamięci sterty.

## Użycie

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Przy ponawianiu po konflikcie ostatni niezużyty identyfikator jest odzyskiwany w miejscu, bez pozostawiania luk.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Wielowierszowy INSERT pobiera ciągły zakres za jednym razem.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` jest przekazywane przez wywołującego, co w testach pozwala precyzyjnie kontrolować granice TTL; w środowisku produkcyjnym stosowany jest monotoniczny zegar milisekundowy.

## Interfejs

### Okno i rozmiar kroku

- `AutoIdKey`: konstruowany przez `AutoIdKey::system(kind, org_id, db_id)` lub `AutoIdKey::column(org_id, db_id, table_id, col_id)`; sekwencja kolumny koduje 31-bitowy numer tabeli oraz 32-bitowy numer kolumny w `seq_id`, a pole identyfikatora systemowego jest oznaczane najwyższym bitem. `from_raw(org_id, db_id, seq_id)` odtwarza ten sam klucz na podstawie trójki wartości odczytanej z `SYS_AUTOID`.
- `AutoIdKind`: `Int2` / `Int4` / `Int8` odpowiadają sekwencjom SQL; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` odpowiadają globalnym identyfikatorom klastra.
- `AutoIdCfg`: `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Przy pierwszym uruchomieniu `step = 8`; jeśli okno wyczerpie się w okresie TTL, to `step = (step * 2).min(max_step)`.
- Gdy TTL wygaśnie, ale okno nie zostanie wyczerpane, pozostałe identyfikatory są odrzucane: niezużyte lub pozostawione bezczynnie na czas dłuższy niż dwa TTL są resetowane do 8; jeśli zużyto ponad połowę, zachowuje się dotychczasowy rozmiar kroku, aby uniknąć oscylacji w okolicy progu; w przeciwnym razie rozmiar jest zmniejszany o jeden poziom zgodnie z `used.next_power_of_two()`.
- Każde pobieranie jest ograniczane przez `type_max - current`, nigdy nie przekraczając górnej granicy typu kolumny; przy rzeczywistym wyczerpaniu zwracany jest `AutoIdErr::Overflow`, a SQLSTATE wynosi `22003`.

### Ograniczona pamięć podręczna

- `BoundedAutoIdCache`: sloty `hio_slab::Slab`, inwazyjna dwustronna lista `u32` oraz indeks `ihash::HashMap`; trafienie, wstawienie i usunięcie mają złożoność O(1).
- Rejestrowany jest `hio::try_register_reclaim`, który przy presji pamięci redukuje pojemność do połowy; `reclaim(target_cnt)` umożliwia ręczne cięcie.
- `sweep_expired(now_ms)` usuwa nieaktywne okna; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` służą do unieważniania po operacjach DROP oraz zdalnych operacjach DDL, a `clear()` czyści całą pamięć podręczną.
- Równoległe przydziały dla tego samego gorącego klucza są łączone lokalnie przez `SingleFlight` w jedno wywołanie RPC do magazynu; oczekujące wątki współdzielą nowe okno.

### Operacje masowe i cykl życia

- `alloc_batch(key, kind, count, now_ms)`: jeśli w pamięci podręcznej pozostaje wystarczająca liczba identyfikatorów, są one bezpośrednio dzielone; w przeciwnym razie za jednym razem pobierany jest zakres o rozmiarze `step.max(count.next_power_of_two()).max(count)`, co gwarantuje zwrócenie ciągłego i ściśle rosnącego zakresu; przy braku miejsca w ramach typu zwracany jest `Overflow`, a pozostałe w pamięci podręcznej identyfikatory są zachowywane do przydziałów pojedynczych wierszy.
- `try_rollback_last(key, allocated_id)`: cofa `next` tylko wtedy, gdy dany identyfikator jest nadal ostatnią dostarczoną wartością w lokalnym oknie; służy do ponawiania prób w ramach `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)`: monotonicznie podnosi poziom wodny w magazynie i synchronizuje lokalne okno z zwróconym poziomem; po jawnym `INSERT`, `setval` lub `RESTART` nie dochodzi do kolizji. Koniec lokalnego okna jest podnoszony do poziomu wodnego, a po osiągnięciu górnej granicy typu nie są już wysyłane bezcelowe żądania do magazynu.

### Magazyn

- Klucz ma postać `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore`: na kluczu `SYS_AUTOID` najpierw odczytuje, a następnie zapisuje przy tym samym `start_ts`; dla brakującego wiersza używa `Assertion::NotExist`, a dla istniejącego — `Assertion::Exist`; po konflikcie ponawia próbę z ograniczonym opóźnieniem od 1 do 16 milisekund, maksymalnie przez 16 rund; po wyczerpaniu limitu zwraca `40001`.
- `AutoIdStore::fetch_add_budget`: przekazuje `TimeoutBudget` instrukcji wywołującego do odczytu, wstępnego zapisu i zatwierdzenia; przed każdą rundą sprawdza limit czasu, a w przypadku przekroczenia zwraca `57014`.
- `MemAutoIdStore`: jednowątkowa implementacja w pamięci, przeznaczona do testów i działania na pojedynczej maszynie; `pause_next_fetch()` to deterministyczny hak testowy udostępniany wyłącznie przez implementację pamięciową.
- `SysIdAllocator`: na bazie tej samej adaptacyjnej pamięci podręcznej okien zapewnia przydziały numerów tabel, schematów, widoków, sekwencji, OID, numerów wierszy, dokumentów GIN, zadań GC i zadań DDL; wszystkie węzły bezstanowe współdzielą ten sam wiersz poziomu wodnego.
