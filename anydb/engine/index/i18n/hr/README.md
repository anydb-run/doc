# anydb_index

Sekundarni indeksi, vrijednosti klastera, vektorski indeksi i online ponovno popunjavanje u anydb-u.

Kodiranje ključeva i vrijednosti strogo je usklađeno s TiKV-ovim `IndexScanExecutor`-om u verziji 9: jedinstveni klasterirani indeksi zapisuju se u `IndexValueForClusteredIndexVersion1`, dok se kod običnih indeksa ručka dodaje na kraj ključa; PostgreSQL-ovi `NULLS DISTINCT` i `NULLS NOT DISTINCT` imaju jasno definirane semantike. Djelomični indeksi i indeksi izraza lokalno se evaluiraju prije upisa, a stupci obuhvaćeni `INCLUDE`-om pohranjuju se kao lokalne vrijednosti koje dekodira `KvScan` bez proslijeđivanja TiKV-u.

Vektorski indeksi nude KV susjedstvenu tablicu i binarni format `VectorFloat32`, s particioniranjem prema `[0x04, scope]` u načinu A te podržavaju L2, kosinusnu sličnost i skalarni produkt. Online izgradnja indeksa koristi stanični automat `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, pri čemu je indeks optimizatoru vidljiv tek u stanju `Public`.

## Korištenje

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

  // Dekodirajte ključne stupce, stupce INCLUDE i ručku bez povratka na tablicu.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Sučelja

### Ključevi i vrijednosti

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: fiksni osam bajtova `Int`; `Common` (koji obuhvaća sve Mode A tablice) koristi verzionirani zaglavlje `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: prema `UNIQUE NULLS [NOT] DISTINCT` odlučuje hoće li se dodati ručka i oznaka vrijednosti; `IndexSpec::key_of` kodira samo ključ, za ponovnu uporabu pri brisanju i pokrivajućim indeksima.
- `IndexSpec` pri prvoj uporabi predmemorira zajednički prefiks ključa; kod naknadnih stavki i dekodiranja raspored se više ne provjerava iznova.
- `IndexSpec::decode`: obnavlja ključne stupce, stupce `INCLUDE` i ručku.
- `supports_tikv_index_pushdown`: ako postoje stupci `INCLUDE`, vraća `false`.

### Djelomični indeksi i indeksi izraza

- `ExprPlan`: kompilira se iz bajtova u direktoriju pomoću `compile_expr`, s ponovnom uporabom evaluacije ravnog IR-a iz `anydb_expr`.
- `Maintainer::on_update`: kada se predikat promijeni između `false/NULL <-> true`, dodaju se ili brišu samo odgovarajuće stavke.

### Vektorski indeksi

- `KvHnsw`: rasponi ključeva za susjedne retke, vektorske retke, retke s oznakom groba i red čekanja za spajanje; domene načina A prirodno su izolirane.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: upis, spajanje, označavanje grobova i pretraživanje; pretraživanje na rijetkom grafu dopunjava se ograničenim susjedstvom te se ne degradira u potpuno skeniranje svih vektora.
- `KvHnswIndex::with_logical_prefix`: zamjenjuje SQL prefiks fizičke tablice logičkim prefiksom pozivatelja, omogućujući Valkey Searchu i drugim mehanizmima koji nisu SQL da u zasebnim organizacijskim i područjima recikliranja koriste istu implementaciju.
- `KvHnswIndex::with_hnsw_params`: određuje `M` i `EF_CONSTRUCTION` koji se koriste pri prvom upisu konfiguracijskog retka.
- `UpperLayerCache`: predmemorija susjednih retaka samo za čitanje, zasnovana na `BoundedLru`; pri pogodku se dodatno ne čitaju retci s oznakom groba, a spajanje invalidira samo prepisane ključeve.

### Online ponovno popunjavanje

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: prema stanju odlučuju hoće li se održavati upisi i brisanja.
- `write_reorg_batch`: u jednoj TiKV transakciji upisuje ograničenu količinu povijesnih stavki; ako jednofazna predaja vrati `one_pc_commit_ts`, postupak se izravno završava bez dodatnog `Commit`. Kod dvofazne predaje uzima se veća vrijednost od `min_commit_ts` i `tso`, a pri neuspjeloj predaji zaključavanja se nastoje povući. Stavke degradirane iz `NULLS DISTINCT` više ne nose `Assertion::NotExist`, pa ponovljeno ponovno popunjavanje neće pogrešno protumačiti sukob jedinstvenosti.
