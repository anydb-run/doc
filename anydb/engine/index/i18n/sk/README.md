# anydb_index

Sekundárne indexy, hodnoty zhlukovania, vektorové indexy a online spätné zapĺňanie v anydb.

Kódovanie kľúčov a hodnôt je prísne zarovnané s TiKV 9 `IndexScanExecutor`: jedinečný zhlukovaný index zapisuje do `IndexValueForClusteredIndexVersion1`, bežné indexy pripájajú handle na koniec kľúča a PostgreSQL má jednoznačnú sémantiku pre `NULLS DISTINCT` aj `NULLS NOT DISTINCT`. Čiastkové a výrazové indexy sa pred zápisom vyhodnocujú lokálne; stĺpce pokryté `INCLUDE` sa ukladajú ako lokálne hodnoty, ktoré dekóduje `KvScan` a neposúva ich do TiKV.

Vektorové indexy poskytujú KV susednostnú tabuľku a binárne rozloženie `VectorFloat32`, pričom sa podľa režimu A delia pomocou `[0x04, scope]` a podporujú vyhľadávanie podľa L2, kosínusovej podobnosti a skalárneho súčinu. Online vytváranie indexu používa stavový automat `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, pričom pre optimalizátor je viditeľný iba stav `Public`.

## Použitie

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

  // Dekóduje kľúčové stĺpce, stĺpce INCLUDE a handle bez potreby návratu do tabuľky.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Rozhrania

### Kľúče a hodnoty

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: pevných osem bajtov `Int`; `Common` (vrátane všetkých tabuliek režimu A) používa verziovaný hlavičkový formát `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: podľa `UNIQUE NULLS [NOT] DISTINCT` rozhoduje, či sa má pridať handle a značka hodnoty; `IndexSpec::key_of` kóduje iba kľúč, aby ho bolo možné opätovne použiť pri odstraňovaní a prepisovaní indexu.
- `IndexSpec` si pri prvom použití vyrovná do medzipamäte zdieľanú predponu kľúča, takže pri ďalších položkách a dekódovaní už nie je potrebné opakovane overovať rozloženie.
- `IndexSpec::decode`: obnovuje kľúčové stĺpce, stĺpce `INCLUDE` a handle.
- `supports_tikv_index_pushdown`: v prítomnosti stĺpcov `INCLUDE` vracia `false`.

### Čiastkové a výrazové indexy

- `ExprPlan`: kompiluje sa pomocou `compile_expr` z bajtov v adresári a opätovne využíva vyhodnocovanie plochého IR z `anydb_expr`.
- `Maintainer::on_update`: keď sa predikat zmení medzi `false/NULL <-> true`, pridá alebo odstráni iba príslušnú položku.

### Vektorové indexy

- `KvHnsw`: kľúčové intervaly pre susedné riadky, vektorové riadky, riadky hrobov a čakajúce rady na zlúčenie; rozsahy režimu A ich prirodzene izolujú.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: zápis, zlúčenie, označenie hrobu a vyhľadávanie; pri vyhľadávaní sa na riedkom grafe dopĺňa ohraničená susednosť, takže sa nespustí úplné skenovanie všetkých vektorov.
- `KvHnswIndex::with_logical_prefix`: nahrádza SQL fyzickú predponu tabuľky logickou predponou volajúceho, aby mohli nespoj SQL enginy, napríklad Valkey Search, používať rovnakú implementáciu v samostatne organizovaných oblastiach a oblastiach recyklácie.
- `KvHnswIndex::with_hnsw_params`: určuje hodnoty `M` a `EF_CONSTRUCTION` použité pri prvom zápise konfiguračného riadka.
- `UpperLayerCache`: iba na čítanie vyrovnávacia pamäť susedných riadkov založená na `BoundedLru`; pri zásahu do medzipamäte sa riadky hrobov navyše nečítajú a pri zlúčení sa zneplatnia iba kľúče, ktoré boli prepísané.

### Online spätné zapĺňanie

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: podľa aktuálneho stavu rozhodujú, či sa majú spracovávať zápisy a odstránenia.
- `write_reorg_batch`: v rámci jednej transakcie TiKV zapíše ohraničené množstvo historických položiek; ak prvá fáza odoslania vráti `one_pc_commit_ts`, proces sa ukončí bez dodatočného odoslania `Commit`. Pri dvojfasovom odoslaní sa vezme väčšia hodnota z `min_commit_ts` a `tso`; pri zlyhaní odoslania sa pokúsi čo najlepšie odvolať zámky. Položky po degradácii `NULLS DISTINCT` už neobsahujú `Assertion::NotExist` a opakované spätné zapĺňanie preto nesprávne nezaznamená konflikt jedinečnosti.
