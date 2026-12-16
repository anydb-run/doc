# anydb_base

Tipos fundamentais compartidos en todas as capas de anydb: identificadores de org e de obxectos, bits de privilexios, rangos de claves, selos de versión, numéricos de PostgreSQL, `Datum` de copia cero, microlotes columnares e erros unificados.

Só depende de `anydb_int` e non realiza ningunha entrada/saída. As capas superiores utilízano para describir o illamento de org, os límites do espazo de claves, os tipos de rede e a semántica de fallos.

`OwnedDatum`, `SqlDecimal` e os tipos de marca temporal son empregados simultaneamente polo motor SQL, a codificación de filas de `core/tuple` e a ruta de descodificación de `kv/tikv`. Polo tanto, as dependencias de decimais de alta precisión e de tempo permanecen compartidas a nivel do crate e non se dividen en funcións por dialecto SQL.

## Uso

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // A org 0 está reservada para o catálogo do sistema; as orgs de negocio deben ser distintas de cero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervalo semiaberto [prefix, strinc(prefix)); un prefixo composto integramente por 0xFF esténdese ata o final do espazo de claves.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // O numérico de PostgreSQL admite NaN e infinito positivo/negativo.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Os microlotes columnares almacenan columnas de ancho fixo e empregan un mapa de bits separado para rexistrar os valores nulos.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaz

### Identidade e privilexios

- `OrgId`: un identificador de org de tipo `u64`; `SYS` é 0 e está reservado para o catálogo do sistema. `check_user` rexeita a org do sistema.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificadores de obxectos do catálogo e do espazo de nomes de catro niveis (`ScopeId` proporciona o illamento inicial para as plantillas compartidas do Modo A; `ColId` tamén serve como ID de etiqueta de Fory).
- `RoleScope`: o alcance administrativo dun rol — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. É a única definición en todo o repositorio; `to_u8` / `from_u8` están dispoñibles para codificar e descodificar metadatos.
- `StorageEpoch`: a xeración do almacenamento. `advance` utilízase para realizar un recorte en O(1) e illar as tarefas obsoletas.
- `PrivFlag`: bits de privilexio para `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` e `MAINTAIN`, con soporte para operacións bit a bit e a combinación `ALL`.

