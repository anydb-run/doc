# anydb_pg_proto

Codec em Rust puro para o protocolo de fio v3 do PostgreSQL: mensagens de front-end e back-end, handshake bidirecional SCRAM-SHA-256, formatos de texto e binário interoperando com `anydb_base::Datum`, e codecs `CopyBoth` e `pgoutput` v1–v4 para replicação lógica.

Sem dependência de runtime assíncrono, sem posse de socket. As mensagens emprestam os bytes recebidos diretamente; a codificação grava em um `WireBuf` implementado pelo chamador, que a camada de rede pode gravar diretamente em buffers de envio em pool e preencher o comprimento de quatro bytes no local. O emolduramento e a coalescência são tratados pela camada de rede; este crate apenas valida as contagens de bytes por quadro e as contagens de parâmetros.

Para consultas estendidas, os OIDs de parâmetros de `Parse`, os valores de parâmetros de `Bind` e os códigos de formato são armazenados inline até tamanhos comuns (8 parâmetros, 2 códigos de formato); não há alocação em heap por mensagem para essas listas. A alocação em heap ocorre apenas quando a capacidade inline é excedida.

A fase de inicialização suporta de v3.0 a v3.2: o comprimento da chave para `CancelRequest` e `BackendKeyData` é obtido a partir do comprimento no fio, e a v3.2 pode transportar chaves de 4 a 256 bytes. `PG19_PARAMETER_STATUS` lista os parâmetros padrão que um servidor deve reportar após a conclusão da inicialização do PG 19.

## Usage

### Mensagens e Quadros

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Os parâmetros de inicialização são emprestados do construtor; devem permanecer vivos até a conclusão da codificação
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query e Sync são duas mensagens adjacentes; o parser as extrai sequencialmente da mesma fatia de bytes
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Inteiros estendidos usam um OID fixo e formato binário big-endian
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

Veja `examples/wire_round_trip.rs` para um exemplo completo.

Os resultados decodificados emprestam dos bytes de entrada, portanto a mensagem anterior deve ser descartada antes da próxima análise.

### Autenticação

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Em produção, o verificador vem do pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Um nonce fixo mantém a reproduzibilidade; os servidores podem alternar para ServerExchange::random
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

Veja `examples/scram_handshake.rs` para um exemplo completo.

## API

### Inicialização e Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; o `secret` em `CancelRequest` é uma slice emprestada com limite de comprimento de 4 a 256 bytes. Os parâmetros de inicialização expõem os acessores `user`, `database`, `options` e `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: números de versão de protocolo; `SslRequest { direct }` sinaliza uma conexão TLS direta em que o primeiro byte é o TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parâmetros de negociação de inicialização do PG 19.
- `StartupParamBuilder`: concatena pares de parâmetros `name\0value`; `StartupParam` empresta seu iterador de bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: seleciona se o marcador `p` compartilhado é analisado como senha plain/MD5 ou como resposta SASL.

### Back-End

- `BeMessage`: todos os `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: campos completos `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinco bytes; condições comuns disponíveis como constantes associadas; inclui tempo limite de transação `25P04`, tempo limite de ociosidade em transação `25P03`, bloqueio indisponível `55P03`, tempo limite de sessão ociosa `57P05`, transação falha `25P02`, deadlock `40P01` e operação não permitida em transação ativa `25001`.
- `FieldDescription`: nome da coluna, OID da tabela, número do atributo, OID do tipo, largura, modificador de tipo e formato; `new_array` produz uma coluna de array unidimensional, retornando `None` quando o tipo do elemento não possui OID de array.

### Codificação e Limites

- `WireBuf`: interface de destino de codificação; `Vec<u8>` é a implementação padrão; a camada de rede pode implementá-la para buffers de envio alocados, permitindo gravar mensagens diretamente no buffer.
- `MAX_FRAME_LEN`: limite padrão por quadro de 64 MiB; um comprimento declarado que exceda este limite é rejeitado.
- `MAX_UNAUTH_FRAME_LEN`: limite por quadro de 16 KiB antes da conclusão da autenticação, impedindo que conexões não autenticadas amplifiquem o uso de buffer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: limites superiores para a contagem de parâmetros, a contagem de colunas de resultado e a contagem de elementos de array.
- `MAX_SASL_METHOD`: limite superior do número de mecanismos SASL anunciados em uma única solicitação de autenticação.
- `MAX_STARTUP_PACKET_LEN`: Tamanho máximo de pacote de inicialização, correspondente a 10000 bytes do PostgreSQL.

