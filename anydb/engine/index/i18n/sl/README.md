# anydb_index

Vtorovni indeksi, zgoščene vrednosti, vektorski indeksi in sprotno polnjenje v anydb.

Kodiranje ključev in vrednosti je strogo poravnano s TiKV 9 `IndexScanExecutor`: edinstveni zgoščeni indeks piše v `IndexValueForClusteredIndexVersion1`, navadni indeksi pripnejo ročico na konec ključa; PostgreSQL `NULLS DISTINCT` in `NULLS NOT DISTINCT` imata določeno semantiko. Delni indeksi in izrazni indeksi se lokalno izračunajo pred zapisom, kolone prekryte z `INCLUDE` se shranijo kot lokalne vrednosti, razkoderira jih pa `KvScan`, ne da bi se podtkalo v TiKV.

Vektorski indeks ponuja KV sosedstvo in binarno razporeditev `VectorFloat32`, particionirano po `[0x04, scope]` v Mode A; podpira iskanje po L2, kosinusovem in skalarnem produktu. Sprotna izdelava indeksa uporablja samodejnik stanj `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; le `Public` je viden optimizatorju.

## Uporaba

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

  // Razkodira nazaj na ključne stolpce, INCLUDE stolpce in ročico, brez vrnitve v tabelo.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Vmesnik

### Ključi in vrednosti

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` je fiksno osem bajtov; `Common` (vse tabele Mode A) uporablja verzirano glavo `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: po `UNIQUE NULLS [NOT] DISTINCT` odloči, ali se ročico in oznako vrednosti doda; `IndexSpec::key_of` kodira samo ključ, za ponovno uporabo pri brisanju in prekryteh indekseh.
- `IndexSpec` ob prvi uporabi predpomni skupno predpono ključa; kasnejši vnosi in razkodiranje ne ponavljajo preverjanja razporeditve.
- `IndexSpec::decode`: obnovi ključne stolpce, `INCLUDE` stolpce in ročico.
- `supports_tikv_index_pushdown`: vrne `false`, kadar obstajajo `INCLUDE` stolpci.

### Delni indeksi in izrazni indeksi

- `ExprPlan`: `compile_expr` ga prevede iz bajtov v katalogu, z ponovno uporabo ravnega IR vrednotenja iz `anydb_expr`.
- `Maintainer::on_update`: ko se predikat spremeni med `false/NULL <-> true`, se dodajo ali izbrišejo samo ustrezni vnosi.

### Vektorski indeksi

- `KvHnsw`: razponi ključev za vrstice sosedstva, vektorske vrstice, grobne vrstice in čakalno vrsto za združevanje; obseg Mode A je naravno izoliran.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: zapis, združevanje, grobni in iskanje; iskanje na redki grafu dopolni z omejenim sosedstvom, ne da bi degeneriralo v popolno preiskovanje vseh vektorjev.
- `KvHnswIndex::with_logical_prefix`: zamenja fizično predpono SQL tabele s logično predpono klicevalca, da Valkey Search in drugi ne-SQL motori delijo isto izvedbo v ločenih domenah organizacije in predstavitve.
- `KvHnswIndex::with_hnsw_params`: določi `M` in `EF_CONSTRUCTION`, ki se uporabita ob prvem zapisu konfiguracijske vrstice.
- `UpperLayerCache`: samo za branje predpomnilnik vrstic sosedstva, zgrajen na `BoundedLru`; ob zadetku ne prebere dodatnih grobnih vrstic, združevanje pa osramoti samo izmenjane ključe.

### Sprotno polnjenje

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: po stanju odloči, ali se vzdržujejo zapisi in brisanja.
- `write_reorg_batch`: v eni TiKV transakciji zapiše omejeno število zgodovinskih vnosov; enofazni commit vrne `one_pc_commit_ts`, zato se neposredno konča brez dopolnilnega `Commit`. Dvo fazni commit vzame večjo vrednost med `min_commit_ts` in `tso`, ob neuspešnem commitu pa poskusi odklicati zaklepe. Znižani vnosi `NULLS DISTINCT` ne dodajo več `Assertion::NotExist`, ponovno polnjenje pa ne more napačno zaznati edinstvenega spora.
