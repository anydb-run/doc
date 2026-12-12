# anydb_pg_proto

Codificador/decodificador em Rust puro para o protocolo de linha do PostgreSQL v3: pacotes de front-end e back-end, handshake bidirecional SCRAM-SHA-256, integração com os formatos de texto e binário do `anydb_base::Datum`, além da codificação/decodificação de `CopyBoth` e `pgoutput` v1–v4 necessária para a replicação lógica.

Não depende de um runtime assíncrono e não mantém um socket. Os pacotes emprestam diretamente os bytes recebidos; a codificação escreve em um `WireBuf` implementado pelo chamador, permitindo que a camada de rede escreva diretamente em blocos de envio poolizados e preencha no local o comprimento de quatro bytes. O fragmento e a junção de pacotes são responsabilidade da camada de rede; este crate apenas valida o número de bytes por quadro e a contagem de parâmetros.

Os OIDs dos parâmetros de `Parse` em consultas estendidas, os valores dos parâmetros de `Bind` e os códigos de formato são armazenados inline diretamente para escalas comuns (8 parâmetros, 2 códigos de formato); cada mensagem não aloca memória heap separada para essas listas; somente quando a capacidade inline é excedida ocorre o fallback para a heap.

A fase de inicialização suporta as versões v3.0 a v3.2: o comprimento da chave em `CancelRequest` e `BackendKeyData` é analisado conforme o comprimento no fio; no v3.2, a chave pode ter de 4 a 256 bytes. O `PG19_PARAMETER_STATUS` fornece os parâmetros padrão que devem ser retornados após a conclusão da inicialização do PG 19.

## Uso

### Pacotes e quadros

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Os parâmetros de inicialização emprestam o builder e devem permanecer vivos até a conclusão da codificação
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query e Sync são dois pacotes adjacentes; o analisador os extrai sequencialmente do mesmo segmento de bytes
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Números inteiros estendidos usam OID fixo e formato binário big-endian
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

O resultado da decodificação empresta os bytes de entrada, portanto, o pacote anterior deve ser descartado antes da próxima análise.

### Autenticação

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Em implantação real, o verifier vem de pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Um nonce fixo facilita a reprodução; o servidor pode usar `ServerExchange::random` em seu lugar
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

## Interfaces

### Inicialização e front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; o `secret` de `CancelRequest` é um slice emprestado, com comprimento limitado a 4 a 256 bytes. Os parâmetros de inicialização fornecem acessadores para `user`, `database`, `options` e `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: números de versão do protocolo; `SslRequest { direct }` indica que o primeiro byte já é um TLS ClientHello, para uma conexão TLS direta.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parâmetros de negociação de inicialização do PG 19.
- `StartupParamBuilder`: concatena pares de parâmetros `name\0value`; `StartupParam` empresta seu iterador de bytes.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: seleciona se o marcador `p` compartilhado deve ser analisado como senha em texto claro/MD5 ou como resposta SASL.

### Back-end

- `BeMessage`: todos os `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: campos completos `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE de cinco bytes; condições comuns são fornecidas por meio de constantes associadas, incluindo timeout de transação `25P04`, timeout de transação ociosa `25P03`, trava indisponível `55P03`, timeout de sessão ociosa `57P05`, transação falha `25P02`, deadlock `40P01` e operação desabilitada dentro de transação ativa `25001`.
- `FieldDescription`: nome da coluna, OID da tabela, número do atributo, OID do tipo, largura, modificadores de tipo e formato; `new_array` gera uma coluna de array unidimensional e retorna `None` quando o tipo do elemento não possui OID de array.

### Codificação e limites

- `WireBuf`: interface de destino para codificação; `Vec<u8>` é a implementação padrão. A camada de rede pode implementá-la para blocos de envio poolizados, permitindo escrever os pacotes diretamente nesses blocos.
- `MAX_FRAME_LEN`: limite padrão de 64 MiB por quadro; declarações com comprimento acima desse limite são rejeitadas.
- `MAX_UNAUTH_FRAME_LEN`: limite de 16 KiB por quadro antes da conclusão da autenticação, para evitar amplificação de buffer em conexões não autenticadas.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: limites máximos para contagem de parâmetros, colunas de resultado e elementos de array.
- `MAX_SASL_METHOD`: limite máximo de mecanismos SASL anunciados em uma única solicitação de autenticação.
- `MAX_STARTUP_PACKET_LEN`: Limite de pacotes de inicialização, consistente com os 10000 bytes do PostgreSQL.

