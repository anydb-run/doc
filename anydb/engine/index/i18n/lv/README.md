# anydb_index

anydb otršķirīgie indeksi, klasterizētās vērtības, vektora indeksi un tiešsaistes aizpildīšana.

Atslēgu un vērtību kodēšana stingri saskaņota ar TiKV 9 `IndexScanExecutor`: unikālie klasterizētie indeksi raksta `IndexValueForClusteredIndexVersion1`, parastie indeksi pievieno rokturi pie atslēgas gala, PostgreSQL `NULLS DISTINCT` un `NULLS NOT DISTINCT` abiem ir noteikta semantika. Daļējie indeksi un izteiksmju indeksi tiek novērtēti vietēji pirms rakstīšanas, `INCLUDE` pārklājuma kolonnas saglabā vietējās vērtībās, un `KvScan` tās atkodē, nepārsūdot uz TiKV.

Vektora indeksi sniedz KV kaimiņu sarakstus un `VectorFloat32` bināro izkārtojumu, izplatīti pēc Mode A `[0x04, scope]` partīcijām, atbalsta L2, kosīna un iekšējā reizinājuma meklēšanu. Tiešsaistes indeksu izveidošanā izmantots `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` stāvokļu automāts, tikai `Public` ir redzams optimizatoram.

## Lietošana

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

  // Atkodē atpakaļ uz atslēgas kolonnām, INCLUDE kolonnām un rokturi, nav nepieciešams atgriezties pie tabulas.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfeiss

### Atslēgas un vērtības

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` fiksāsi astoņi okteti; `Common` (ieskaitot visas Mode A tabulas) izmanto verzijas galviņu `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: pēc `UNIQUE NULLS [NOT] DISTINCT` nosaka, vai pievienot rokturi un vērtības marķieri; `IndexSpec::key_of` kodē tikai atslēgu, lai to atkārtoti izmantotu dzēšanai un pārklājuma indeksiem.
- `IndexSpec` pirmreizējā lietojumā kešos kopīgo atslēgas prefiksu, turpmākie ieraksti un atkodēšana vairs nedubults pārbauda izkārtojumu.
- `IndexSpec::decode`: atgriež atslēgas kolonnas, `INCLUDE` kolonnas un rokturi.
- `supports_tikv_index_pushdown`: ja pastāv `INCLUDE` kolonnas, atgriež `false`.

### Daļējie indeksi un izteiksmju indeksi

- `ExprPlan`: kompilēts ar `compile_expr` no kataloga bajaniem, atkārtoti izmanto `anydb_expr` plakano IR novērtēšanu.
- `Maintainer::on_update`: kad predikāts mainās starp `false/NULL <-> true`, tiek pievienoti vai dzēsti tikai atbilstošie ieraksti.

### Vektora indeksi

- `KvHnsw`: kaimiņu rindu, vektora rindu, kapu atzīmes rindu un saplūšanas rindkopas atslēgu intervāli; Mode A darbības joma nodrošina dabisku izolāciju.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: rakstīšana, saplūšana, kapu atzīmes un meklēšana; meklēšana retajā grafā lieto robežotu kaimiņu paplašināšanu, neatrisinās uz pilnu vektora skenēšanu.
- `KvHnswIndex::with_logical_prefix`: aizvieto SQL fizisko tabulas prefiksu ar izsaucēja loģisko prefiksu, lai Valkey Search un citi nesql mehānismi neatkarīgās organizācijas un atpogušanas jomās varētu koplietot to pašu implementāciju.
- `KvHnswIndex::with_hnsw_params`: nosaka `M` un `EF_CONSTRUCTION`, kas tiek izmantoti, pirmo reizi rakstot konfigurācijas rindiņu.
- `UpperLayerCache`: kaimiņu rindu lasīšanas tikai kešatmiņa uz `BoundedLru` pamata; trefitas rindas papildus nenieš, saplūšana nederina tikai pārrakstītās atslēgas.

### Tiešsaistes aizpildīšana

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: pēc stāvokļa nosaka, vai uztur rakstīšanu un dzēšanu.
- `write_reorg_batch`: viena TiKV transakcijā raksta robežotu skaitu vēsturisko ierakstu; ja vienās fāzes apstiprinājums atgriež `one_pc_commit_ts`, tas tūlīt beidzas, nesūtot papildus `Commit`. Divu fāžu apstiprinājums ņem lielāko no `min_commit_ts` un `tso`, un apstiprinājuma kļūdas gadījumā mēģina atgriezt blokus. `NULLS DISTINCT` degradētiem ierakstiem vairs netiek pievienots `Assertion::NotExist`, dubulta aizpildīšana nedod viltus unikāluma konfliktus.
