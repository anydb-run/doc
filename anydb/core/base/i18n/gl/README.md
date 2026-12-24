# anydb_base

Tipos básicos compartidos por todas as capas de anydb: identificadores de organización e obxectos, bits de permiso, rangos de claves, marcas de tempo de versión, tipos numéricos de PostgreSQL, `Datum` de copia cero, microlotes columnares e erros unificados.

Este módulo só depende de `anydb_int` e non realiza ningunha operación de E/S. Os módulos superiores utilízano para describir o illamento organizativo, os límites do espazo de claves, os tipos de transmisión en rede e a semántica de fallo.

`OwnedDatum`, `SqlDecimal` e os tipos de marca de tempo son empregados simultaneamente polo motor SQL, a codificación de filas de `core/tuple` e as rutas de descodificación de `kv/tikv`. Por iso, as dependencias relacionadas con decimais de alta precisión e co tempo permanecen compartidas a nivel de crate, sen dividirse en distintas funcionalidades segundo o dialecto SQL.

## Medición da CPU por solicitude

`cpu::CpuMeter` le o reloxo da CPU do fío cando unha tarefa asíncrona comeza e remata a súa execución. O tempo en espera ou bloqueado por redes e cerreaduras non se contabiliza. O límite temporal de CPU por execución para o grupo predeterminado do servizo xestionado é de 1 segundo.

`UsageSlice` é un rexistro fixo de 128 bytes que o núcleo de traballo entrega ao colector. `user_id` é o identificador estable do usuario da base de datos durante a autenticación; cero indica que non está asignado. `cpu_ns` reserva os nanosegundos de CPU do fío, que se agregan por usuario e despois se converten. O rol conectado e as contaxes de diagnóstico en microsegundos non participan na facturación.

## Exemplo de uso

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // A organización 0 está reservada para o directorio do sistema; as organizacións de negocio deben ter un valor distinto de cero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervalo pechado pola esquerda e aberto pola dereita: [prefix, strinc(prefix)); un prefixo composto integramente por 0xFF pode estenderse ata o final do espazo de claves.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Os tipos numéricos de PostgreSQL admiten NaN e os infinitos positivo e negativo.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Os microlotes columnares almacenan columnas de ancho fixo e empregan un bitmap independente para rexistrar os valores nulos.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaz

### Identidade e permisos

- `OrgId`: identificador de organización de tipo `u64`; `SYS` corresponde a 0 e está reservado para o directorio do sistema. `check_user` rexeita as organizacións do sistema.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：identificadores de obxectos de catro niveis de espazo de nomes e de directorio.
- `RoleScope`: ámbito de xestión dun rol — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. Esta definición é única en toda a base de código e ofrece os métodos `to_u8` / `from_u8` para codificar e descodificar os metadatos.
- `StorageEpoch`: xeración do almacenamento. `advance` permite realizar truncamentos en O(1) e illar as tarefas caducadas.
- `PrivFlag`: bits de permiso correspondentes a `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` e `MAINTAIN`; admiten operacións a nivel de bit e a combinación `ALL`.

