# anydb_store

Almacenamiento de filas y enrutamiento de transacciones de anydb.

Los datos de fila se codifican según el TiKV Row Format v2 e incluyen una verificación CRC32; `values` contiene la carga útil v2 sin etiquetas (los enteros en little-endian con el ancho mínimo, los flotantes con una codificación comparable de 8 bytes, y el texto y los vectores como bytes brutos), alineado con `write_v2_as_datum` de TiKV. El byte de verificación se calcula según las especificaciones `i64_le`, `u64_le` y `u32_le(len) || raw` de `encode_for_checksum`. La verificación se recalcula directamente sobre el fragmento de la carga útil original; la proyección de columnas parciales no decodifica ni copia las columnas no solicitadas. Durante la lectura se proyecta según la máscara de columnas y las columnas faltantes toman automáticamente `ColumnMeta::default_val`, por lo que `ADD COLUMN DEFAULT <constante>` no requiere reescribir las filas existentes.

En el Modo A, cada clave de lectura/escritura de las tablas compartidas lleva `_scope_id`, y el intervalo de escaneo se limita a `[0x04 || scope, 0x04 || (scope + 1))`, de modo que las organizaciones no acceden a datos de otras.

La capa de transacciones gestiona de forma unificada los tres modos: pesimista, optimista y por tubería. El bloqueo puntual de una sola clave usa `WakeUpModeForceLock`; el bloqueo por lotes de varias claves usa `WakeUpModeNormal`. `FOR SHARE` / `FOR KEY SHARE` se mapean al bloqueo compartido de TiKV 9, y `FOR UPDATE` / `FOR NO KEY UPDATE` se mapean al bloqueo exclusivo; ambos admiten `NOWAIT` y `SKIP LOCKED`.

`READ COMMITTED` activa por defecto `RcCheckTs`: los conflictos se reintentan de forma acotada dentro de `TimeoutBudget`; el escaneo por paginación reinicia todo el escaneo al actualizar la marca de tiempo, evitando que una misma instrucción vea instantáneas diferentes entre páginas.

`SAVEPOINT` guarda en la capa de superposición local, según la profundidad, los escritos, `NOTIFY` y la intensidad del bloqueo de cada clave. Al revertir la subtransacción solo se liberan los bloqueos de fila añadidos en esa capa; si esta capa eleva un bloqueo compartido de la capa externa a exclusivo, la reversión lo degrada de nuevo a compartido, sin modificar el bloqueo de la capa externa. Los bloqueos pendientes de liberación se desduplican mediante un conjunto hash, por lo que el coste de la reversión es proporcional al número de bloqueos de la capa.

`SERIALIZABLE` utiliza `Mutation::Lock` en las claves de lectura puntual y la verificación de la fila de versión `SYS_SSI_EPOCH` a nivel de tabla para rechazar en el commit las escrituras concurrentes desviadas y devolver `40001`. Tanto el bloqueo del conjunto de lectura como la preescritura de la fila de época incluyen `DoConstraintCheck`, evitando que TiKV 9 omita la comprobación de conflictos de versión. Al llamar directamente a `SqlTxn::scan*`, se registra la época según el prefijo del intervalo: como las claves primarias sin signo o con identificador público no se distinguen en bytes del ámbito del Modo A, se registran simultáneamente las épocas sin ámbito y con ámbito candidato, evitando que los escaneos del Modo B omitan lecturas fantasma a nivel de tabla. La época de una misma tabla o ámbito solo se lee una vez.

## Uso

El siguiente ejemplo activa la característica `mock` para ejecutar directamente un clúster simulado dentro del proceso:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Los escritos permanecen en la capa de superposición local y solo entran en TiKV al hacer commit.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfaz

### Almacenamiento de filas

