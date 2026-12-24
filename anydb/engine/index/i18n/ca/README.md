# anydb_index

Índexs secundaris, valors de clúster, índexs vectorials i replena en línia d'anydb.

La codificació de clau-valor s'ha aliniat estrictament amb el `IndexScanExecutor` de TiKV 9: un índex únic de clúster escriu a `IndexValueForClusteredIndexVersion1`, un índex normal appenda el manejador al final de la clau, i tant `NULLS DISTINCT` com `NULLS NOT DISTINCT` de PostgreSQL tenen una semàntica ben definida. Els índexs parcials i d'expressió s'avaluen localment abans d'escriure; les columnes de recobriment `INCLUDE` s'emmagatzemen com a valors locals i es decodifiquen mitjançant `KvScan`, sense fer pushdown a TiKV.

Els índexs vectorials proporcionen una taula d'adjacència KV i el disposició binària de `VectorFloat32`, particionats segons `[0x04, scope]` del Mode A, amb suport per a cerca per L2, cosinus i producte intern. La creació d'índex en línia utilitza un automà d'estats `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`; només `Public` és visible per a l'optimitzador.

## Ús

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

  // Desxifra cap a les columnes de clau, les columnes INCLUDE i el manejador, sense necessitat de tornar a la taula.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfície

### Claus i valors

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` fixat a vuit bytes; `Common` (que inclou totes les taules del Mode A) utilitza una capçalera versionada `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: decideix segons `UNIQUE NULLS [NOT] DISTINCT` si s'ha d'adjudicar el manejador i el marcador de valor; `IndexSpec::key_of` només codifica la clau, per a reutilitzar-la en supressions i índexs de recobriment.
- `IndexSpec` en cachea el prefix de clau compartit en el primer ús; les entrades subssequents i la decodificació no tornen a validar l'esquema.
- `IndexSpec::decode`: restaura les columnes de clau, les columnes `INCLUDE` i el manejador.
- `supports_tikv_index_pushdown`: retorna `false` quan hi ha columnes `INCLUDE`.

### Índexs parcials i d'expressió

- `ExprPlan`: es compila des dels bytes del catàleg mitjançant `compile_expr`; reutilitza l'avaluació d'IR aplanada de `anydb_expr`.
- `Maintainer::on_update`: quan el predicat canvia entre `false/NULL <-> true`, només s'afegeixen o suprimixen les entrades corresponents.

### Índexs vectorials

- `KvHnsw`: intervals de claus per a files d'adjacència, files de vectors, files de tombstone i cues pendents de fusió; l'abast del Mode A aïlla naturalment.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search`: escriptura, fusió, tombstones i cerca; la cerca omple amb una veïnatia acotada en un graf escàs, sense degenerar en un recorregut complet de vectors.
- `KvHnswIndex::with_logical_prefix`: substitueix el prefix físic de taula SQL pel prefix lògic del crident, permetent que motors no SQL com Valkey Search comparteixin la mateixa implementació en dominis d'organització i recollida independents.
- `KvHnswIndex::with_hnsw_params`: especifica els valors de `M` i `EF_CONSTRUCTION` que s'usen quan s'escriu per primera vegada la fila de configuració.
- `UpperLayerCache`: memòria cau de solament lectura per a files d'adjacència basada en `BoundedLru`; en cas de hit no llegeix les files de tombstone addicionalment, i la fusió només invalida les claus reescrites.

### Replena en línia

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill`: decideixen segons l'estat si es mantenen les escriptures i supressions.
- `write_reorg_batch`: escriu un nombre acotat d'entrades històriques dins d'una transacció de TiKV; quan la confirmació en una fase retorna `one_pc_commit_ts` es finalitza directament, sense emetre un `Commit` complementari. En la confirmació en dues fases es pren el valor més gran entre `min_commit_ts` i `tso`; si la confirmació falla, es fa un esforç per revertir els blocs. Les entrades degradades de `NULLS DISTINCT` ja no s'adjunten amb `Assertion::NotExist`, de manera que una replena repetida no generarà un conflicte d'unicitat fals.
