# anydb_index

Sekundární indexy, hodnoty shlukování, vektorové indexy a online zpětné zaplnění v anydb.

Kódování klíčů a hodnot je striktně sladěno s TiKV 9 `IndexScanExecutor`: jedinečný shlukovaný index zapisuje do `IndexValueForClusteredIndexVersion1`, běžné indexy přidávají handle na konec klíče a PostgreSQL má pro `NULLS DISTINCT` i `NULLS NOT DISTINCT` jednoznačně definovaný význam. Částečné a výrazové indexy se před zápisem vyhodnocují lokálně; sloupce pokryté `INCLUDE` se ukládají jako lokální hodnoty a `KvScan` je dekóduje, aniž by je propouštěl do TiKV.

Vektorové indexy poskytují KV sousednostní tabulku a binární rozložení `VectorFloat32`, rozdělené podle `[0x04, scope]` v režimu A, s podporou vyhledávání pomocí L2, kosinové podobnosti a skalárního součinu. Online tvorba indexu používá stavový automat `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, přičemž pro optimalizátor je viditelný pouze stav `Public`.

## Použití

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

  // Dekóduje klíčové sloupce, sloupce INCLUDE a handle bez nutnosti zpětného vyhledání v tabulce.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Rozhraní

### Klíče a hodnoty

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: pevně osm bajtů typu `Int`; `Common` (zahrnující všechny tabulky režimu A) používá verzovanou hlavičku `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: podle `UNIQUE NULLS [NOT] DISTINCT` rozhoduje, zda se přidá handle a značka hodnoty; `IndexSpec::key_of` kóduje pouze klíč a slouží k opětovnému použití při odstraňování a přepisování indexů.
- `IndexSpec` si při prvním použití uloží do mezipaměti společnou předponu klíče, takže následující položky a dekódování již nemusí znovu ověřovat rozložení.
- `IndexSpec::decode`: obnovuje klíčové sloupce, sloupce `INCLUDE` a handle.
- `supports_tikv_index_pushdown`: v přítomnosti sloupců `INCLUDE` vrací `false`.

### Částečné a výrazové indexy

- `ExprPlan`: kompiluje `compile_expr` z bajtů uložených v adresáři a znovu využívá vyhodnocení plochého IR z `anydb_expr`.
- `Maintainer::on_update`: když se predikát změní mezi `false/NULL <-> true`, přidá nebo odstraní pouze odpovídající položku.

### Vektorové indexy

- `KvHnsw`: klíčové intervaly pro sousední řádky, řádky vektorů, řádky náhrobků a frontu čekající na sloučení; rozsahy režimu A jsou přirozeně izolovány.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: zápis, sloučení, náhrobky a vyhledávání; vyhledávání na řídkém grafu doplňuje omezenou okolí, takže se nepromění v úplné skenování všech vektorů.
- `KvHnswIndex::with_logical_prefix`: nahrazuje fyzickou předponu tabulky SQL logickou předponou volajícího kódu, což umožňuje ne-SQL enginům, například Valkey Search, používat stejnou implementaci v oddělených organizacích a oblastech recyklace.
- `KvHnswIndex::with_hnsw_params`: určuje hodnoty `M` a `EF_CONSTRUCTION` použité při prvním zápisu konfiguračního řádku.
- `UpperLayerCache`: pouze pro čtení mezipaměť sousedních řádků založená na `BoundedLru`; při zásahu do mezipaměti se nečte navíc řádky náhrobků a při sloučení se znehodnotí pouze přepsané klíče.

### Online zpětné zaplnění

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: podle stavu rozhodují, zda mají udržovat zápisy a odstraňování.
- `write_reorg_batch`: v rámci jedné transakce TiKV zapíše omezené množství historických položek; pokud první fáze odeslání vrátí `one_pc_commit_ts`, proces přímo skončí a další `Commit` se nepošle. Při dvouskupinovém odesílání se vezme větší z hodnot `min_commit_ts` a `tso`; při selhání odeslání se pokusí co nejúplněji odvolat zámky. Položky degradované z `NULLS DISTINCT` již neobsahují `Assertion::NotExist` a opakované zpětné zaplnění proto nesprávně neoznačí konflikt jedinečnosti.
