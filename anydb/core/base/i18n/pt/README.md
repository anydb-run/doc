# anydb_base

Tipos base compartilhados entre todas as camadas do anydb: identificadores de locatário e objeto, bits de permissão, intervalos de chaves, carimbos de versão, numéricos do PostgreSQL, `Datum` de cópia zero, micro-lotes colunares e erros unificados.

Depende apenas de `anydb_int` e não realiza IO. As camadas superiores o utilizam para descrever isolamento de locatários, limites de espaço de chaves, tipos online e semântica de falha.

`OwnedDatum`, `SqlDecimal` e os tipos de carimbo de data/hora são usados simultaneamente pelo motor SQL, pela codificação de linhas de `core/tuple` e pelo caminho de decodificação de `kv/tikv`. Por isso, os decimais de alta precisão e as dependências temporais permanecem compartilhados no nível do crate, sem dividir funcionalidades por dialecto SQL.

## Uso

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, TenantId};

fn main() -> Result<(), Error> {
  // O locatário 0 é reservado para o diretório do sistema; os locatários de negócio devem ser distintos de zero.
  let tenant = TenantId::new(7).check_user()?;
  assert_eq!(tenant.get(), 7);

  // Intervalo semifechado [prefix, strinc(prefix)); o prefixo com todos os bits 0xFF estende-se até o final do espaço de chaves.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // O tipo numeric do PostgreSQL suporta NaN e infinito positivo e negativo.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Os micro-lotes colunares armazenam colunas de largura fixa e usam um bitmap separado para registrar valores nulos.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interfaces

### Identificadores e permissões

- `TenantId`: identificador de locatário do tipo `u64`; `SYS` é 0 e fica reservado para o diretório do sistema; `check_user` rejeita locatários do sistema.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificadores de objetos de diretório e de quatro níveis de namespace (`ScopeId` é usado para isolamento de prefixo de modelos compartilhados no Mode A, e `ColId` também serve como Fory Tag ID).
- `RoleScope`: escopo administrativo da função, com os valores `ClusterSuperuser`, `TenantAdmin` e `DatabaseScoped`. A definição é única em todo o repositório; `to_u8` / `from_u8` são usados para codificação e decodificação de metadados.
- `StorageEpoch`: geração de armazenamento; `advance` é usado para truncar e isolar tarefas antigas em O(1).
- `PrivFlag`: bits de permissão `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` e `MAINTAIN`, com suporte a operações bit a bit e à combinação `ALL`.

### Camadas de armazenamento

- `StorageTier`: `Hot`, `Hybrid` e `Cold`; o caminho quente assume `Hot` por padrão.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly` e `ReadOnly`.
- `TierPolicy`: política de camada e de escrita para `Copy`; `HOT_ONLY` é o valor padrão sem sobrecarga, e `is_hot_only` e `allows_write` são `const fn`; `Cold` e `ReadOnly` recusam escritas.

### Intervalos de chaves

- `KeyBound`: três tipos de extremidade: `Unbounded`, `Included` e `Excluded`.
- `KeyRange`: intervalo semifechado `[begin, end)`, com `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` e `fingerprint`.
- `strinc`: o sucessor imediato de um prefixo; um prefixo vazio ou um prefixo com todos os bits `0xFF` retorna `None`.

### Versões e espaço de chaves

- `Tso`: Timestamp Oracle monótono de 64 bits alocado pelo PD do TiKV (46 bits superiores para milissegundos físicos + 18 bits inferiores para contador lógico), com `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valida o keyspace ID de 24 bits do TiKV API v2 (limite superior `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` produz os 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` fornece o limite superior exclusivo, e o keyspace final retorna `[b'y']` para corresponder à regra do TiKV de que `end_key` não pode ser vazio.
- `KeyPrefix`: prefixo de chave física com armazenamento inline na pilha (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`), com `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` e `range`.
- `RootScope`: domínio de isolamento raiz no nível do cluster TiKV, contendo `Default` (`"anydb"`), `Named` (construído com `named` e validado para ser não vazio e sem `'/'`) e `Id(KeyspaceId)`.

### Números e tipos

- `PgNumeric`: decimais finitos com suporte a `NaN`, `Infinity` e `-Infinity`, com ordenação compatível com o PostgreSQL; suporta análise, formatação e arredondamento semilocal para zero.
- `SqlType`: tipos nativos do PostgreSQL 19, tipos estendidos sem sinal e de alta largura (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), além dos tipos `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob` do MariaDB e do Oracle; `oid` / `from_oid` realizam o mapeamento bidirecional, e os tipos estendidos também fornecem mapeamento direto e reverso para OIDs de array.
- `OidMap`: mapeamento entre OIDs nativos do PostgreSQL e o intervalo fixo de extensões `EXT_BASE`.

### Modelo de dados

- `Datum<'a>`: decodificação sem cópia por meio de empréstimos de texto, strings de bytes e valores numéricos; também inclui `Date` (dias desde a época Unix), `Time` / `TimeTz` (microsegundos), `Interval`, `Vector`, `Oid` e `Jsonb`.
- `OwnedDatum`: possui texto, strings de bytes e vetores, podendo ser emprestado novamente como `Datum`.
- `PgInterval`: representação em três partes de `interval` do PostgreSQL, com meses, dias e microsegundos; meses e dias são quantidades calendáricas, não durações fixas.
- `RowSlice<'a>`: linha com 16 valores incorporados em `SmallVec`.
- `BatchChunk`: buffer de colunas de largura fixa, bitmap de nulos e `SelVec` para seleção de linhas ativas; `SelVec` suporta seleção total e máscaras de bits.

### Limite de tempo

- `TimeoutKind`: cinco tipos de limite de tempo — instrução, transação, inatividade dentro da transação, espera por bloqueio e inatividade da sessão; `sqlstate` e `message` correspondem ao SQLSTATE e à mensagem original do PostgreSQL 19; `is_fatal` distingue entre `ERROR` e `FATAL`.
- `TimeoutCeiling`: limite máximo rígido aplicado em qualquer um dos níveis de locatário, banco de dados ou função; `strict_multi_tenant` define o valor padrão para isolamento multilocatário; `0` indica que o nível não possui limite. `validate_child` rejeita configurações de subnível menos restritivas que as do pai; `validate_explicit_set` rejeita, quando o pai não é zero, tanto valores fora do limite quanto o `0` explícito (usando `RESET` para herdar); `clamp_to` ajusta em tempo de execução a configuração existente de acordo com o pai.
- `TimeoutCfg`: valores de limite de tempo solicitados pela sessão; `0` indica que nenhum foi solicitado e não pode contornar nenhum limite máximo não nulo.
- `EffectiveTimeout`: `resolve` retorna o menor valor não nulo entre a solicitação da sessão e os níveis de locatário, banco de dados e função; `lock_ttl_cap_ms` é determinado apenas pelos três últimos níveis, não existindo limite máximo global por processo.
- `resolve_conn_limit`: retorna o menor limite efetivo de conexões entre os três níveis de locatário, banco de dados e função; `0` e valores negativos indicam que o nível não possui limite ou herda o valor; se nenhum dos três níveis definir um limite, retorna `0`.
- `TimeoutBudget`: três grupos de prazos finais em `Instant` para instrução, transação e bloqueio, fornecendo `effective_deadline`, `remaining_ms`, `remaining_dur` e `expired_kind`; em caso de empate, o bloqueio tem prioridade; o limite de tempo da transação é reportado primeiro por ser `FATAL`.

### Erros e ferramentas

- `Error`: erro categorizado; `sqlstate` mapeia o SQLSTATE do PostgreSQL; `is_retryable` marca conflitos que podem ser reatentados; `to_pg_diag` converte para diagnóstico online.
- `PgDiag`: mapeia os campos `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` do `ErrorResponse` v3 do PostgreSQL, fornecendo `with_detail`, `with_hint`, `with_position`, `with_object` e construtores para erros frequentes.
- `pg_err`: 269 constantes de SQLSTATE e 3603 modelos de mensagem de erro gerados a partir do PostgreSQL 19 por `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` localiza a mensagem com base em fragmentos literais e retorna o SQLSTATE.
- `Result<T>`: alias para resultado que sempre usa `Error`.
- `crc32`, `now_us`: verificação de registro e relógio de granularidade grosseira em microssegundos.
