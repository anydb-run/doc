# anydb_base

Tipos fundamentales compartidos entre todas las capas de anydb: identificadores de org y de objetos, bits de privilegio, rangos de claves, sellos de versión, tipos numéricos de PostgreSQL, `Datum` de copia cero, microlotes columnares y errores unificados.

Depende únicamente de `anydb_int` y no realiza ninguna E/S. Las capas superiores lo utilizan para describir el aislamiento de org, los límites del espacio de claves, los tipos de protocolo y la semántica de fallos.

`OwnedDatum`, `SqlDecimal` y los tipos de marca de tiempo son utilizados simultáneamente por el motor SQL, la codificación de filas de `core/tuple` y la ruta de decodificación de `kv/tikv`. Por lo tanto, las dependencias de decimales de alta precisión y de tiempo permanecen compartidas a nivel de crate y no se dividen en características por dialecto SQL.

## Uso

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // El org 0 está reservado para el catálogo del sistema; los orgs de negocio deben ser distintos de cero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervalo semiabierto [prefix, strinc(prefix)); un prefijo compuesto íntegramente por 0xFF se extiende hasta el final del espacio de claves.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Los numéricos de PostgreSQL admiten NaN e infinito positivo/negativo.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Los microlotes columnares almacenan columnas de ancho fijo y utilizan un mapa de bits separado para registrar los valores nulos.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaz

### Identidad y privilegios

- `OrgId`: un identificador de org de tipo `u64`; `SYS` es 0 y está reservado para el catálogo del sistema. `check_user` rechaza el org del sistema.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificadores de objetos del catálogo y del espacio de nombres de cuatro niveles (`ScopeId` proporciona el aislamiento inicial para las plantillas compartidas del Modo A; `ColId` también funciona como ID de etiqueta de Fory).
- `RoleScope`: el alcance administrativo de un rol — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Es la única definición en todo el repositorio; se proporcionan `to_u8` / `from_u8` para la codificación y decodificación de metadatos.
- `StorageEpoch`: la generación del almacenamiento. `advance` se utiliza para la truncación en tiempo O(1) y para aislar las tareas obsoletas.
- `PrivFlag`: bits de privilegio para `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` y `MAINTAIN`, con soporte para operaciones bit a bit y la combinación `ALL`.

### Capas de almacenamiento

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; la ruta calente tiene `Hot` como valor predeterminado.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: estratificación y política de escritura para `Copy`; `HOT_ONLY` es el valor predeterminado sin sobrecarga; `is_hot_only` y `allows_write` son `const fn`; `Cold` o `ReadOnly` rechazan ambas escrituras.

### Rangos de claves

- `KeyBound`: tres tipos de extremo — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: intervalo semabierto `[begin, end)`; proporciona `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` y `fingerprint`.
- `strinc`: sucesor inmediato de un prefijo; devuelve `None` para un prefijo vacío o un prefijo todo-`0xFF`.

### Versión y espacio de claves

- `Tso`: un Timestamp Oracle monótono de 64 bits asignado por TiKV PD (46 bits de milisegundos físicos de orden superior + 18 bits de contador lógico de orden inferior); proporciona `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valida el ID de espacio de claves de 24 bits del clúster para la API v2 de TiKV (límite superior `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` emite 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` devuelve el límite superior exclusivo, devolviendo `[b'y']` para el último espacio de claves para cumplir la regla de `end_key` no vacío de TiKV.
- `KeyPrefix`: prefijo de clave física en una pila integrada (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); proporciona `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` y `range`.
- `RootScope`: ámbito de aislamiento raíz a nivel de clúster de TiKV, que contiene `Default` (`"anydb"`), `Named` (construido mediante `named`; validado no vacío y sin `'/'`) e `Id(KeyspaceId)`.

### Numéricos y tipos

- `PgNumeric`: decimales finitos más `NaN`, `Infinity`, `-Infinity`; el ordenamiento sigue a PostgreSQL; admite análisis, formateo y redondeo mitad alejado de cero.
- `SqlType`: 19 tipos integrados de PostgreSQL, tipos extendidos sin signo y de amplitud amplia (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), además de `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` de MariaDB y Oracle; `oid` / `from_oid` son bidireccionales, y los tipos extendidos también incluyen mapeos de OID de array directos e inversos.
- `OidMap`: OID nativo de PostgreSQL y rango fijo de extensión `EXT_BASE`.

