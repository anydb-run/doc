# anydb_pg_proto

Codificador e decodificador do protocolo de linha PostgreSQL v3, implementado inteiramente em Rust: suporta mensagens de front-end e back-end, handshake SCRAM-SHA-256 bidirecional, formatos de texto e binários interoperáveis com `anydb_base::Datum`, além dos codificadores `CopyBoth` e `pgoutput` v1–v4 para replicação lógica.

Sem dependências de tempo de execução assíncrono e sem manter a propriedade do socket. As mensagens emprestam diretamente os bytes recebidos; a codificação escreve em um `WireBuf` implementado pelo chamador, que a camada de rede pode escrever diretamente em um buffer de envio poolizado e preencher no local o campo de comprimento de quatro bytes. A fragmentação e a fusão de quadros são tratadas pela camada de rede; este crate apenas valida o número de bytes e de parâmetros de cada quadro.

Para consultas estendidas, os OIDs dos parâmetros de `Parse`, os valores dos parâmetros e os códigos de formato de `Bind` são armazenados de forma inline dentro de tamanhos comuns (8 parâmetros, 2 códigos de formato); essas listas não alocam no heap para cada mensagem. A alocação no heap só é acionada quando a capacidade inline é excedida.

A fase de inicialização suporta as versões v3.0 a v3.2: o comprimento da chave de `CancelRequest` e `BackendKeyData` é derivado do comprimento lido em linha; no v3.2, a chave pode ter de 4 a 256 bytes. `PG19_PARAMETER_STATUS` lista os parâmetros padrão que o servidor deve reportar após a conclusão da inicialização do PG 19.

## Usage

### Messages and Frames

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Os parâmetros de inicialização são emprestados do builder; devem permanecer válidos até a conclusão da codificação
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query e Sync são duas mensagens adjacentes; o analisador as extrai sequencialmente do mesmo fatiamento de bytes
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Inteiros estendidos usam OID fixo e formato binário big-endian
  let mut binary = Vec::new();
  encode_datum_binary(Datum::Int128(i128::MIN), &mut binary)?;
  let mut buf = DecodeBuf::new();
  assert_eq!(
    buf.decode_binary(SqlType::Int128, &binary)?,
    Datum::Int128(i128::MIN)
  );

  Ok(())
}
```

Consulte `examples/wire_round_trip.rs` para ver um exemplo completo.

Os resultados da decodificação emprestam os bytes de entrada, portanto, a mensagem anterior deve ser descartada antes da próxima análise.

### Autenticação

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Em ambiente de produção, o validador vem de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Um nonce fixo garante a reprodutibilidade; o servidor pode alternar para ServerExchange::random
  let mut server = ServerExchange::with_nonce_text(&secret, "server-nonce")?;
  let mut client = ClientExchange::with_nonce_text("alice", "pencil", "client-nonce")?;

  let client_first = client.first();
  let server_first = server.client_first(&client_first)?;
  let client_final = client.final_message(&server_first)?;
  let server_final = server.client_final(&client_final)?;
  client.verify_server_final(&server_final)?;

  Ok(())
}
```

Consulte `examples/scram_handshake.rs` para ver um exemplo completo.

## API

### Inicialização e Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; o `secret` em `CancelRequest` é um fatiamento emprestado, com comprimento limitado a 4–256 bytes. Os parâmetros de inicialização expõem os acessadores `user`, `database`, `options` e `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: números de versão do protocolo; `SslRequest { direct }` indica uma conexão TLS direta, cujo primeiro byte é o TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parâmetros de negociação de inicialização do PG 19.
- `StartupParamBuilder`: concatena pares de parâmetros `name\0value`; `StartupParam` empresta seu iterador de bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: determina se o marcador compartilhado `p` será analisado como senha em texto simples/MD5 ou como resposta SASL.

### Back-End

