# anydb_base

Tipos básicos compartidos por todas las capas de anydb: identificadores de organización y objetos, bits de permiso, rangos de claves, marcas de tiempo de versión, tipos numéricos de PostgreSQL, `Datum` de copia cero, micropartidas columnares y errores unificados.

Este módulo solo depende de `anydb_int` y no realiza ninguna operación de E/S. Los módulos de nivel superior lo utilizan para describir el aislamiento organizativo, los límites del espacio de claves, los tipos de transmisión de red y la semántica de fallo.

`OwnedDatum`, `SqlDecimal` y los tipos de marca de tiempo son utilizados simultáneamente por el motor SQL, la codificación de filas de `core/tuple` y las rutas de decodificación de `kv/tikv`. Por tanto, las dependencias relacionadas con decimales de alta precisión y el tiempo se mantienen compartidas a nivel de crate, sin dividirse en diferentes características según el dialecto SQL.

## Medición de CPU por solicitud

`cpu::CpuMeter` lee el reloj de CPU del hilo al iniciar y finalizar la ejecución de tareas asíncronas. El tiempo en espera suspendida por red o bloqueos no se factura. El límite de CPU por ejecución para el grupo predeterminado del servicio alojado es de 1 segundo.

`UsageSlice` es un registro fijo de 128 bytes que el núcleo de trabajo entrega al recolector. `user_id` es el identificador estable del usuario de la base de datos durante la autenticación; cero indica que no está asignado. `cpu_ns` almacena los nanosegundos de CPU del hilo, que se agregan por usuario y luego se convierten. El rol de inicio de sesión y los contadores de diagnóstico en microsegundos no participan en la facturación.

## Ejemplo de uso

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // La organización 0 está reservada para el directorio del sistema; las organizaciones de negocio deben ser distintas de cero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervalo cerrado a la izquierda y abierto a la derecha [prefix, strinc(prefix)); un prefijo compuesto íntegramente por 0xFF puede extenderse hasta el final del espacio de claves.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Los tipos numéricos de PostgreSQL admiten NaN, así como infinito positivo y negativo.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Las micropartidas columnares almacenan columnas de ancho fijo y utilizan un bitmap independiente para registrar los valores nulos.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaz

### Identidad y permisos

- `OrgId`: identificador de organización de tipo `u64`; `SYS` corresponde a 0 y está reservado para el directorio del sistema. `check_user` rechaza la organización del sistema.
- `DatabaseId`, `SchemaId`, `TableId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificadores de objetos de catálogo y de cuatro niveles de espacio de nombres.
- `RoleScope`: ámbito de gestión de un rol — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Esta definición es única en todo el código; proporciona los métodos `to_u8` / `from_u8` para codificar y decodificar metadatos.
- `StorageEpoch`: generación del almacenamiento. `advance` permite realizar truncamientos en O(1) y aislar las tareas obsoletas.
- `PrivFlag`: bits de permiso correspondientes a `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` y `MAINTAIN`; admiten operaciones a nivel de bit y la combinación `ALL`.

### Capas de almacenamiento

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; la ruta caliente predeterminada es `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: política de capas y escritura para `Copy`; `HOT_ONLY` es el valor predeterminado sin coste adicional; `is_hot_only` y `allows_write` son `const fn`; tanto `Cold` como `ReadOnly` rechazan las escrituras.

### Rangos de claves

- `KeyBound`: tres tipos de extremos — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: intervalo semicerrado `[begin, end)`; proporciona `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` y `fingerprint`.
- `strinc`: sucesor inmediato de un prefijo; devuelve `None` para prefijos vacíos o compuestos íntegramente por `0xFF`.

### Versión y espacio de claves

- `Tso`: oráculo de marcas de tiempo monótonas crecientes de 64 bits asignado por el PD de TiKV (46 bits superiores para milisegundos físicos + 18 bits inferiores para contador lógico); proporciona `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ID de 24 bits del espacio de claves del clúster para validar la API v2 de TiKV (límite superior `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` devuelve 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` devuelve el límite superior exclusivo, y el último espacio de claves devuelve `[b'y']` para cumplir la regla de TiKV de que `end_key` no puede estar vacío.
- `KeyPrefix`: prefijo de clave físico integrado en la pila (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); proporciona `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` y `range`.
- `RootScope`: ámbito de aislamiento a nivel de clúster de TiKV, que incluye `Default` (`"anydb"`), `Named` (creado mediante `named`; se comprueba que no sea vacío ni contenga `'/'`) e `Id(KeyspaceId)`.

