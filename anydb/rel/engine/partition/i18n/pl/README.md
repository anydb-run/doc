# anydb_partition

Warstwa deklaratywnego partycjonowania w anydb.

`RANGE`, `LIST`, `HASH` oraz wielopoziomowe podpartycje współdzielą jeden katalog partycji. Każda partycja posiada własny `phys_table_id`, a `DROP PARTITION` niszczy jedynie jeden interwał fizyczny — czas operacji nie zależy od historycznej liczby wierszy.

Odrzucanie partycji nie zależy od `TypePartitionTableScan`, które nie zostało jeszcze zaimplementowane w TiKV: planista najpierw wycina na podstawie predykatów, a następnie rozwija trafione partycje w ograniczony współbieżny `Append`. Routing zakresowy to binarne wyszukiwanie na ciągłych granicach, routing listowy to pojedyncza normalizowana wyszukiwanie krotki, a routing haszowy to pojedyncza operacja modulo.

Przypis `UPDATE` między partycjami, gdy tabela fizyczna źródła i celu się różni, zakazuje jednofazowego commitu — wszystko przechodzi przez jedną transakcję Percolator. Odświeżanie widoków materializowanych oraz inkrementalne utrzymywanie CDC patrz `anydb_ddl`.

## Użycie

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // Przy trafieniu jednej partycji wysyłane jest tylko jedno skanowanie; przy trafieniu dziesiątek tysięcy partycji okno nadal nie przekracza budżetu.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interfejs

### Katalog partycji

- `SchemeCfg`, `PartitionScheme::new`: deklaruje klucze partycjonowania, strategię oraz tożsamość tabeli bazowej; podczas konstrukcji weryfikuje szerokość granic, typy i nachodzenia.
- `PartitionMeta`: nazwa partycji, logiczny numer tabeli, fizyczny numer tabeli, opcjonalne nadpisanie `TierPolicy` oraz stan cyklu życia.
- `PartitionDirectory::route`: routuje do liści partycji według kluczy partycjonowania każdego poziomu, do użycia przez `INSERT`/`UPDATE`.
- `PartitionDirectory::prune`: wycina na podstawie `PartPred`, zwraca listę liści w kolejności zakresowej; partycje `Detached` są automatycznie wykluczane.
- `PartitionDirectory::attach`, `create_default`: przed dodaniem nowej partycji skanuje istniejące wiersze partycji `DEFAULT`; w przypadku trafienia w nowe granice lub jawne partycje odrzuca operację.
- `PartitionDirectory::set_tier_policy`: nadpisuje strategię tabelową na poziomie partycji; partycje `Hash` odrzucają automatyczne warstwowanie oparte na zakresach.
- `begin_detach`, `poll_detach`, `drop_partition`: dwufazowe odłączanie; najpierw odrzuca nowe zapisy i czeka na opróżnienie starych transakcji każdej tabeli fizycznej liści w ramach tej partycji i jej poddrzewa, następnie niszczy te tabele fizyczne — po niepowodzeniu operację można powtórzyć.
- `PartitionDirectory::publication_identity`: gdy `publish_via_partition_root` jest prawdziwe, logiczny numer tabeli bierze wartość z tabeli bazowej, a fizyczny numer tabeli zawsze wskazuje liść partycji.

### Rozgałęzienie i porządkowane wczesne zatrzymanie

- `FanoutBudget`: opakowuje adaptacyjne okno z `kv/flow`; `max_in_flight` wyznacza górny limit współbieżności w jednym oknie.
- `AppendPlan::execute`: skanowanie składane oknami; host wykonuje je współbieżnie wewnątrz okna, liczba okien rośnie liniowo z liczbą partycji, a równocześnie aktywna liczba skanowań pozostaje ograniczona.
- `AppendPlan::execute_stream`: każdą ukończoną stronę natychmiast przekazuje do konsumpcji przez wywołującego, nie przechowując historycznych wierszy partycji; gdy wywołanie zwrotne zwraca `ControlFlow::Break`, zatrzymuje się natychmiast, nie skanując kolejnych partycji, a przy początku każdego okna sprawdza budżet instrukcji.
- `OrderedAppendPlan`: gdy `ORDER BY` zaczyna się od pełnego klucza zakresowego partycjonowania i nie ma pozostałych predykatów filtrujących, skanuje w kolejności partycji z wczesnym zatrzymaniem; partycje domyślne, strategie niezakresowe lub nieprzypasowane sortowanie automatycznie wycofują do zwykłego `Append`. Nieprzewidziane zużycie krótkiej strony jest traktowane jako naruszenie przez hosta.

### Przenoszenie wierszy między partycjami

- `MovePlan`: ścieżka źródło/cel, dwupoziomowe klucze partycjonowania, stary i nowy wiersz wraz z pozycjami indeksów oraz ograniczenia unikalności wymagające ponownej weryfikacji.
- `move_row`: blokuje stary wiersz i weryfikuje zgodność jego wartości ze starym wierszem w planie, usuwa stary wiersz i pozycje indeksów, weryfikuje granice celu oraz ograniczenia unikalności, wstawia nowy wiersz i pozycje indeksów, wywołuje `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` oraz `RETURNING` w kolejności PostgreSQL; zdarzenie `BEFORE UPDATE` niesie jednocześnie wartości OLD i NEW. Przy niezgodności zablokowanej wartości zwraca `40001`, aby uniknąć przeniesienia wiersza już zmodyfikowanego równolegle.
- Gdy tabela fizyczna źródła i celu się różni, `MoveTxnReq::forbid_one_pc` jest zawsze prawdziwy; gdy backend zwróci jednofazowy commit, zgłaszany jest błąd.
- `MoveHost`: rola hosta `!Send` w transakcji — blokada, odczyt/zapis wierszy i indeksów, wykrywanie unikalności, triggerów.
