# anydb_base

Tipos básicos compartidos por todas las capas de anydb: identificadores de inquilino y objeto, bits de permiso, rangos de claves, marcas de versión, tipos numéricos de PostgreSQL, `Datum` de copia cero, microlotes columnares y errores unificados.

Solo depende de `anydb_int` y no realiza ninguna E/S. Las capas superiores lo utilizan para describir el aislamiento entre inquilinos, los límites del espacio de claves, los tipos en línea y la semántica de fallo.

`OwnedDatum`, `SqlDecimal` y los tipos de marca de tiempo son utilizados simultáneamente por el motor SQL, la codificación de filas de `core/tuple` y la ruta de decodificación de `kv/tikv`. Por ello, los decimales de alta precisión y las dependencias temporales se comparten a nivel de crate, sin dividir las características según el dialecto SQL.

## Uso

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // El inquilino 0 está reservado para el catálogo del sistema; los inquilinos de negocio deben ser distintos de cero.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Intervalo semicerrado [prefix, strinc(prefix)); un prefijo compuesto íntegramente por 0xFF se extiende hasta el final del espacio de claves.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // El tipo numeric de PostgreSQL admite NaN e infinito positivo y negativo.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Los microlotes columnares almacenan columnas de ancho fijo y utilizan un mapa de bits independiente para registrar los valores nulos.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaz

### Identificadores y permisos