- `BeMessage`: inclui todos os `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone` e `CopyFail`.
- `ErrorResponse`: campos completos `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinco bytes; condições comuns são fornecidas como constantes associadas; incluem timeout de transação `25P04`, timeout de transação ociosa `25P03`, trava indisponível `55P03`, timeout de sessão ociosa `57P05`, falha de transação `25P02`, deadlock `40P01` e operação proibida em transação ativa `25001`.
- `FieldDescription`: nome da coluna, OID da tabela, número do atributo, OID do tipo, largura, modificador de tipo e formato; `new_array` gera uma coluna de array unidimensional e retorna `None` quando o tipo de elemento não possui OID de array.

### Codificação e Limites

- `WireBuf`: interface de destino para codificação; `Vec<u8>` é a implementação padrão; a camada de rede pode implementar essa interface para um buffer de envio poolizado, escrevendo as mensagens diretamente no buffer.
- `MAX_FRAME_LEN`: limite padrão de 64 MiB por quadro; comprimentos declarados acima desse limite serão rejeitados.
- `MAX_UNAUTH_FRAME_LEN`: limite de 16 KiB por quadro antes da autenticação concluída, para evitar a amplificação do uso de buffer em conexões não autenticadas.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: limites máximos para o número de parâmetros, colunas de resultado e elementos de array.
- `MAX_SASL_METHOD`: limite máximo de mecanismos SASL anunciados em uma única solicitação de autenticação.
- `MAX_STARTUP_PACKET_LEN`: tamanho máximo do pacote de inicialização, consistente com os 10000 bytes do PostgreSQL.

### OIDs de Tipo e Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapeamento unificado entre OIDs escalares e de array, reutilizando diretamente `anydb_pg_err::OidMap` e `SqlType` sem necessidade de manter tabelas duplicadas de OIDs de array; `typlen` cobre tipos de tamanho fixo, `cstring` é `-2` e `vector` indica tamanho variável.
- `DynamicOidMap`: com base na mensagem `Type ('Y')` do fluxo de replicação, aprende OIDs dinâmicos do publicador; suporta `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` e `vector` para pesquisa bidirecional por OID ou nome de tipo.
- `encode_datum_text`, `encode_datum_binary`: inteiros são escritos diretamente no buffer de saída via `itoa`, e números de ponto flutuante via `zmij`.
- `encode_datum_typed`: distingue o prefixo de texto de `inet` versus `cidr` e a flag binária `is_cidr` com base no tipo da coluna; anexa o deslocamento `+00` ao texto de `timestamptz`.
- `DecodeBuf`: decodificação em texto e binário; texto e sequências de bytes são emprestados da entrada, enquanto `numeric`, `bytea` escapado, `vector` e `varbit` binário são emprestados de um buffer interno.
- Abrange `bool`, todas as larguras de inteiro, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` e `numeric`.
- `pg_lsn` é decodificado como `Uint8`, e `varbit` em texto é decodificado como `Text`; nenhum dos dois possui variante dedicada em `Datum`.
- O valor `infinity` de `timestamp` e arrays multidimensionais excedem a faixa expressível de `Datum`; será retornado um erro `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formatos de texto e binário para arrays unidimensionais, com cada elemento codificado individualmente conforme o tipo declarado.
- `encode_record_binary`, `decode_record_binary`: sequência de campos binários do tipo composto anônimo `record` (OID 2249); a carga de cada campo é preservada conforme seu tipo, e arrays como `text[]` podem ser aninhados.
- `encode_record_array_binary`, `decode_record_array_binary`: ida e volta binária para arrays de `_record` (OID 2287); o cabeçalho do array e o comprimento de cada elemento são interpretados de forma unificada por meio de estruturas de tamanho fixo.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: estruturas de tamanho fixo `zerocopy` com `I32`/`U32` em big-endian; os prefixos de arrays e registros compostos não são mais fatiados manualmente por deslocamento de bytes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constantes de OID padrão para `record`, `_record` e `unknown`; o argumento `unknown` é vinculado como texto tanto no formato de texto quanto no binário.

### SCRAM e MD5

- `ServerSecret`: analisa, gera e exibe `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Tanto o cliente quanto o servidor aplicam normalização SASLprep (RFC 4013) à senha antes de executar o PBKDF2; caso a normalização não seja possível, recorre-se aos bytes originais, em concordância com o comportamento do PostgreSQL.
- `ServerExchange`: handshake de três etapas no servidor; `client_first` retorna `server-first-message`, e `client_final` valida a prova e retorna `server-final-message`.
- `ClientExchange`: handshake no lado do cliente; `first`, `final_message`, `verify_server_final`.
- `md5_password`: gera a resposta `md5(md5(password || user) || salt)` do PostgreSQL legado.

### Replicação Lógica

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) e `HotStandbyFeedback` (`'h'`) no fluxo `CopyBoth`; ao codificar, o marcador externo `CopyData` é omitido, e `parse` também aceita essa carga.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, bem como transações em streaming da v2, `BeginPrepare ('b')`/commit em duas fases da v3 e `StreamAbort` estendido da v4; `Prepare` e `StreamPrepare` compartilham o mesmo layout, ambos iniciando por `flag`. A partir da v2, as transações em streaming colocam `xid` imediatamente após o byte de marcador de `Message`/`Type`/`Relation`, e disponibilizam `parse_in_stream`.
- `PgOutputVersion`: de `V1` a `V4`; `StreamAbort` carrega apenas `xid` e `subxid` na v2/v3, e a v4 adiciona `abort_lsn` e `abort_time`; codificação e decodificação seguem estritamente o layout selecionado pela versão.
- `TupleData`, `TupleValue`, `OldTuple`: empréstimo por zero-copy dos bytes de quadro dos quatro tipos de valor de coluna `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: exibição e análise hexadecimal no formato `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` e `PG_EPOCH_UNIX_DAY` fornecem deslocamentos relativos à era de 2000-01-01.