### Modelo de datos

- `Datum<'a>`: Presta texto, cadenas de bytes y valores numéricos para decodificación sin copia; también incluye `Date` (días desde la época Unix), `Time` / `TimeTz` (microsegundos), `Interval`, `Vector`, `Oid` y `Jsonb`.
- `OwnedDatum`: Propia texto, cadenas de bytes y vectores, y puede volver a prestarse como `Datum`.
- `PgInterval`: Representación de tres componentes del `interval` de PostgreSQL en meses, días y microsegundos, donde los meses y los días son cantidades basadas en el calendario en lugar de duraciones fijas.
- `RowSlice<'a>`: Una fila que inserta en línea 16 valores dentro de un `SmallVec`.
- `BatchChunk`: Un búfer de columna de ancho fijo, un mapa de bits para valores nulos y un `SelVec` para la selección de filas activas; `SelVec` admite la selección total y la máscara de bits.

### Tiempo de espera

- `TimeoutKind`: Cinco categorías de tiempo de espera: instrucción, transacción, inactiva en transacción, espera de bloqueo e inactividad de sesión. `sqlstate` y `message` se mapean al SQLSTATE y al texto del mensaje original de PostgreSQL 19; `is_fatal` distingue entre `ERROR` y `FATAL`.
- `TimeoutCeiling`: Un límite duro impuesto a nivel de organización, base de datos o rol. `strict_multi_org` proporciona el valor predeterminado para el aislamiento multiorganización; `0` significa sin límite en ese nivel. `validate_child` rechaza una configuración a nivel de hijo más laxa que la de su padre; `validate_explicit_set` rechaza tanto valores fuera de rango como un `0` explícito cuando el padre es no nulo (use `RESET` para heredar en su lugar); `clamp_to` ajusta las configuraciones existentes en tiempo de ejecución al límite del padre.
- `TimeoutCfg`: El valor de tiempo de espera solicitado por la sesión; `0` significa no solicitado y no puede eludir ningún límite no nulo.
- `EffectiveTimeout`: `resolve` selecciona el menor valor no nulo entre los cuatro niveles: solicitud de sesión, organización, base de datos y rol; `lock_ttl_cap_ms` se determina exclusivamente por los tres últimos niveles, sin un límite global a nivel de proceso.
- `resolve_conn_limit`: Selecciona el límite efectivo de conexiones más pequeño entre los niveles de organización, base de datos y rol; `0` o un valor negativo significa sin límite o heredar en ese nivel. Si ninguno de los tres niveles establece un límite, devuelve `0`.
- `TimeoutBudget`: Tres conjuntos de plazos `Instant` para instrucciones, transacciones y bloqueos, que exponen `effective_deadline`, `remaining_ms`, `remaining_dur` y `expired_kind`. En caso de empate, los tiempos de espera de bloqueo tienen prioridad; los tiempos de espera de transacción se muestran primero porque son `FATAL`.

### Errores y utilidades

- `Error`: Errores categorizados. `sqlstate` se mapea al SQLSTATE de PostgreSQL, `is_retryable` marca conflictos reintentables y `to_pg_diag` convierte a un diagnóstico por cable.
- `PgDiag`: Mapea los campos `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` de `ErrorResponse` v3 de PostgreSQL; proporciona `with_detail`, `with_hint`, `with_position`, `with_object` y constructores para casos de error comunes.
- `pg_err`: 269 constantes SQLSTATE y 3.603 plantillas de mensajes de error generadas a partir de PostgreSQL 19 mediante `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` identifica los mensajes mediante fragmentos literales y devuelve el SQLSTATE.
- `Result<T>`: Un alias de resultado que siempre utiliza `Error`.
- `crc32`, `now_us`: Registra sumas de comprobación y un reloj de granularidad gruesa con resolución de microsegundos.
