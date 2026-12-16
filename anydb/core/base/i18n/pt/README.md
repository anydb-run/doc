# anydb_base

Tipos fundamentais compartilhados entre todas as camadas do anydb: identificadores de org e de objeto, bits de privilégio, intervalos de chaves, carimbos de versão, numéricos do PostgreSQL, `Datum` sem cópia, micro-lotes colunares e erros unificados.

Depende apenas de `anydb_int` e não realiza nenhuma operação de I/O. As camadas superiores o utilizam para descrever o isolamento de org, limites do espaço de chaves, tipos de protocolo e semântica de falha.

`OwnedDatum`, `SqlDecimal` e os tipos de timestamp são usados simultaneamente pelo motor SQL, pela codificação de linhas de `core/tuple` e pelo caminho de decodificação de `kv/tikv`. Por isso, as dependências de decimais de alta precisão e de tempo permanecem compartilhadas no nível do crate, sem serem divididas por dialecto SQL.

## Uso

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // A org 0 é reservada para o catálogo do sistema; as orgs de negócio devem ser diferentes de zero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervalo semiaberto [prefixo, strinc(prefixo)); um prefixo composto inteiramente por 0xFF estende-se até o final do espaço de chaves.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // O tipo numérico do PostgreSQL suporta NaN e infinito positivo/negativo.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Micro-lotes colunares armazenam colunas de largura fixa e utilizam um bitmap separado para registrar valores nulos.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interface

### Identidade e Privilégios

- `OrgId`: um identificador de org do tipo `u64`; `SYS` é 0 e está reservado para o catálogo do sistema. `check_user` rejeita a org do sistema.
- `DatabaseId`, `SchemaId`, `TableId`, `ScopeId`, `ColId`, `IndexId`, `RoleId`, `Oid`: identificadores de objetos de catálogo e de namespace de quatro níveis (`ScopeId` fornece isolamento inicial para modelos compartilhados do Mode A; `ColId` também serve como ID da Tag Fory).
- `RoleScope`: o alcance administrativo de uma função — `ClusterSuperuser`, `OrgAdmin`, `DatabaseScoped`. É a única definição em todo o repositório; `to_u8` / `from_u8` são fornecidos para codificação e decodificação de metadados.
- `StorageEpoch`: a geração do armazenamento. `advance` é usado para truncamento em O(1) e para isolar tarefas obsoletas.
- `PrivFlag`: bits de privilégio para `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` e `MAINTAIN`, com suporte a operações bit a bit e à combinação `ALL`.

### Camadas de armazenamento

- `StorageTier`: `Hot`, `Hybrid`, `Cold`; o caminho quente padrão é `Hot`.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: camadação e política de escrita para `Copy`; `HOT_ONLY` é o padrão sem sobrecarga; `is_hot_only` e `allows_write` são `const fn`; `Cold` ou `ReadOnly` ambos rejeitam escritas.

### Intervalos de chaves

- `KeyBound`: três tipos de extremidade — `Unbounded`, `Included`, `Excluded`.
- `KeyRange`: intervalo semiaberto `[begin, end)`; fornece `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` e `fingerprint`.
- `strinc`: sucessor imediato de um prefixo; retorna `None` para um prefixo vazio ou um prefixo todo-`0xFF`.

### Versão e espaço de chaves