### OID de tipos e Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: Mapeamento unificado entre OID de escalares e OID de arrays, reutilizando diretamente `anydb_pg_err::OidMap` e `SqlType` sem manter tabelas duplicadas de OID de arrays; `typlen` cobre tipos de largura fixa, `cstring` é `-2` e `vector` é de comprimento variável.
- `DynamicOidMap`: Aprende os OID dinâmicos do lado publicador com base no `Type ('Y')` do fluxo de replicação; consulta bidirecionalmente por OID ou nome de tipo para `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` e `vector`.
- `encode_datum_text`, `encode_datum_binary`: Inteiros são escritos diretamente no buffer de saída com `itoa` e números de ponto flutuante com `zmij`.
- `encode_datum_typed`: Distingue, conforme o tipo da coluna, o prefixo de texto e a flag binária `is_cidr` para `inet` e `cidr`; para `timestamptz`, o texto adiciona o deslocamento `+00`.
- `DecodeBuf`: Decodificação de texto e binário; texto e strings de bytes fazem referência ao input, enquanto `numeric`, `bytea` escapado, `vector` e `varbit` binário fazem referência ao buffer interno.
- Cobre `bool`, todas as larguras de inteiro, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` e `numeric`.
- `pg_lsn` é decodificado como `Uint8` e `varbit` em texto é decodificado como `Text`; nenhum dos dois possui varianta independente em `Datum`.
- O valor `infinity` de `timestamp` e arrays multidimensionais estão fora do escopo de representação de `Datum`, retornando erro `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Formatos de texto e binário para arrays unidimensionais, codificando cada elemento conforme o tipo declarado.
- `encode_record_binary`, `decode_record_binary`: Sequência binária de campos para `record` composto anônimo (OID 2249); a carga útil de cada campo é preservada conforme seu tipo, permitindo aninhamento de arrays como `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: Ida e volta binária para arrays de `_record` (OID 2287); o cabeçalho do array e o comprimento de cada elemento são analisados uniformemente por estruturas de tamanho fixo.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Estruturas de tamanho fixo `zerocopy` que utilizam `I32`/`U32` big-endian; os prefixos de arrays e registros compostos não são mais fatiados manualmente por deslocamento de bytes.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Constantes de OID padrão para `record`, `_record` e `unknown`; parâmetros `unknown` são vinculados como texto tanto em formato de texto quanto binário.

### SCRAM e MD5

- `ServerSecret`: Analisa, gera e exibe `SCRAM-SHA-256$<número de iterações>:<sal>$<StoredKey>:<ServerKey>`.
- Cliente e servidor aplicam SASLprep (RFC 4013) à senha antes do PBKDF2; quando não for possível normalizar, recorre-se aos bytes originais, de forma consistente com o PostgreSQL.
- `ServerExchange`: Handshake de três etapas do lado do servidor; `client_first` retorna `server-first-message` e `client_final` valida a prova e retorna `server-final-message`.
- `ClientExchange`: Handshake do lado do cliente; `first`, `final_message`, `verify_server_final`.
- `md5_password`: Gera a resposta no formato antigo do PostgreSQL: `md5(md5(password || user) || salt)`.

### Replicação lógica

- `ReplMsg`: No fluxo `CopyBoth`, representa `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) e `HotStandbyFeedback` (`'h'`); na codificação, não inclui o marcador externo `CopyData`, e `parse` também recebe apenas sua carga útil.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, além de transações em fluxo v2, `BeginPrepare ('b')`/duas fases v3 e `StreamAbort` estendido v4; `Prepare` e `StreamPrepare` têm layout idêntico, ambos iniciando com `flag`. A partir da v2, transações em fluxo seguem o byte do marcador `Message`/`Type`/`Relation` com o `xid` imediatamente a seguir, e fornecem `parse_in_stream`.
- `PgOutputVersion`: De `V1` a `V4`; `StreamAbort` em v2/v3 inclui apenas `xid` e `subxid`, enquanto v4 adiciona `abort_lsn` e `abort_time`; a codificação e decodificação selecionam o layout estritamente de acordo com a versão.
- `TupleData`, `TupleValue`, `OldTuple`: os quatro valores de coluna `'n'`, `'u'`, `'t'`, `'b'` emprestam bytes de quadro com zero cópia.
- `PgLsn`: exibição e análise hexadecimal no formato `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` e `PG_EPOCH_UNIX_DAY` fornecem o deslocamento em relação à época de 2000-01-01.
