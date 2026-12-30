# anydb_catalog

O directorio `u64` infinito, a disposición física de vía única `phys_table_id` e a invalidación a nivel de milisegundos de anydb.

O espazo de nomes de catro niveis `OrgId -> DatabaseId -> SchemaId -> TableId` ten sen límite; os metadatos guárdanse nas táboas de sistema reservadas cun `phys_table_id` en `1..=1023`, cunha consulta puntual a petición de cada obxecto; a memoria residente só depende do número de táboas activas.


## Uso

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Os identificadores globais asignanse de forma unificada por `anydb_autoid::SysIdAllocator`; o nivel de directorio xa non retén un asignador local.

## Interface

### Espazo de nomes e táboas de sistema

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: organizan filas de consulta puntual segundo `(org, database, schema, table)`.
- `SYS_META_OID`: busca inversa `(org, database, oid) -> obj_key`; `1..=16383` está fixo para os obxectos de arranque integrados; os obxectos de usuario comezan en `16384`.
- O intervalo de metadatos CDC é `[SYS_META_DB, 64)`, que inclúe bases de datos, esquemas, obxectos, OID inverso, táboas de roles e táboas de sistema da organización; `meta_stream_range` usa un prefixo de táboa de nove bytes como límite e cubre tanto o espazo de filas `_r` como o espazo de índices `_i`.
- As táboas de coordinación están en `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; a de alta frecuencia `SYS_SSI_EPOCH=72`. Ningunha delas entra no fluxo de metadatos CDC.
- Zona de sistema non CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` cobre todo o tramo; a codificación/descodificación de chaves remata en `org_id_be || db_id_be || ... || node_id`, admitindo actualizacións por nodo sen bloqueo.
- `SYS_AUTOID`: marca de nivel da xanela autoincremental, a chave é `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` dan o intervalo exacto para a limpeza por organización.
- `SYS_GC_LEASE`: concesión do coordinador GC de cada Keyspace. O titular é un identificador único de proceso de 128 bits; o tempo de caducidade tócase en milisegundos físicos do PD TSO; `Catalog::acquire_gc_lease` usa o mesmo `start_ts` para completar a lectura, a determinación de caducidade e a escritura CAS; a falta dunha fila segue `Assertion::NotExist`.
- `SYS_NODE_LEASE`: pulso do nodo, rexistra o número de nodo, o titular da concesión, a versión de esquema aplicada e o `start_ts` da transacción activa máis vella.

Todas as táboas de sistema seguen o formato `b't' || encode_i64(id) || b"_r"` e poden usar directamente transaccións de TiKV, Row v2 e CDC. O nivel de directorio e o de autoincremental comparten o mesmo núcleo de compromiso: cunha só rexión e número de chaves dentro do límite, intenta un compromiso dunha fase; ao atopar `already_committed_ts` ten éxito directo; cando a primeira fase está pendente, só se fai unha exploración de lectura do estado da chave primaria; unha vez na segunda fase, non se envía máis ningunha reversión para chaves secundarias.

### Disposición física de vía única `phys_table_id`

- As táboas físicas, esquemas, vistas, secuencias, OID, números de fila, números de documento GIN, tarefas GC e traballos DDL asinasanse uniformemente pola xanela monotónica sen estado de `anydb_autoid`; todos os nodos de computación comparten a mesma fila de marca.

### Caché e invalidación

- `BoundedLru`: slots de `hio_slab::Slab` máis unha lista enlazada intrusiva de dúas direccións; o acerto, a inserción e a eliminación son todos O(1); a táboa de slots e o índice crecen a demanda, e ao recuperar memoria inactiva recórtanse e libéranse os conteneiros.
- `CatalogCache` garda `Rc<TableMeta>` e extensións de dialecto; os acertos son sen copia; `get_cached` devolve directamente a entrada compartida.
- `CatalogInvalidation`: mensaxe `Copy` que só contén cinco `u64`, pode emitirse entre núcleos a través da mesh `hio`; `table_id == 0` indica baleirar a caché enteira, o resto só elimina a táboa obxectivo. `apply_invalidation` só toma `&self` por referencia.
- `MetaStream::invalidation`: proxeita os eventos CDC dentro do intervalo de metadatos de nove bytes en mensaxes de invalidación; as chaves non de metadatos entranse sen asignación.

### Modelo de metadatos

- `ColumnMeta`: `col_id >= 1`, `default_val` admit a adición de columnas en Row v2 sen reescritura, `attgenerated` distingue entre columnas normais, xeradas almacenadas e xeradas virtuais.
- `ConstraintMeta`: soporta a restrición de primeiro nivel `NOT NULL` en PostgreSQL 17+ (`contype = 'n'`) e tamén `conenforced` e `conperiod`.
- `IndexMeta`: conserva os bytes da expresión de secuencia, `nulls_not_distinct`, as columnas `INCLUDE` e o estado en liña.
- `OrgMeta`: `timeout_ceiling` é a autoridade de nivel superior da organización, `max_conn` limita o número de conexións da organización (`0` significa illimitado) e `require_tls` impoñe TLS a nivel de organización.
- `DatabaseMeta`: ademais do nome da base de datos, do propietario e da información de ordenación, engádense `timeout_ceiling` e `max_conn`; ao escribir, non pode ser máis amplo que a organización á que pertence.
- `RoleMeta`: gardase por `(org_id, role_id)`, con índice de nome por `(org_id, name)`; contén `scope`, `allowed_db_id`, banderas de inicio de sesión e de creación de base de datos / creación de papel / auditoría / replicación, `conn_limit`, `rolvaliduntil`, o verificador SCRAM e `timeout_ceiling`. Distintas organizacións poden ter papéis co mesmo nome, como `app`, `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: ao escribir, o subnivel non pode ser máis amplo que a organización; ao saír dos límites devólvese SQLSTATE `42501`, e para papéis co mesmo nome na mesma organización devólvese `42710`; a creación e a modificación do nome usan unha aserción de inexistencia para garantir a unicidade do índice de nome, e a eliminación e a modificación do nome manteñen sincronizado o índice de nome.
- `TableMeta.tier_policy`: estratificación quente/fría e política de escritura, por defecto `HOT_ONLY`.
- `DatabaseMeta`: complétanse `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` e `ctype`.
- A codificación só ten un formato compacto canónico: tras os campos centrais fixos segue un remate TLV opcional de dialecto. As columnas de matriz conservan simultaneamente as dúas representacións, a `*Array` concreta e a `AnyArray + elem_type`, sendo `elem_type` un ida-e-volta sen perda.
- Todos os operacións de escritura compostas completan a validación de lectura e a preescritura dentro do mesmo `start_ts`; `register_table` rexistra o nivel de invalidación observado antes de escribir e, tras o compromiso, repopula a caché segundo a frescura.
