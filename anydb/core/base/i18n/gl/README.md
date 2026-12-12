# anydb_base

Tipos básicos compartidos por todas as capas de anydb: identificadores de inquilino e obxecto, bandeiros de permisos, intervalos de claves, selos de versión, valores numéricos de PostgreSQL, `Datum` de copia cero, microlotes columnares e erros unificados.

Só depende de `anydb_int` e non realiza IO. As capas superiores utilízano para describir o illamento entre inquilinos, os límites do espazo de claves, os tipos en liña e a semántica de fallo.

`OwnedDatum`, `SqlDecimal` e os tipos de selo temporal son empregados simultaneamente polo motor SQL, a codificación de filas de `core/tuple` e as rutas de descodificación de `kv/tikv`; por iso, os decimais de alta precisión e as dependencias temporais compártense a nivel de crate, sen dividir as funcionalidades segundo o dialecto SQL.

## Uso

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // O inquilino 0 está reservado para o directorio do sistema; os inquilinos de negocio deben ser distintos de cero.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Intervalo semiaberto [prefix, strinc(prefix)); o prefixo composto integramente por 0xFF esténdese ata o final do espazo de claves.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // O tipo numeric de PostgreSQL admite NaN e infinito positivo e negativo.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Os microlotes columnares gardan columnas de ancho fixo e empregan un bitmap independente para rexistrar os valores nulos.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaz

### Identificadores e permisos

- `TenantId`: identificador de inquilino de tipo `u64`; `SYS` é 0 e está reservado para o directorio do sistema; `check_user` rexeita os inquilinos do sistema.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId` e `Oid`: identificadores de obxectos de catro niveis de espazo de nomes e directorios (`ScopeId` úsase para illar o prefixo dos modelos compartidos no Modo A, e `ColId` tamén serve como ID de Fory Tag).
- `RoleScope`: ámbito administrativo dun rol, con valores `ClusterSuperuser`, `TenantAdmin` e `DatabaseScoped`; a súa definición é única en todo o repositorio, e `to_u8` / `from_u8` utilízanse para codificar e descodificar metadatos.
- `StorageEpoch`: xeración do almacenamento; `advance` úsase para truncar e illar tarefas antigas en O(1).
- `PrivFlag`: bandeiros de permiso `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` e `MAINTAIN`; admiten operacións bit a bit e a combinación `ALL`.

### Almacenamento por niveis

- `StorageTier`: `Hot`, `Hybrid` e `Cold`; a ruta quente utiliza `Hot` por defecto.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` e `ReadOnly`.
- `TierPolicy`: niveis e política de escritura para `Copy`; `HOT_ONLY` é o valor predeterminado sen sobrecarga, e `is_hot_only` e `allows_write` son `const fn`; tanto `Cold` como `ReadOnly` rexeitan as escritas.

### Intervalos de claves

- `KeyBound`: tres tipos de extremos: `Unbounded`, `Included` e `Excluded`.
- `KeyRange`: intervalo semiaberto `[begin, end)` que ofrece `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` e `fingerprint`.
- `strinc`: o sucesor inmediato dun prefixo; se o prefixo está baleiro ou é integramente `0xFF`, devolve `None`.

### Versións e espazo de claves