### Capas de almacenamento

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; a ruta quente predeterminada é `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: estratexia de estratificación e escritura de `Copy`; `HOT_ONLY` é o valor predeterminado sen sobrecarga; `is_hot_only` e `allows_write` son `const fn`; tanto `Cold` como `ReadOnly` rexeitan as escrituras.

### Rangos de claves

- `KeyBound`: tres tipos de extremos — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: intervalo sem aberto `[begin, end)`; ofrece `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` e `fingerprint`.
- `strinc`: sucesor inmediato dun prefixo; se o prefixo está baleiro ou é integramente 0xFF, devolve `None`.

### Versión e espazo de claves

- `Tso`: oráculo de marcas de tempo crecentes e monótonas de 64 bits asignado polo TiKV PD (46 bits superiores para milisegundos físicos + 18 bits inferiores para o contador lóxico); ofrece `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: ID de 24 bits do espazo de claves do clúster para validar a API v2 de TiKV (limite superior `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` devolve 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` devolve o límite exclusivo, e o último espazo de claves devolve `[b'y']` para cumprir a regra de TiKV de que `end_key` non pode estar baleiro.
- `KeyPrefix`: prefixo de clave físico integrado na pila (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); ofrece `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` e `range`.
- `RootScope`: ámbito de illamento raíz a nivel de clúster de TiKV, que inclúe `Default` (`"anydb"`), `Named` (construído mediante `named`; compróbase que non estea baleiro nin conteña `'/'`) e `Id(KeyspaceId)`.

### Numéricos e tipos

- `PgNumeric`: decimais finitos, `NaN`, `Infinity` e `-Infinity`; a orde segue a de PostgreSQL e admite análise, formateo e arredondamento semiafastado de cero.
- `SqlType`: tipos integrados de PostgreSQL 19, tipos sen signo e tipos estendidos amplos (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), así como `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob` de MariaDB e Oracle; `oid` / `from_oid` permiten a conversión bidireccional, e os tipos estendidos tamén inclúen mapeos de OID de arrays en sentido directo e inverso.
- `OidMap`: OID nativos de PostgreSQL e o rango fixo de extensión `EXT_BASE`.

### Modelo de datos

- `Datum<'a>`: permite a descodificación sen copia mediante a reutilización de textos, cadeas de bytes e valores numéricos; tamén inclúe `Date` (número de días desde a era Unix), `Time` / `TimeTz` (en microsegundos), `Interval`, `Vector`, `Oid` e `Jsonb`.
- `OwnedDatum`: posúe textos, cadeas de bytes e vectores; poden devolvérseos como `Datum`.
- Tipo `interval` de PostgreSQL representado por tres compoñentes: meses, días e microsegundos. Os meses e os días son magnitudes baseadas no calendario, non valores de duración fixa.
- Estrutura de fila que integra directamente 16 valores nunha `SmallVec`.
- Contén un búfer de columnas de ancho fixo, un mapa de bits de valores nulos e un `SelVec` para a selección de filas activas; `SelVec` admite a selección total e máscaras de bits.

### Tempo de espera esgotado

- Cinco categorías de expiración: instrución, transacción, inactividade dentro dunha transacción, espera de bloqueo e inactividade da sesión. `sqlstate` e `message` corresponden ao SQLSTATE e ao texto orixinal da mensaxe de PostgreSQL 19; `is_fatal` distingue entre `ERROR` e `FATAL`.
- Límite máximo estrito aplicado a nivel de organización, base de datos ou rol. `strict_multi_org` proporciona un valor predeterminado para o illamento multiorganización; `0` indica que non hai límite nese nivel. `validate_child` rexeita configuracións filiais máis flexibles ca as do nivel pai; `validate_explicit_set` rexeita valores fóra de rango e tamén o `0` establecido explicitamente cando o pai non é cero (para herdalo, use `RESET`); `clamp_to` axusta en tempo de execución a configuración existente para que se ajuste ao límite do nivel pai.
- Valor de expiración solicitado pola sesión; `0` indica que non se solicitou ningunha e que non se pode eludir ningún límite distinto de cero.
- `resolve` escolle o valor non cero máis pequeno entre os catro niveis (solicitado pola sesión, organización, base de datos e rol); `lock_ttl_cap_ms` só depende dos tres últimos niveis e non establece ningún límite global a nivel de proceso.
- `resolve_conn_limit`: escolle o límite mínimo válido de conexións entre os niveis de organización, base de datos e rol; `0` ou un valor negativo indican que non hai límite nese nivel ou que se debe herdar do nivel superior. Se ningún dos tres niveis ten un límite establecido, devolve `0`.
- Contén tres conxuntos de prazos límite de tipo `Instant` para instrucións, transaccións e bloqueos, e ofrece `effective_deadline`, `remaining_ms`, `remaining_dur` e `expired_kind`. En caso de coincidencia, a expiración do bloqueo ten prioridade; a da transacción actívase primeiro, xa que o seu nivel é `FATAL`.

### Erros e utilidades

- Erros clasificados. `sqlstate` corresponde ao SQLSTATE de PostgreSQL, `is_retryable` marca os conflitos reintentables e `to_pg_diag` convérteos en información de diagnóstico para a transmisión en rede.
- Mapea os campos `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` do `ErrorResponse` v3 de PostgreSQL; ofrece `with_detail`, `with_hint`, `with_position`, `with_object` e construtores para escenarios de erro habituais.
- `pg_err`: 269 constantes SQLSTATE e 3.603 modelos de mensaxes de erro xerados a partir de PostgreSQL 19 por `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` localiza as mensaxes mediante coincidencias de fragmentos literais e devolve o SQLSTATE correspondente.
- `Result<T>`: un alias de resultado que sempre emprega `Error`.
- `crc32`, `now_us`: rexistran a suma de verificación e un reloxo de granularidade aproximada con precisión de microsegundos.
