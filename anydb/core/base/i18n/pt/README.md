# anydb_base

Tipos básicos compartilhados entre todas as camadas do anydb: identificadores de organização e objeto, flags de permissão, intervalos de chaves, timestamps de versão, tipos numéricos do PostgreSQL, `Datum` de cópia zero, micro-lotes colunares e erros unificados.

Este módulo depende apenas de `anydb_int` e não realiza nenhuma operação de I/O. Os módulos de nível superior o utilizam para descrever o isolamento organizacional, os limites do espaço de chaves, os tipos de transmissão de rede e a semântica de falha.

`OwnedDatum`, `SqlDecimal` e os tipos de timestamp são usados simultaneamente pelo motor SQL, pela codificação de linhas de `core/tuple` e pelo caminho de decodificação de `kv/tikv`. Por isso, as dependências relacionadas a decimais de alta precisão e tempo permanecem compartilhadas no nível do crate, sem serem divididas em funcionalidades distintas por dialecto SQL.

## Medição de CPU por requisição

`cpu::CpuMeter` lê o clock da CPU da thread no início e no fim da execução de tarefas assíncronas. O tempo em espera por rede ou bloqueios não é contabilizado. O limite de CPU por execução para o grupo padrão de serviços gerenciados é de 1 segundo.

`UsageSlice` é um registro fixo de 128 bytes entregue pelos núcleos de trabalho ao coletor. `user_id` é o identificador estável do usuário do banco de dados durante a autenticação; zero indica que não há usuário associado. `cpu_ns` armazena os nanossegundos de CPU da thread, que são agregados por usuário e depois convertidos. O papel de login e as contagens de diagnóstico em microssegundos não participam da cobrança.

## Exemplo de uso

```rust
use std::str::FromStr;

use anydb_base::{BatchChunk, Datum, Error, KeyRange, PgNumeric, SqlType, OrgId};

fn main() -> Result<(), Error> {
  // A organização 0 é reservada para o diretório do sistema; as organizações de negócio devem ter um valor diferente de zero.
  let org = OrgId::new(7).check_user()?;
  assert_eq!(org.get(), 7);

  // Intervalo fechado à esquerda e aberto à direita: [prefix, strinc(prefix)); um prefixo composto inteiramente por 0xFF pode ser estendido até o final do espaço de chaves.
  let range = KeyRange::prefix_range(b"user:");
  assert!(range.contains(b"user:1"));

  // Os tipos numéricos do PostgreSQL suportam NaN, infinito positivo e infinito negativo.
  let value = PgNumeric::from_str("12.34")?;
  assert_eq!(value.to_string(), "12.34");

  // Os micro-lotes colunares armazenam colunas de largura fixa e utilizam um bitmap separado para registrar valores nulos.
  let mut chunk = BatchChunk::new(&[SqlType::Int4])?;
  chunk.push_row(&[Datum::Int4(7)])?;
  assert_eq!(chunk.get(0, 0)?, Datum::Int4(7));
  Ok(())
}
```

## Interface

### Identidade e permissões

