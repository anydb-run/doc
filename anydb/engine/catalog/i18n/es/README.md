# anydb_catalog

Catálogo de `u64` ilimitado de anydb, disposición física de vía única `phys_table_id` y expiración a nivel de milisegundos.

El espacio de nombres de cuatro niveles `OrgId -> DatabaseId -> SchemaId -> TableId` no tiene límite superior; los metadatos se almacenan en tablas de sistema reservadas cuyo `phys_table_id` está en `1..=1023`, con consultas puntuales de objetos individuales bajo demanda; la memoria residente solo depende del número de tablas de alto acceso.


## Uso

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Los identificadores globales se asignan de forma unificada por `anydb_autoid::SysIdAllocator`; la capa de catálogo ya no mantiene asignadores locales.

## Interfaz

### Espacio de nombres y tablas de sistema

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: filas de consulta puntual organizadas por `(org, database, schema, table)`.
- `SYS_META_OID`: búsqueda inversa `(org, database, oid) -> obj_key`; el rango `1..=16383` está reservado de forma fija para objetos de arranque integrados; los objetos de usuario comienzan en `16384`.
- El intervalo de metadatos de CDC es `[SYS_META_DB, 64)`, que incluye tablas de bases de datos, esquemas, objetos, OID inverso, tablas de roles y tablas de sistema organizacional; `meta_stream_range` utiliza el prefijo de tabla de nueve bytes como límite, cubriendo simultáneamente el espacio de filas `_r` y el espacio de índices `_i`.
- Las tablas de coordinación se ubican en `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; la de alta frecuencia `SYS_SSI_EPOCH=72`. Ninguna de ellas entra en el flujo de metadatos de CDC.
- Zona de sistema no CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` cubre todo el intervalo; la codificación y decodificación de claves termina en `org_id_be || db_id_be || ... || node_id`, lo que permite actualizaciones sin bloqueo por nodo.
- `SYS_AUTOID`: nivel de la ventana de autoincremento; la clave es `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` proporcionan el intervalo exacto para la limpieza por organización.
- `SYS_GC_LEASE`: arrendamiento del coordinador GC por Keyspace. El titular es un identificador único de proceso de 128 bits; el tiempo de expiración se toma de los milisegundos físicos del TSO de PD; `Catalog::acquire_gc_lease` utiliza el mismo `start_ts` para completar la lectura, la determinación de expiración y la escritura CAS; las filas ausentes siguen `Assertion::NotExist`.
- `SYS_NODE_LEASE`: latido del nodo; registra el número de nodo, el titular del arrendamiento, la versión de esquema aplicada y el `start_ts` de la transacción activa más antigua.

Todas las tablas de sistema siguen el formato `b't' || encode_i64(id) || b"_r"`, lo que permite usar directamente transacciones de TiKV, Row v2 y CDC. Las capas de catálogo y autoincremento comparten el mismo núcleo de compromiso: cuando es una sola región y el número de claves no supera el límite, se intenta un compromiso de una fase; al encontrar `already_committed_ts` se considera exitoso directamente; mientras la primera fase está pendiente, solo se hace una exploración de solo lectura del estado de la clave principal; una vez en la segunda fase, ya no se emiten retrocesos para las claves secundarias.

### Disposición física de vía única `phys_table_id`

- Las tablas físicas, esquemas, vistas, secuencias, OID, números de fila, números de documento GIN, números de tareas GC y números de trabajos DDL se asignan de forma unificada por la ventana monótona sin estado de `anydb_autoid`; todos los nodos de cómputo comparten la misma fila de nivel.

### Caché e invalidación

- `BoundedLru`: huecos de `hio_slab::Slab` más lista enlazada bidireccional intrusiva; acierto, inserción y descarte son O(1); la tabla de huecos y el índice crecen bajo demanda; al reclamar espacios libres, se recorta y se libera el contenedor.
- `CatalogCache` almacena `Rc<TableMeta>` y extensiones de dialecto; el acierto no realiza copia alguna; `get_cached` devuelve directamente la entrada compartida.
- `CatalogInvalidation`: mensaje `Copy` que solo contiene cinco `u64`, que puede emitirse por broadcast entre núcleos a través de la malla `hio`; `table_id == 0` indica vaciar la caché completa, y los demás solo descartan la tabla objetivo. `apply_invalidation` solo toma prestado `&self`.
- `MetaStream::invalidation`: proyecta los eventos de CDC del intervalo de metadatos de nueve bytes en mensajes de invalidación; las claves no metadatos se omiten con asignación cero.

### Modelo de metadatos

- `ColumnMeta`: `col_id >= 1`, `default_val` permite añadir columnas con reescritura cero en Row v2; `attgenerated` distingue entre columnas normales, generadas almacenadas y generadas virtuales.
- `ConstraintMeta`: Admite restricciones `NOT NULL` de primer nivel en PostgreSQL 17+ (`contype = 'n'`), así como `conenforced` y `conperiod`.
- `IndexMeta`: Guarda los bytes de la expresión de ordenación, `nulls_not_distinct`, las columnas `INCLUDE` y el estado en línea.
- `OrgMeta`: `timeout_ceiling` es la autoridad de nivel superior de la organización; `max_conn` limita el número de conexiones de la organización (`0` para ilimitado), y `require_tls` fuerza TLS por organización.
- `DatabaseMeta`: Además del nombre de la base de datos, el propietario y la información de ordenación, se añaden `timeout_ceiling` y `max_conn`; al escribir, no pueden ser más permisivos que los de la organización a la que pertenecen.
- `RoleMeta`: Se almacena por `(org_id, role_id)` y crea un índice de nombre por `(org_id, name)`; incluye `scope`, `allowed_db_id`, indicadores de inicio de sesión y de creación de bases de datos/roles, auditoría y replicación, `conn_limit`, `rolvaliduntil`, el verificador SCRAM y `timeout_ceiling`. Organizaciones distintas pueden poseer roles con el mismo nombre, como `app` o `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: Al escribir, se comprueba que la subcapa no sea más permisiva que la organización; si se excede, se devuelve SQLSTATE `42501`; si un rol con el mismo nombre ya existe en la misma organización, se devuelve `42710`. La creación y el cambio de nombre garantizan la unicidad del índice de nombre mediante una aserción de inexistencia; la eliminación y el cambio de nombre mantienen sincronizado el índice de nombre.
- `TableMeta.tier_policy`: Estrategia de almacenamiento en capas frías y calientes y de escritura; por defecto, `HOT_ONLY`.
- `DatabaseMeta`: Se completan `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` y `ctype`.
- La codificación solo admite un formato compacto y canónico: tras los campos centrales fijos, se añaden tramos TLV opcionales específicos del dialecto. Las columnas de array conservan simultáneamente las representaciones concretas `*Array` y `AnyArray + elem_type`; `elem_type` permite una ida y vuelta sin pérdida de datos.
- Todas las operaciones de escritura compuestas completan la lectura, la validación y la preescritura dentro del mismo `start_ts`. `register_table` registra el nivel de invalidación observado antes de escribir y, tras el commit, actualiza el caché según la frescura.