### Numéricos y tipos

- `PgNumeric`: decimales finitos, `NaN`, `Infinity` y `-Infinity`; el ordenamiento sigue el de PostgreSQL; admite análisis, formato y redondeo semialejado de cero.
- `SqlType`: tipos integrados de PostgreSQL 19, tipos sin signo y de gran amplitud (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), así como `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` y `clob` de MariaDB y Oracle; `oid` / `from_oid` permiten la conversión bidireccional, y los tipos de extensión también incluyen mapeos de OID de arrays en sentido directo e inverso.
- `OidMap`: OID nativos de PostgreSQL y el rango de extensión fijo `EXT_BASE`.

### Modelo de datos

- `Datum<'a>`: permite la decodificación sin copia mediante el préstamo de cadenas, cadenas de bytes y valores numéricos; también incluye `Date` (días transcurridos desde la época Unix), `Time` / `TimeTz` (microsegundos), `Interval`, `Vector`, `Oid` y `Jsonb`.
- `OwnedDatum`: posee cadenas, cadenas de bytes y vectores, y puede volver a prestarse como `Datum`.
- tipo `interval` de PostgreSQL representado por tres componentes: meses, días y microsegundos. Los meses y los días son magnitudes temporales basadas en el calendario, no valores que representen duraciones fijas.
- Estructura de fila que almacena directamente 16 valores de forma interna en un `SmallVec`.
- contiene búferes de columnas de ancho fijo, un mapa de bits de valores nulos y un `SelVec` para seleccionar las filas activas; `SelVec` admite la selección completa y máscaras de bits.

### Tiempo de espera

- Cinco categorías de tiempo de espera agotado: sentencia, transacción, inactividad dentro de la transacción, espera de bloqueo e inactividad de la sesión. `sqlstate` y `message` corresponden a SQLSTATE y al texto del mensaje original de PostgreSQL 19; `is_fatal` sirve para distinguir entre `ERROR` y `FATAL`.
- Límite máximo estricto aplicado a nivel de organización, base de datos o rol. `strict_multi_org` proporciona un valor predeterminado para el aislamiento multiorganización; `0` indica que no hay límite en ese nivel. `validate_child` rechaza configuraciones de hijos menos restrictivas que las del padre; `validate_explicit_set` rechaza valores fuera de rango y el valor `0` establecido explícitamente cuando el padre no es cero (para heredar, utilice `RESET`); `clamp_to` ajusta en tiempo de ejecución la configuración existente para que se ajuste al límite del padre.
- valor de tiempo de espera agotado solicitado por la sesión; `0` indica que no se ha solicitado y que no se puede omitir ningún límite distinto de cero.
- `resolve` selecciona el valor no nulo más pequeño entre los cuatro niveles: solicitud de la sesión, organización, base de datos y rol; `lock_ttl_cap_ms` solo depende de los tres últimos niveles y no establece un límite global a nivel de proceso.
- `resolve_conn_limit`: selecciona el límite mínimo válido de conexiones entre los niveles de organización, base de datos y rol; `0` o un valor negativo indican que no hay límite en ese nivel o que se debe heredar del nivel superior. Si ninguno de los tres niveles establece un límite, devuelve `0`.
- contiene tres grupos de fechas límite de tipo `Instant` para sentencias, transacciones y bloqueos, y proporciona `effective_deadline`, `remaining_ms`, `remaining_dur` y `expired_kind`. En caso de coincidencia, el tiempo de espera agotado del bloqueo tiene prioridad; el de la transacción se activa primero, ya que su nivel es `FATAL`.

### Errores y utilidades

- error clasificado. `sqlstate` corresponde al SQLSTATE de PostgreSQL, `is_retryable` marca los conflictos que se pueden reintentar y `to_pg_diag` los convierte en información de diagnóstico para su transmisión por red.
- mapea los campos `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` del `ErrorResponse` v3 de PostgreSQL; proporciona `with_detail`, `with_hint`, `with_position`, `with_object` y constructores para escenarios comunes de error.
- `pg_err`: 269 constantes SQLSTATE y 3,603 plantillas de mensajes de error generadas a partir de PostgreSQL 19 por `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` busca coincidencias de fragmentos literales en los mensajes y devuelve el SQLSTATE correspondiente.
- `Result<T>`: un alias para un resultado que siempre utiliza `Error`.
- `crc32`, `now_us`: registran la suma de comprobación y un reloj de granularidad gruesa con precisión de microsegundos.