### OIDs de Tipo e Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapeamento unificado entre OIDs de escalar e array, reutilizando diretamente `anydb_pg_err::OidMap` e `SqlType` sem manter uma tabela duplicada de OIDs de array; `typlen` cobre tipos de largura fixa, `cstring` é `-2`, `vector` tem comprimento variável.
- `DynamicOidMap`: aprende OIDs dinâmicos do publicador com base em `Type ('Y')` no fluxo de replicação; suporta busca bidirecional por OID ou nome de tipo para `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` e `vector`.
- `encode_datum_text`, `encode_datum_binary`: inteiros são gravados via `itoa` e floats via `zmij` diretamente no buffer de saída.
- `encode_datum_typed`: distingue o prefixo de texto e o flag binário `is_cidr` entre `inet` e `cidr` com base no tipo da coluna; acrescenta um deslocamento `+00` ao texto de `timestamptz`.
- `DecodeBuf`: decodificação em texto e binário; strings de texto e de bytes tomam emprestado da entrada, enquanto `numeric`, `bytea` escapado, `vector` e `varbit` binário tomam emprestado de um buffer interno.
- Cobre `bool`, todas as larguras de inteiro, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` e `numeric`.
- `pg_lsn` é decodificado como `Uint8` e o texto de `varbit` é decodificado como `Text`; nenhum deles tem uma variante dedicada em `Datum`.
- `infinity` para `timestamp` e arrays multidimensionais estão além do intervalo representável de `Datum`; um erro `Unsupported` é retornado.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formatos de texto e binário para arrays unidimensionais, codificando cada elemento conforme seu tipo declarado.
- `encode_record_binary`, `decode_record_binary`: sequência de campos binária para um `record` composto anônimo (OID 2249); os payloads dos campos são mantidos como estão, conforme seus respectivos tipos, e arrays como `text[]` podem ser aninhados.
- `encode_record_array_binary`, `decode_record_array_binary`: ida e volta binária para arrays `_record` (OID 2287); o cabeçalho do array e o comprimento de cada elemento são analisados de forma uniforme por meio de uma struct de tamanho fixo.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: structs de tamanho fixo `zerocopy` usando `I32`/`U32` em big-endian; os prefixos de array e de registro composto não são mais fatiados manualmente por deslocamento de bytes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: constantes de OID padrão para `record`, `_record` e `unknown`; parâmetros `unknown` são vinculados como texto nos formatos de texto e binário.

### SCRAM e MD5

- `ServerSecret`: analisar, gerar e emitir `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Tanto o cliente quanto o servidor aplicam SASLprep (RFC 4013) à senha antes do PBKDF2; se a normalização não for possível, recorre-se aos bytes brutos, em conformidade com o PostgreSQL.
- `ServerExchange`: handshake de três etapas no lado do servidor; `client_first` retorna `server-first-message`, `client_final` verifica a prova e retorna `server-final-message`.
- `ClientExchange`: handshake no lado do cliente; `first`, `final_message`, `verify_server_final`.
- `md5_password`: produz a resposta legada do PostgreSQL `md5(md5(password || user) || salt)`.

### Replicação Lógica

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) e `HotStandbyFeedback` (`'h'`) em um fluxo `CopyBoth`; a codificação omite o marcador externo `CopyData`, e `parse` também aceita o payload.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, além de transações de streaming v2, `BeginPrepare ('b')`/duas fases v3 e `StreamAbort` estendido v4; `Prepare` e `StreamPrepare` compartilham o mesmo layout, ambos iniciando com `flag`. A partir da v2, transações de streaming posicionam `xid` imediatamente após o byte marcador de `Message`/`Type`/`Relation`, e `parse_in_stream` é fornecido.
- `PgOutputVersion`: de `V1` a `V4`; `StreamAbort` carrega apenas `xid` e `subxid` nas v2/v3, e a v4 adiciona `abort_lsn` e `abort_time`; a codificação e a decodificação selecionam estritamente o layout por versão.
- `TupleData`, `TupleValue`, `OldTuple`: empréstimo sem cópia dos bytes do frame para os quatro tipos de valor de coluna `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: exibição e análise hexadecimal de `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` e `PG_EPOCH_UNIX_DAY` fornecem deslocamentos a partir da época 2000-01-01.
