# anydb_index

Indeksy drugiego poziomu, wartości klastrowe, indeksy wektorowe i online'owe uzupełnianie w anydb.

Kodowanie klucz-wartość jest ściśle zgodne z `IndexScanExecutor` w TiKV 9: unikalne indeksy klastrowe są zapisywane jako `IndexValueForClusteredIndexVersion1`, a w przypadku indeksów zwykłych do końca klucza dołączany jest uchwyt. Zarówno `NULLS DISTINCT`, jak i `NULLS NOT DISTINCT` w PostgreSQL mają określoną semantykę. Indeksy częściowe i oparte na wyrażeniach są lokalnie ewaluowane przed zapisem; kolumny pokrywane przez `INCLUDE` są przechowywane jako lokalne wartości i dekodowane przez `KvScan`, bez przekazywania ich do TiKV.

Indeksy wektorowe udostępniają tablicę sąsiedztwa KV oraz binarny układ `VectorFloat32`, partycjonowane według `[0x04, scope]` w Mode A, z obsługą wyszukiwania L2, kosinusowego i iloczynu skalarnego. Online'owe tworzenie indeksu wykorzystuje maszynę stanów `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; tylko stan `Public` jest widoczny dla optymalizatora.

## Użycie

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Dekodowanie kolumn kluczowych, kolumn INCLUDE oraz uchwytu bez konieczności odpytywania tabeli.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfejs

### Klucz i wartość

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` – stałe osiem bajtów; `Common` (obejmujące wszystkie tablice Mode A) używa nagłówka wersjonowanego `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: w oparciu o `UNIQUE NULLS [NOT] DISTINCT` decyduje, czy dołączyć uchwyt oraz znacznik wartości; `IndexSpec::key_of` koduje wyłącznie klucz, co umożliwia ponowne wykorzystanie przy usuwaniu i indeksach nadpisywujących.
- `IndexSpec` przy pierwszym użyciu buforuje wspólny prefiks klucza; kolejne wpisy i dekodowanie nie weryfikują ponownie układu.
- `IndexSpec::decode`: odtwarza kolumny kluczowe, kolumny `INCLUDE` oraz uchwyt.
- `supports_tikv_index_pushdown`: zwraca `false`, gdy występują kolumny `INCLUDE`.

### Indeksy częściowe i oparte na wyrażeniach

- `ExprPlan`: kompilowany przez `compile_expr` z bajtów przechowywanych w katalogu, z ponownym wykorzystaniem płaskiej IR do ewaluacji z `anydb_expr`.
- `Maintainer::on_update`: gdy predykat zmienia się między `false/NULL <-> true`, dodawane lub usuwane są jedynie odpowiadające wpisy.

### Indeksy wektorowe

- `KvHnsw`: zakresy kluczy dla wierszy sąsiedztwa, wierszy wektorowych, wierszy-maceg oraz kolejki do scalenia; zakresy Mode A zapewniają naturalną izolację.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: operacje zapisu, scalania, oznaczania maceg i wyszukiwania; wyszukiwanie uzupełnia wyniki w rzadkim grafie za pomocą ograniczonego sąsiedztwa, nie degenerując się do pełnego skanowania wektorów.
- `KvHnswIndex::with_logical_prefix`: zastępuje prefiks fizycznej tabeli SQL prefiksem logicznym podanym przez wywołującego, umożliwiając silnikom spoza SQL, takim jak Valkey Search, współdzielenie tej samej implementacji w ramach niezależnych organizacji i domen odzyskiwania.
- `KvHnswIndex::with_hnsw_params`: określa wartości `M` i `EF_CONSTRUCTION` używane przy pierwszym zapisie wiersza konfiguracji.
- `UpperLayerCache`: bufor tylko do odczytu wierszy sąsiedztwa oparty na `BoundedLru`; przy trafieniu nie odczytuje dodatkowych wierszy-maceg, a scalanie unieważnia jedynie zmienione klucze.

### Online'owe uzupełnianie

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: w zależności od stanu decydują, czy utrzymywać operacje zapisu i usuwania.
- `write_reorg_batch`: w ramach jednej transakcji TiKV zapisuje ograniczoną liczbę historycznych wpisów; gdy w pierwszej fazie zatwierdzenia zwrócony zostanie `one_pc_commit_ts`, operacja kończy się bezpośrednio bez wysyłania `Commit`. W przypadku zatwierdzania dwufazowego wybierana jest większa wartość spośród `min_commit_ts` i `tso`; w razie niepowodzenia zatwierdzenia podejmowana jest próba wycofania blokad. Wpisom z degradacją `NULLS DISTINCT` nie jest już dołączane `Assertion::NotExist`, a wielokrotne uzupełnianie nie zostanie błędnie zinterpretowane jako naruszenie unikalności.