### Capas de almacenamento

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; a ruta quente predetermina `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: estratificación e política de escritura para `Copy`; `HOT_ONLY` é o predeterminado sen sobrecarga; `is_hot_only` e `allows_write` son `const fn`; tanto `Cold` como `ReadOnly` rexeitan escritas.

### Rangs de claves

- `KeyBound`: tres tipos de extremos — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: intervalo semiaberto `[begin, end)`; ofrece `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` e `fingerprint`.
- `strinc`: sucesor inmediato dun prefixo; devolve `None` para un prefixo baleiro ou un prefixo composto integramente por `0xFF`.

### Versión e espazo de claves

- `Tso`: un oráculo de marca temporal monótono de 64 bits asignado polo TiKV PD (46 bits superiores de milisegundos físicos + 18 bits inferiores de contador lóxico); ofrece `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valida o ID de 24 bits do espazo de claves do clúster para a API v2 de TiKV (limite superior `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` produce 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` dá o límite superior exclusivo, devolvendo `[b'y']` para o último espazo de claves que cumpra a regra de `end_key` non baleiro de TiKV.
- `KeyPrefix`: prefixo de clave física nunha pila inline (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); ofrece `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` e `range`.
- `RootScope`: ámbito de illamento raíz a nivel de clúster TiKV, que contén `Default` (`"anydb"`), `Named` (construído mediante `named`; validado non baleiro e sen `/`) e `Id(KeyspaceId)`.

### Numéricos e tipos

- `PgNumeric`: decimais finitos, ademais de `NaN`, `Infinity` e `-Infinity`; a orde segue PostgreSQL; admite análise, formato e arredondamento medio afastado de cero.
- `SqlType`: tipos integrados de PostgreSQL 19, tipos estendidos sen signo e de anchura ampla (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), e tamén `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` de MariaDB e Oracle; `oid` / `from_oid` son bidireccionais, e os tipos estendidos tamén inclúen mapeos de OID de arrays en ambos os sentidos.
- `OidMap`: OID nativo de PostgreSQL e rango fixo de extensión `EXT_BASE`.

### Modelo de datos

- `Datum<'a>`: toma a prestado texto, cadeas de bytes e valores numéricos para unha descodificación sen copia; tamén inclúe `Date` (días desde a época Unix), `Time` / `TimeTz` (microsegundos), `Interval`, `Vector`, `Oid` e `Jsonb`.
- `OwnedDatum`: posúe texto, cadeas de bytes e vectores, e pode ser tomado de novo a prestado como `Datum`.
- `PgInterval`: Representación de tres compoñentes do `interval` de PostgreSQL en meses, días e microsegundos, onde os meses e os días son magnitudes baseadas no calendario, non duracións fixas.
- `RowSlice<'a>`: Unha fila que incorpora 16 valores dentro dun `SmallVec`.
- `BatchChunk`: Un búfer de columna de ancho fixo, un mapa de nulos e un `SelVec` para a selección de filas activas; `SelVec` permite seleccionar todas as filas e empregar máscaras de bits.

### Tempo de espera esgotado

- `TimeoutKind`: Cinco categorías de tempo de espera esgotado: instrución, transacción, inactividade dentro dunha transacción, espera por bloqueo e inactividade da sesión. `sqlstate` e `message` mapean respectivamente ao SQLSTATE e ao texto orixinal da mensaxe de PostgreSQL 19; `is_fatal` distingue entre `ERROR` e `FATAL`.
- `TimeoutCeiling`: Un límite máximo estrito imposto a nivel de organización, base de datos ou rol. `strict_multi_org` fornece o valor predeterminado para o illamento multiorganización; `0` significa que non hai límite nese nivel. `validate_child` rexeita unha configuración de nivel fillo que sexa menos restritiva ca a do seu nivel pai; `validate_explicit_set` rexeita tanto os valores fóra de rango como un `0` explícito cando o nivel pai é distinto de cero (use `RESET` para herdalo no seu lugar); `clamp_to` restrinxe en tempo de execución as configuracións existentes ata o límite máximo do nivel pai.
- `TimeoutCfg`: O valor de tempo de espera esgotado solicitado pola sesión; `0` significa que non se solicitou e que non pode eludir ningún límite máximo distinto de cero.
- `EffectiveTimeout`: `resolve` escolle o valor non cero máis pequeno entre os catro niveis: solicitude da sesión, organización, base de datos e rol; `lock_ttl_cap_ms` determínase unicamente polos tres últimos niveis, sen ningún límite global a nivel de proceso.
- `resolve_conn_limit`: Escolle o límite efectivo de conexións máis pequeno entre os niveis de organización, base de datos e rol; `0` ou un valor negativo significa que non hai límite ou que se herda nese nivel. Se ningún dos tres niveis establece un límite, devolve `0`.
- `TimeoutBudget`: Tres conxuntos de prazos de tipo `Instant` para instrucións, transaccións e bloqueos, que expoñen `effective_deadline`, `remaining_ms`, `remaining_dur` e `expired_kind`. En caso de empate, os tempos de espera esgotado dos bloqueos teñen prioridade; os das transaccións preséntanse primeiro porque son `FATAL`.

### Erros e utilidades

- `Error`: Erros categorizados. `sqlstate` mapea ao SQLSTATE de PostgreSQL, `is_retryable` sinala conflitos reintentables e `to_pg_diag` convérteos nun diagnóstico para a rede.
- `PgDiag`: Mapea os campos `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` do `ErrorResponse` de PostgreSQL v3; ofrece `with_detail`, `with_hint`, `with_position`, `with_object` e construtores para casos de erro habituais.
- `pg_err`: 269 constantes SQLSTATE e 3.603 modelos de mensaxes de erro xerados a partir de PostgreSQL 19 por `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` identifica mensaxes mediante fragmentos literais e devolve o SQLSTATE.
- `Result<T>`: Un alias de resultado que sempre emprega `Error`.
- `crc32`, `now_us`: Rexistra sumas de comprobación e un reloxo de granularidade groseira con resolución en microsegundos.