- `TenantId`: identificador de inquilino de tipo `u64`; `SYS` es 0 y está reservado para el catálogo del sistema; `check_user` deniega el acceso al inquilino del sistema.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificadores de objetos de catálogo y espacios de nombres de cuatro niveles (`ScopeId` se utiliza para el aislamiento de prefijo de las plantillas compartidas en el modo A, y `ColId` también sirve
- `RoleScope`: alcance administrativo del rol; `ClusterSuperuser`, `TenantAdmin`, `DatabaseScoped`; definición única en todo el repositorio; `to_u8` / `from_u8` para codificación y decodificación de metadatos.
- `StorageEpoch`: generación de almacenamiento; `advance` se usa para truncar e aislar tareas antiguas en O(1).
- `PrivFlag`: bits de permiso `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN`; admite operaciones bit a bit y combinación con `ALL`.

### Jerarquía de almacenamiento

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; la ruta caliente usa `Hot` por defecto.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: políticas de jerarquización y escritura para `Copy`; `HOT_ONLY` es el valor predeterminado sin coste adicional; `is_hot_only` y `allows_write` son `const fn`; tanto `Cold` como `ReadOnly` rechazan la escritura.

### Intervalos de claves

- `KeyBound`: tres tipos de extremos: `Unbounded`, `Included` y `Excluded`.
- `KeyRange`: intervalo semabierto `[begin, end)`; ofrece `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` y `fingerprint`.
- `strinc`: sucesor inmediato de un prefijo; devuelve `None` si el prefijo está vacío o es enteramente `0xFF`.

### Versiones y espacios de claves

- `Tso`: oráculo de marcas de tiempo monótonas de 64 bits asignado por el PD de TiKV (46 bits superiores en milisegundos físicos + 18 bits inferiores en contador lógico); ofrece `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valida el ID de keyspace de 24 bits del clúster para la API v2 de TiKV (límite `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` emite 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` devuelve la cota superior exclusiva; el keyspace final devuelve `[b'y']` para cumplir la regla de TiKV de `end_key` no vacío.
- `KeyPrefix`: prefijo de clave física con almacenamiento en pila integrado (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); ofrece `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` y `range`.
- `RootScope`: dominio de aislamiento raíz a nivel de clúster de TiKV; incluye `Default` (`"anydb"`), `Named` (construido con `named`, validado no vacío y sin `'/'`) e `Id(KeyspaceId)`.

### Valores numéricos y tipos

- `PgNumeric`: decimal finito más `NaN`, `Infinity` y `-Infinity`; el ordenamiento sigue el de PostgreSQL; admite análisis, formateo y redondeo medio alejado de cero.
- `SqlType`: tipos integrados de PostgreSQL 19, tipos sin signo y de mayor anchura (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), además de `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` y `clob` de MariaDB y Oracle; `oid` / `from_oid` como mapeo bidireccional; los tipos extendidos ofrecen también m
- `OidMap`: OID nativos de PostgreSQL y rango de extensión fijo `EXT_BASE`.

### Modelo de datos

- `Datum<'a>`: Préstamo de texto, cadenas de bytes y numéricos, decodificación sin copiar; además `Date` (días desde la época Unix), `Time` / `TimeTz` (microsegundos), `Interval`, `Vector`, `Oid` y `Jsonb`.
- `OwnedDatum`: Posee texto, cadenas de bytes y vectores; puede volverse a prestar como `Datum`.
- `PgInterval`: Representación de tres componentes de `interval` en PostgreSQL: meses, días y microsegundos; los meses y días son magnitudes calendáricas, no duraciones fijas.
- `RowSlice<'a>`: fila con 16 valores incrustados en un `SmallVec`.
- `BatchChunk`: búfer de columnas de ancho fijo, mapa de bits de valores nulos y selección de filas activas mediante `SelVec`; `SelVec` admite la selección de todas las filas y máscaras de bits.

### Tiempo de espera

- `TimeoutKind`: cinco tipos de tiempo de espera: sentencia, transacción, inactividad dentro de transacción, espera de bloqueo e inactividad de sesión; `sqlstate` y `message` corresponden al SQLSTATE y al mensaje original de PostgreSQL 19, y `is_fatal` distingue entre `ERROR` y `FATAL`.
- `TimeoutCeiling`: límite estricto impuesto en el nivel de inquilino, base de datos o rol; `strict_multi_tenant` proporciona el valor predeterminado para el aislamiento multinquilino; `0` indica que ese nivel no tiene límite. `validate_child` rechaza configuraciones de subniveles más permisivas que las del nivel padre; `validate_explicit_set` rechaza tanto los valores que exceden el límite como el `0` explícito cuando el nivel padre no es cero (en su lugar, se usa `RESET` para heredar); `clamp_to` ajusta en tiempo de ejecución la configuración existente al nivel padre.
- `TimeoutCfg`: valores de tiempo de espera solicitados por la sesión; `0` indica que no se ha solicitado ningún valor y no puede eludir ningún límite distinto de cero.
- `EffectiveTimeout`: `resolve` toma el menor valor no nulo entre la solicitud de la sesión y los niveles de inquilino, base de datos y rol; `lock_ttl_cap_ms` solo lo determinan los tres últimos niveles y no existe un límite global a nivel de proceso.
- `resolve_conn_limit`: toma el límite efectivo más pequeño de conexiones entre los tres niveles de inquilino, base de datos y rol; `0` y los valores negativos indican que ese nivel no tiene límite o que se hereda; si ninguno de los tres niveles establece un límite, devuelve `0`.
- `TimeoutBudget`: tres grupos de fechas límite `Instant` para sentencia, transacción y bloqueo; proporciona `effective_deadline`, `remaining_ms`, `remaining_dur` y `expired_kind`; en caso de empate, los bloqueos tienen prioridad y el tiempo de espera de transacción se notifica primero al ser `FATAL`.

### Errores y herramientas

- `Error`: errores clasificados; `sqlstate` se mapea al SQLSTATE de PostgreSQL, `is_retryable` marca conflictos reintentables y `to_pg_diag` los convierte en diagnósticos en línea.
- `PgDiag`: mapea los campos `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` de `ErrorResponse` v3 de PostgreSQL; proporciona `with_detail`, `with_hint`, `with_position`, `with_object` y constructores para errores frecuentes.
- `pg_err`: 269 constantes SQLSTATE y 3603 plantillas de error generadas a partir de PostgreSQL 19 por `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` busca coincidencias en fragmentos literales del mensaje y devuelve el SQLSTATE.
- `Result<T>`: alias de resultado que utiliza siempre `Error`.
- `crc32`, `now_us`: verificación de registros y reloj de granularidad aproximada a nivel de microsegundos.
