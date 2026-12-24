# anydb_index

Indeksi dytësor, vlerat e grupuara, indekset vektoriale dhe mbushja e pasme në linjë e anydb.

Kodimi i çelësit-vlerë përputhet rreptësisht me `IndexScanExecutor` të TiKV 9: indeksi i vetëm i grupuar shkruhet në `IndexValueForClusteredIndexVersion1`, indekset e zakonshme shtojnë dorezën në fund të çelësit; si `NULLS DISTINCT` ashtu edhe `NULLS NOT DISTINCT` të PostgreSQL kanë semantika të përcaktuara. Indekset e pjesshme dhe ato me shprehje vlerësohen lokalisht përpara shkrimit; kolonat e mbuluara nga `INCLUDE` ruhen si vlera lokale dhe dekodohen nga `KvScan`, pa u shtyrë drejt TiKV.

Indeksi vektorial ofron tabelën fqinjësi KV dhe formatin binar `VectorFloat32`, i ndarë sipas Mode A me `[0x04, scope]`, dhe mbështet kërkimin me L2, ko-sinus dhe produkt skalar. Ndërtimi në linjë përdor makinën e gjendjeve `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; vetëm gjendja `Public` është e dukshme për optimizuesin.

## Përdorimi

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

  // Dekodimi i kolonave të çelësit, kolonave INCLUDE dhe dorezave, pa nevojë për kthim në tabelë.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfaqet

### Çelësi dhe vlera

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` me tetë bajte fikse; `Common` (përfshirë të gjitha tabelat Mode A) përdor kokën e versionuar `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: vendos nëse shtohet doreza dhe shenja e vlerës sipas `UNIQUE NULLS [NOT] DISTINCT`; `IndexSpec::key_of` kodon vetëm çelësin, për ripërdorim nga fshirja dhe indekset e mbulimit.
- Në përdorimin e parë, `IndexSpec` ruaj parafiksin e përbashkët të çelësit në kosh, kështu që hyrjet dhe dekodimet e mëvonshme nuk e verifikojnë më përsëri strukturën.
- `IndexSpec::decode`: rikthen kolonat e çelësit, kolonat `INCLUDE` dhe dorezën.
- `supports_tikv_index_pushdown`: kthen `false` kur ekzistojnë kolona `INCLUDE`.

### Indekset e pjesshme dhe me shprehje

- `ExprPlan`: kompileton nga bajtet në katalogun me `compile_expr`, duke ripërdorur vlerësimin e IR të sheshtë të `anydb_expr`.
- `Maintainer::on_update`: kur predikati ndryshon midis `false/NULL <-> true`, shton ose fshin vetëm hyrjet përkatëse.

### Indekset vektoriale

- `KvHnsw`: intervalet e çelësave për rreshtat fqinjë, rreshtat vektorialë, rreshtat e varreve dhe radhën e prurjeve për bashkim; domene e Mode A i izolon ato natyrshëm.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: shkrim, bashkim, shenjë varri dhe kërkim; kërkimi plotësohet në grafin rrallë me fqinjësi të kufizuara, duke mos u degjeneruar në skanim të plotë vektorial.
- `KvHnswIndex::with_logical_prefix`: zëvendëson parafiksin fizik të tabelës SQL me parafiksin logjik të thirrësit, duke lejuar që motorë josl si Valkey Search të përdorin të njëjtën implementim në organizime dhe fusha të veçanta riciklimi.
- `KvHnswIndex::with_hnsw_params`: përcakton `M` dhe `EF_CONSTRUCTION` që përdoren kur shkruhet për herë të parë rreshti i konfigurimit.
- `UpperLayerCache`: koshë vetëm-leximi për rreshtat fqinjë, e bazuar në `BoundedLru`; kur ka goditje, nuk lexon rreshta shtesë varresh, ndërsa bashkimi çaktivizon vetëm çelësat e ndryshuar.

### Mbushja e pasme në linjë

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: vendosin nëse mirëmbahen shkrimet dhe fshirjet sipas gjendjes.
- `write_reorg_batch`: shkruan brenda një transaksioni TiKV një numër të kufizuar hyrjesh historike; kur dërgimi me një fazë kthen `one_pc_commit_ts`, përfundon drejtpërdrejt pa dërguar `Commit` shtesë. Dërgimi me dy faza merr vlerën më të madhe midis `min_commit_ts` dhe `tso`; në dështim të dërgimit, përpiqet të rikthejë kyçet. Hyrjet e degraduara nga `NULLS DISTINCT` nuk bashkëngjiten më me `Assertion::NotExist`, kështu që mbushja e dyfishte nuk gjykon gabimisht konflikt unikësie.