- `OrgId`: identificador de organização do tipo `u64`; `SYS` corresponde a 0 e é reservado para o diretório do sistema. `check_user` rejeita a organização do sistema.
- `DatabaseId`、`SchemaId`、`TableId`、`ColId`、`IndexId`、`RoleId`、`Oid`：identificadores de objetos de namespace e diretório de quatro níveis。
- `RoleScope`: escopo de gerenciamento de uma função — `ClusterSuperuser`, `OrgAdmin` e `DatabaseScoped`. Esta definição é única em toda a base de código; fornece os métodos `to_u8` e `from_u8` para codificação e decodificação de metadados.
- `StorageEpoch`: geração de armazenamento. `advance` é usado para implementar truncamento em O(1) e isolar tarefas expiradas.
- `PrivFlag`: flags de permissão correspondentes a `USAGE`, `CREATE`, `CONNECT`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` e `MAINTAIN`, com suporte a operações bit a bit e à combinação `ALL`.

### Camadas de armazenamento

- `StorageTier`: `Hot`, `Hybrid` e `Cold`; o caminho quente assume `Hot` por padrão.
- `TierWritePolicy`: `ReadWrite`, `AppendOnly`, `ReadOnly`.
- `TierPolicy`: política de estratificação e escrita para `Copy`; `HOT_ONLY` é o valor padrão sem custo adicional; `is_hot_only` e `allows_write` são `const fn`; `Cold` e `ReadOnly` recusam escritas.

### Intervalos de chaves

- `KeyBound`: três tipos de extremidades — `Unbounded`, `Included` e `Excluded`.
- `KeyRange`: intervalo semiaberto `[begin, end)`; fornece `new`, `checked`, `all`, `prefix_range`, `contains`, `is_empty` e `fingerprint`.
- `strinc`: sucessor direto de um prefixo; um prefixo vazio ou um prefixo composto inteiramente por `0xFF` retorna `None`.

### Versão e espaço de chaves

- `Tso`: oráculo de timestamp monotônico de 64 bits alocado pelo TiKV PD (46 bits superiores para milissegundos físicos + 18 bits inferiores para contador lógico); fornece `compose`, `physical_ms`, `logical`, `to_be_bytes` e `from_be_bytes`.
- `KeyspaceId`: ID de 24 bits do espaço de chaves do cluster para validação da API v2 do TiKV (limite superior `MAX_KEYSPACE_ID = 0x00FF_FFFF`); `api_v2_prefix` retorna os 4 bytes `[b'x', b2, b1, b0]`; `api_v2_upper_bound` retorna o limite superior exclusivo, e o último espaço de chaves retorna `[b'y']` para seguir a regra do TiKV de que `end_key` não pode ser vazio.
- `KeyPrefix`: prefixo de chave físico inline na pilha (`SmallVec<[u8; KEYSPACE_PREFIX_LEN]>`); fornece `from_keyspace`, `from_slice`, `pack` e `strip`, `pack_range` e `range`.
- `RootScope`: escopo de isolamento raiz no nível do cluster TiKV, que inclui `Default` (`"anydb"`), `Named` (construído por meio de `named`; valida que não seja vazio e não contenha `'/'`) e `Id(KeyspaceId)`.

### Numéricos e tipos

- `PgNumeric`: decimais finitos, `NaN`, `Infinity` e `-Infinity`; a ordenação segue o PostgreSQL; suporta análise, formatação e arredondamento semirredondo para longe de zero.
- `SqlType`: tipos nativos do PostgreSQL 19, tipos sem sinal e de extensão ampla (`i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128`, `vector`), além dos tipos `year`, `set64`, `binary_float`, `binary_double`, `raw`, `blob` e `clob` do MariaDB e Oracle; `oid` e `from_oid` permitem conversão bidirecional; os tipos de extensão também carregam mapeamentos de OID de array diretos e inversos.
- `OidMap`: OIDs nativos do PostgreSQL e o intervalo fixo de extensão `EXT_BASE`.

### Modelo de dados

- `Datum<'a>`: realiza a decodificação sem cópia para texto, strings de bytes e valores; também inclui `Date` (número de dias desde a era Unix), `Time` / `TimeTz` (microssegundos), `Interval`, `Vector`, `Oid` e `Jsonb`.
- `OwnedDatum`: possui texto, strings de bytes e vetores, podendo ser emprestado novamente como `Datum`.
- tipo `interval` do PostgreSQL representado por três componentes — mês, dia e microssegundos — em que mês e dia são grandezas temporais baseadas no calendário, e não valores de duração fixa.
- Estrutura de linha com 16 valores armazenados diretamente inline dentro de um `SmallVec`.
- Contém um buffer de colunas de largura fixa, um bitmap de nulos e um `SelVec` para seleção de linhas ativas; `SelVec` suporta seleção total e máscaras de bits.

### Limite de tempo

- Cinco categorias de tempo limite — instrução, transação, ociosidade dentro da transação, espera por bloqueio e ociosidade da sessão. `sqlstate` e `message` correspondem ao SQLSTATE e ao texto original da mensagem do PostgreSQL 19; `is_fatal` distingue entre `ERROR` e `FATAL`.
- Limite máximo rígido aplicado no nível da organização, do banco de dados ou do papel. `strict_multi_org` fornece um valor padrão para o isolamento multiorganização; `0` indica que não há limite nesse nível. `validate_child` rejeita configurações de subnível menos restritivas que as do pai; `validate_explicit_set` rejeita valores fora do intervalo e o valor `0` definido explicitamente quando o pai não é zero (use `RESET` para herdar); `clamp_to` restringe em tempo de execução a configuração existente para que ela obedeça ao limite do pai.
- Valor de tempo limite solicitado pela sessão; `0` indica que nenhum foi solicitado e que nenhum limite não nulo pode ser contornado.
- `resolve` seleciona o menor valor não nulo entre os quatro níveis — sessão, organização, banco de dados e papel; `lock_ttl_cap_ms` é determinado apenas pelos três últimos níveis e não possui um limite global por processo.
- `resolve_conn_limit`: seleciona o menor limite válido de conexões entre os níveis de organização, banco de dados e papel; `0` ou um valor negativo indica que não há limite nesse nível ou que se deve herdar do nível superior. Se nenhum dos três níveis tiver um limite definido, retorna `0`.
- Contém três conjuntos de prazos finais do tipo `Instant` — para instruções, transações e bloqueios — e fornece `effective_deadline`, `remaining_ms`, `remaining_dur` e `expired_kind`. Em caso de simultaneidade, o tempo limite do bloqueio tem prioridade; o da transação é acionado primeiro, pois seu nível é `FATAL`.

### Erros e utilitários

- Erro categorizado. `sqlstate` corresponde ao SQLSTATE do PostgreSQL, `is_retryable` marca conflitos que podem ser reexperimentados, e `to_pg_diag` os converte em informações de diagnóstico para transmissão pela rede.
- Mapeia os campos `C`/`M`/`D`/`H`/`P`/`s`/`t`/`c`/`n`/`d` do `ErrorResponse` v3 do PostgreSQL; oferece `with_detail`, `with_hint`, `with_position`, `with_object` e construtores para cenários comuns de erro.
- `pg_err`: 269 constantes de SQLSTATE e 3.603 modelos de mensagens de erro gerados a partir do PostgreSQL 19 por `tool/pgErrSync.js`; `lookup_errmsg_sqlstate` localiza a mensagem por meio da correspondência de fragmentos literais e retorna o SQLSTATE.
- `Result<T>`: um alias para um resultado que sempre utiliza `Error`.
- `crc32`, `now_us`: registra o checksum e um relógio de granularidade grosseira com precisão de microssegundos.