- `TableStore::new`: vincula la descripción de la tabla y la columna de clave primaria; valida el número de tabla física y el ámbito del Modo A.
- `TableStore::row_key`, `row_range`: clave y rango de fila con ámbito.
- `TableStore::get`, `batch_get`, `scan`: leen según la máscara de columnas y rellenan las columnas faltantes con los valores por defecto del catálogo; `batch_get` consulta primero la capa de superposición de transacciones y agrupa las claves restantes en una única lectura por lotes de la instantánea, para su uso en `BatchPointGet` y `IndexLookUp` para recuperar la tabla.
- `TableStore::scan_index`: escanea índices secundarios; en `SERIALIZABLE` también registra la versión del predicado a nivel de tabla. El intervalo de claves convierte los extremos `Included` / `Excluded` en límites de escaneo semicerrados.
- `TableStore::put_row`, `insert`, `update`, `delete`: escritura y mantenimiento de índices secundarios; `put_row` no mantiene índices; cuando `tier_policy` rechaza la escritura, devuelve `Error::ReadOnlyTier` (`25006`). `insert` añade `Assertion::NotExist` a la clave de la fila primaria y a las claves de índice único no degradadas con `NULL`; las inserciones duplicadas se rechazan durante la preescritura. La eliminación y la actualización reutilizan la longitud de la fila original ya leída; la eliminación solo decodifica las columnas necesarias para la clave y el predicado; para la eliminación en índices de cobertura solo se usa `IndexSpec::key_of` para construir la clave, por lo que las columnas `INCLUDE` no deben figurar en la proyección de eliminación.
- `TableStore::prepare_backfill`: genera especificaciones de índice reutilizables para la creación de índices en línea, que el DDL reutiliza fila por fila durante el relleno.
- `encode_row`, `decode_row`: codificación y decodificación de Row v2; la carga útil queda sin etiquetas y `decode_row` recalcula el CRC32 de la carga útil original conforme a la especificación de TiKV.

### Transacciones

- `SqlTxn::begin_mock`, `begin_tikv`: crean una transacción; `SqlTxnCfg` especifica el nivel de aislamiento, el modo de concurrencia, `txn_source` y el presupuesto de tiempo de espera. `begin_mock` solo se compila cuando está habilitada la característica `mock`; las compilaciones de producción no incluyen por defecto un clúster simulado dentro del proceso.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: la lectura por punto consulta primero la capa superpuesta y luego lee la instantánea de TiKV; `batch_get` solo envía a una lectura por lotes de la instantánea las claves que no se encuentran en la capa superpuesta; el escaneo lee por páginas y fusiona las escrituras locales, y las eliminaciones locales no hacen que el resultado sea inferior a `limit`; el escaneo de rango tras un vaciado por canalización devuelve no compatible.
- `SqlTxn::lock_key_li`, `get_for_update`: aplica bloqueos según `LockStrength` y `LockWait`; `NoWait` devuelve `55P03` y `SkipLocked` omite las claves conflictivas.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: escrituras de subtransacciones y búfer de notificaciones; la profundidad base no registra el registro de deshacer de la capa superpuesta; `RELEASE` y `ROLLBACK TO` eliminan directamente la subtransacción del registro y la fusionan con la capa padre, sin clonar cada clave.
- `SqlTxn::flush_chunk`: solo habilita el vaciado en línea cuando no hay bloqueos pesimistas ni puntos de guardado; tras el vaciado, rechaza `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: ejecuta la verificación SSI antes de confirmar y libera inmediatamente todos los bloqueos al revertir. En TiKV real, un conjunto de lecturas puntuales `RcCheckTs` sobre `start_ts` detecta en una sola pasada las confirmaciones concurrentes, sin solicitar además una marca de tiempo a PD; el simulador consulta la tabla de versiones local.
- `SqlTxn::attach_schema_validator`: enlaza la prueba de arrendamiento local del nodo; si el arrendamiento es válido y la versión coincide, omite la lectura del catálogo al confirmar; si ha expirado o la versión no coincide, recurre a la verificación autorizada de la barrera del catálogo.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: registra `UsageDelta` (bytes de filas, bytes de índices y filas escritas) según la profundidad del punto de guardado; `RELEASE` los fusiona y `ROLLBACK TO` los descarta, y solo se condensan en `TxnOutcome.usage` de `COMMIT`.

### Estado y errores

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; tras un fallo solo se permite revertir, con el código de error `25P02`.
- `Error::sqlstate`: `40001` fallo de serialización, `55P03` bloqueo no disponible, `57014` agotamiento del tiempo de la instrucción, `25P04` agotamiento del tiempo de la transacción, `25P03` agotamiento del tiempo de inactividad dentro de la transacción, `25006` capa de solo lectura, `0A000` no compatible; los errores de catálogo e índice envueltos conservan su propio SQLSTATE y coinciden con `to_pg_diag().sqlstate`.