- `Tso`: um Oracle de Timestamp monotônico de 64 bits alocado pelo TiKV PD (46 bits de ordem superior de milissegundos físicos + 18 bits de ordem inferior de contador lógico); fornece `compose`, `physical_ms`, `logical`, `to_be_bytes` / `from_be_bytes`.
- `KeyspaceId`: valida o ID de espaço de chaves de cluster de 24 bits para a API v2 do TiKV (limite superior `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` produz 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` fornece o limite superior exclusivo, retornando `[b'y']` para o último espaço de chaves que corresponde à regra de `end_key` não vazia do TiKV.
- `KeyPrefix`: prefixo de chave física em uma pilha inline (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); fornece `from_keyspace`, `from_slice`, `pack` / `strip`, `pack_range` e `range`.
- `RootScope`: escopo de isolamento raiz em nível de cluster do TiKV, contendo `Default` (`"anydb"`), `Named` (construído via `named`; validado como não vazio e sem `'/'`) e `Id(KeyspaceId)`.

### Numéricos e tipos

- `PgNumeric`: decimais finitos além de `NaN`, `Infinity`, `-Infinity`; a ordenação segue o PostgreSQL; suporta análise, formatação e arredondamento a meio longe de zero.
- `SqlType`: tipos integrados do PostgreSQL 19, tipos estendidos sem sinal e amplos (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), além de `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob`, `clob` do MariaDB e Oracle; `oid` / `from_oid` são bidirecionais, e os tipos estendidos também carregam mapeamentos de OID de array direcional/reverso.
- `OidMap`: OID nativo do PostgreSQL e intervalo de extensão fixo `EXT_BASE`.

### Modelo de dados

- `Datum<'a>`: empresta texto, strings de bytes e valores numéricos para decodificação sem cópia; também inclui `Date` (dias desde a época Unix), `Time` / `TimeTz` (microsegundos), `Interval`, `Vector`, `Oid` e `Jsonb`.
- `OwnedDatum`: possui texto, strings de bytes e vetores, e pode ser re-emprestado como `Datum`.
- `PgInterval`: Representação de três componentes do `interval` do PostgreSQL em meses, dias e microssegundos, onde meses e dias são quantidades baseadas no calendário, e não durações fixas.
- `RowSlice<'a>`: Uma linha que incorpora 16 valores dentro de uma `SmallVec`.
- `BatchChunk`: Um buffer de coluna de largura fixa, um bitmap de nulos e uma `SelVec` para seleção de linhas ativas; a `SelVec` suporta a seleção de todas as linhas e máscaras de bits.

### Limite de tempo

- `TimeoutKind`: Cinco categorias de limite de tempo — instrução, transação, ocioso em transação, espera por bloqueio e sessão ociosa. `sqlstate` e `message` mapeiam para o SQLSTATE e a mensagem original do PostgreSQL 19; `is_fatal` distingue `ERROR` de `FATAL`.
- `TimeoutCeiling`: Um teto rígido imposto no nível da organização, do banco de dados ou da função. `strict_multi_org` fornece o padrão para isolamento multiorganização; `0` significa que não há limite nesse nível. `validate_child` rejeita uma configuração de nível filho mais flexível que a do pai; `validate_explicit_set` rejeita tanto valores fora do intervalo quanto um `0` explícito quando o pai for diferente de zero (use `RESET` para herdar em vez disso); `clamp_to` restringe as configurações existentes em tempo de execução ao teto do pai.
- `TimeoutCfg`: O valor de limite de tempo solicitado pela sessão; `0` significa que não foi solicitado e não pode contornar nenhum teto diferente de zero.
- `EffectiveTimeout`: `resolve` escolhe o menor valor diferente de zero entre os quatro níveis — solicitação da sessão, organização, banco de dados e função; `lock_ttl_cap_ms` é determinado exclusivamente pelos três últimos níveis, sem um limite global no nível do processo.
- `resolve_conn_limit`: Escolhe o menor limite efetivo de conexões entre os níveis de organização, banco de dados e função; `0` ou um valor negativo significa que não há limite ou que se deve herdar nesse nível. Se nenhum dos três níveis definir um limite, retorna `0`.
- `TimeoutBudget`: Três conjuntos de prazos em `Instant` para instruções, transações e bloqueios, expondo `effective_deadline`, `remaining_ms`, `remaining_dur` e `expired_kind`. Em caso de empate, os limites de tempo de bloqueio têm prioridade; os limites de tempo de transação são apresentados primeiro, pois são `FATAL`.

### Erros e utilitários

- `Error`: Erros categorizados. `sqlstate` mapeia para o SQLSTATE do PostgreSQL, `is_retryable` sinaliza conflitos que podem ser reexperimentados, e `to_pg_diag` converte para um diagnóstico a ser enviado pela rede.
- `PgDiag`: Mapeia os campos `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` do `ErrorResponse` v3 do PostgreSQL; fornece `with_detail`, `with_hint`, `with_position`, `with_object` e construtores para casos comuns de erro.
- `pg_err`: 269 constantes SQLSTATE e 3.603 modelos de mensagens de erro gerados a partir do PostgreSQL 19 por `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` associa mensagens por fragmentos literais e retorna o SQLSTATE.
- `Result<T>`: Um alias de resultado que sempre utiliza `Error`.
- `crc32`, `now_us`: Registra checksums e um relógio de granularidade grosseira com resolução de microssegundos.
