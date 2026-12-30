# anydb_index

Sekundarni indeksi, klasterisane vrednosti, vektorski indeksi i onlajn popunjavanje u anydb.

Kodiranje ključ–vrednost strogo je usklađeno sa TiKV 9 `IndexScanExecutor`: jedinstveni klasterisani indeksi upisuju se u `IndexValueForClusteredIndexVersion1`, obični indeksi dodaju ručicu na kraj ključa, PostgreSQL-ovi `NULLS DISTINCT` i `NULLS NOT DISTINCT` imaju determinisanu semantiku. Delimični i izražajni indeksi lokalno se evaluiraju pre upisa, kolone obuhvaćene `INCLUDE` čuvaju se kao lokalne vrednosti koje dekodira `KvScan`, bez prosleđivanja TiKV-u.

Vektorski indeksi obezbeđuju KV tablu susedstva i binarnu postavku `VectorFloat32`, particioniranu po `Mode A` opsegu `[0x04, scope]`, uz podršku za L2, kosinusnu i skalarnu pretragu. Onlajn izgradnja indeksa koristi automatski sa stanjima `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, pri čemu je samo `Public` vidljivo optimizatoru.

## Korišćenje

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

  // Dekodira ključne kolone, kolone iz INCLUDE-a i ručicu, bez vraćanja u tabelu.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfejs

### Ključevi i vrednosti

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` zauzima fiksno osam bajtova; `Common` (uključujući sve Mode A tabele) koristi verzionirano zaglavlje `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: na osnovu `UNIQUE NULLS [NOT] DISTINCT` određuje da li se dodaje ručica i oznaka vrednosti; `IndexSpec::key_of` kodira samo ključ, radi ponovne upotrebe kod brisanja i pokrivačkih indeksa.
- `IndexSpec` pri prvoj upotrebi kešira zajednički prefiks ključa, pa kasniji unosi i dekodiranje više ne proveravaju postavku ponovo.
- `IndexSpec::decode`: vraća ključne kolone, kolone iz INCLUDE-a i ručicu.
- `supports_tikv_index_pushdown`: vraća `false` kada postoje kolone iz INCLUDE-a.

### Delimični i izražajni indeksi

- `ExprPlan`: kompiliše se iz bajtova u direktorijumu pomoću `compile_expr`, ponovo koristeći ravan IR za evaluaciju iz `anydb_expr`.
- `Maintainer::on_update`: kada se predikat promeni između `false/NULL <-> true`, dodaju se ili brišu samo odgovarajući unosi.

### Vektorski indeksi

- `KvHnsw`: opsezi ključeva za susedske redove, vektorske redove, redove grobnice i redove u redu za spajanje; domena Mode A ih prirodno izoluje.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: upisivanje, spajanje, grobnice i pretraga; pretraga na retkoj grafu dopunjuje ograničenim okolinama i ne degradira u potpuno skeniranje svih vektora.
- `KvHnswIndex::with_logical_prefix`: zamenjuje SQL prefiks fizičke tabele logičkim prefiksom pozivaoca, omogućavajući Valkey Search-u i drugim ne-SQL pokretačima da dele istu implementaciju u zasebnim domenima organizacije i otpuštanja.
- `KvHnswIndex::with_hnsw_params`: zadaje vrednosti `M` i `EF_CONSTRUCTION` koje se koriste pri prvom upisu konfiguracionog reda.
- `UpperLayerCache`: keš za čitanje susedskih redova na osnovu `BoundedLru`; pri pogotku se ne vrši dodatno čitanje redova grobnice, a spajanje poništava kešir samo za prepisane ključeve.

### Onlajn popunjavanje

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: na osnovu stanja određuje da li se održavaju upis i brisanje.
- `write_reorg_batch`: u jednoj TiKV transakciji upisuje ograničen broj istorijskih unosa; kada jedanofazno potvrđivanje vrati `one_pc_commit_ts`, procedura se odmah završava bez dodatnog `Commit`. Dvofazno potvrđivanje uzima veću vrednost od `min_commit_ts` i `tso`, a kod neuspeha potvrđivanja zaključavanja se po mogućnosti poništavaju. Unosi nastali degradacijom `NULLS DISTINCT` više ne nose `Assertion::NotExist`, pa ponovljeno popunjavanje neće pogrešno utvrditi konflikt jedinstvenosti.
