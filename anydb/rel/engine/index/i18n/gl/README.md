# anydb_index

Índices secundarios, valores de agrupación, índices vectoriais e reconstrución en liña de anydb.

A codificación de clave-valor alinéase estritamente con `IndexScanExecutor` de TiKV 9: os índices agrupados únicos escríbense en `IndexValueForClusteredIndexVersion1`; nos índices ordinarios engádese o manexo ao final da clave, e tanto `NULLS DISTINCT` como `NULLS NOT DISTINCT` de PostgreSQL teñen semántica definida. Os índices parciais e os índices de expresión evalúanse localmente antes de escribilos; as columnas cubertas por `INCLUDE` almacénanse como valores locais e descódificanse mediante `KvScan`, sen se enviar a TiKV.

Os índices vectoriais ofrecen unha táboa de adxacencia KV e un formato binario `VectorFloat32`, particionados segundo `[0x04, scope]` do Mode A, e admiten buscas por L2, coseno e produto escalar. A creación en liña emprega a máquina de estados `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`, e só o estado `Public` é visible para o optimizador.

## Uso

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

  // Descodifica as columnas de clave, as columnas `INCLUDE` e o manexo sen necesidade de volver consultar a táboa.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfaz

### Claves e valores

- `index_key`: `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle`: `Int` de oito bytes fixos; `Common` (que inclúe todas as táboas Mode A) usa o encabezado versionado `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry`: decide, segundo `UNIQUE NULLS [NOT] DISTINCT`, se engádese o manexo e a marca do valor; `IndexSpec::key_of` só codifica a clave, para reutilizala en eliminacións e índices de cobertura.
- `IndexSpec` almacena en caché o prefixo compartido da clave cando se usa por primeira vez; as entradas e descodificacións posteriores xa non volven validar o formato.
- `IndexSpec::decode`: restaura as columnas de clave, as columnas `INCLUDE` e o manexo.
- `supports_tikv_index_pushdown`: devolve `false` cando hai columnas `INCLUDE`.

### Índices parciais e índices de expresión

- `ExprPlan`: compílase a partir dos bytes do catálogo mediante `compile_expr` e reutiliza a avaliación do IR plano de `anydb_expr`.
- `Maintainer::on_update`: cando o predicado cambia entre `false/NULL <-> true`, só engádese ou elimínanse as entradas correspondentes.

### Índices vectoriais

- `KvHnsw`: intervalos de claves para as liñas de adxacencia, as liñas de vectores, as liñas de tumba e a cola de fusión pendente; o ámbito Mode A illa estes datos de forma natural.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone` e `search`: escritura, fusión, marcaxe de tumbas e busca; a busca complétase nunha veciñanza limitada sobre o grafo disperso e non degenera nun escaneo completo dos vectores.
- `KvHnswIndex::with_logical_prefix`: substitúe o prefixo da táboa física SQL polo prefixo lóxico do chamador, para que motores non SQL como Valkey Search poidan compartir a mesma implementación en organizacións e dominios de reciclaxe independentes.
- `KvHnswIndex::with_hnsw_params`: especifica os valores de `M` e `EF_CONSTRUCTION` que se usan ao escribir por primeira vez a liña de configuración.
- `UpperLayerCache`: caché de so lectura de liñas de adxacencia baseada en `BoundedLru`; cando hai acerto, non se leen liñas de tumba adicionais, e a fusión só invalida as claves modificadas.

### Reconstrución en liña

- `IndexState`: `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg` e `Public`.
- `Maintainer::on_insert`, `on_delete` e `backfill`: deciden, segundo o estado, se se manteñen as escrituras e eliminacións.
- `write_reorg_batch`: escribe nunha transacción de TiKV unha cantidade limitada de entradas históricas; se a primeira fase de envío devolve `one_pc_commit_ts`, remata directamente sen enviar un `Commit` adicional. No envío de dúas fases emprégase o maior entre `min_commit_ts` e `tso`; se o envío falla, inténtase ao máximo revertir os bloqueos. As entradas degradadas de `NULLS DISTINCT` xa non levan `Assertion::NotExist`, polo que as reconstrucións duplicadas non detectarán erroneamente conflitos de unicidade.