- `Tso`: Timestamp Oracle monótono de 64 bits asignado polo PD de TiKV (46 bits superiores para milisegundos físicos + 18 bits inferiores para o contador lóxico); ofrece `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valida o ID de keyspace de 24 bits da API v2 de TiKV (límite superior `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` produce os 4 bytes `[b'x', b2, b1, b0]`, mentres que `api_v2_upper_bound` proporciona o límite superior exclusivo; o keyspace final devolve `[b'y']` para cumprir a regra de TiKV de que `end_key` non pode estar baleiro.
- `KeyPrefix`: prefixo de clave físico almacenado nunha pila integrada (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); ofrece `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` e `range`.
- `RootScope`: dominio de illamento raíz a nivel de clúster de TiKV, que inclúe `Default` (`"anydb"`), `Named` (construído mediante `named` e que verifica que non estea baleiro nin conteña `'/'`) e `Id(KeyspaceId)`.

### Valores e tipos

- `PgNumeric`: decimais finitos con `NaN`, `Infinity` e `-Infinity`, cunha orde de comparación que segue a PostgreSQL; admite análise, formatación e arredondamento semiafastado de cero.
- `SqlType`: tipos integrados de PostgreSQL 19, tipos sen signo e de gran anchura (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), así como `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob` de MariaDB e Oracle; `oid` / `from_oid` permiten a correspondencia bidireccional, e os tipos estendidos tamén ofrecen mapeos directos e inversos dos OID de arrays.
- `OidMap`: OID nativos de PostgreSQL e o intervalo fixo de extensións `EXT_BASE`.

### Modelo de datos

- `Datum<'a>`: toma prestados textos, cadeas de bytes e valores para descodificar sen copias; tamén inclúe `Date` (días desde a época Unix), `Time` / `TimeTz` (microsegundos), `Interval`, `Vector`, `Oid` e `Jsonb`.
- `OwnedDatum`: posúe textos, cadeas de bytes e vectores, e pode volver emprestalos como `Datum`.
- `PgInterval`: representación en tres partes de `interval` de PostgreSQL: meses, días e microsegundos; os meses e os días son magnitudes caléndricas, non duradas fixas.
- `RowSlice<'a>`: liña de `SmallVec` con 16 valores incrustados.
- `BatchChunk`: búfer de columnas de ancho fixo, mapa de bits de valores nulos e selección de liñas activas mediante `SelVec`; `SelVec` admitir a selección completa e as máscaras de bits.

### Tempo de espera esgotado

- `TimeoutKind`: cinco tipos de esgotamento de tempo —instrución, transacción, inactividade dentro dunha transacción, espera de bloqueo e inactividade da sesión—; `sqlstate` e `message` correspóndense con SQLSTATE e co texto orixinal de PostgreSQL 19, e `is_fatal` distingue entre `ERROR` e `FATAL`.
- `TimeoutCeiling`: límite máximo absoluto aplicado en calquera dos niveis —inquilino, base de datos ou rol—; `strict_multi_tenant` fornece o valor predeterminado para o illamento multinquilino; `0` indica que ese nivel non ten límite. `validate_child` rexeita configuracións de niveis fillos menos restritivas que as do nivel pai; `validate_explicit_set` rexeita tanto os valores que exceden o límite como o `0` explícito cando o nivel pai sexa distinto de cero (debe empregarse `RESET` para herdar); `clamp_to` axusta en tempo de execución a configuración existente ao nivel pai.
- `TimeoutCfg`: valores de tempo de espera solicitados pola sesión; `0` indica que non se solicitou ningún e non permite eludir ningún límite distinto de cero.
- `EffectiveTimeout`: `resolve` toma o valor mínimo distinto de cero entre a solicitude da sesión e os niveis de inquilino, base de datos e rol; `lock_ttl_cap_ms` só depende dos tres últimos niveis e non existe ningún límite global a nivel de proceso.
- `resolve_conn_limit`: toma o límite efectivo mínimo de conexións entre os tres niveis —inquilino, base de datos e rol—; `0` e valores negativos indican que ese nivel non ten límite ou que se debe herdar; se ningún dos tres niveis establece un límite, devólvese `0`.
- `TimeoutBudget`: tres grupos de prazos de caducidade en `Instant` para instrucións, transaccións e bloqueos; ofrece `effective_deadline`, `remaining_ms`, `remaining_dur` e `expired_kind`; en caso de empate, os bloqueos teñen prioridade, e o esgotamento do tempo da transacción notifícase antes por ser `FATAL`.

### Erros e utilidades

- `Error`: clasifica os erros; `sqlstate` mapea o SQLSTATE de PostgreSQL, `is_retryable` marca os conflitos reintentables e `to_pg_diag` convérteos en diagnósticos en liña.
- `PgDiag`: mapea os campos `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` do `ErrorResponse` de PostgreSQL v3; ofrece `with_detail`, `with_hint`, `with_position`, `with_object` e construtores para erros frecuentes.
- `pg_err`: 269 constantes SQLSTATE e 3603 plantillas de erro xeradas a partir de PostgreSQL 19 por `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` busca coincidencias de mensaxes mediante fragmentos literais e devolve o SQLSTATE correspondente.
- `Result<T>`: alias de resultado que sempre emprega `Error`.
- `crc32`, `now_us`: rexistran a verificación de integridade e un reloxo de granularidade groa a nivel de microsegundos.
