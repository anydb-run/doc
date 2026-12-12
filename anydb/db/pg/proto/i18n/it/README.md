# anydb_pg_proto

Un decodificatore/encodatore in Rust puro per il protocollo wire PostgreSQL v3: messaggi di frontend e backend, handshake bidirezionale SCRAM-SHA-256, integrazione con i formati testuale e binario di `anydb_base::Datum`, nonché la decodifica di `CopyBoth` e `pgoutput` v1–v4 necessari per la replica logica.

Non dipende da runtime asincroni e non mantiene alcun socket. I messaggi prendono in prestito direttamente i byte ricevuti; la codifica scrive in un `WireBuf` implementato dal chiamante, e lo strato di rete può scrivere direttamente in blocchi di invio preallocati, rimpiazzando in loco i quattro byte della lunghezza. Frammentazione e concatenazione dei pacchetti sono di responsabilità dello strato di rete; questo crate si limita a verificare il numero di byte per frame e il numero di parametri.

Per le dimensioni comuni, gli OID dei parametri `Parse` e i valori e i codici di formato dei parametri `Bind` delle query estese vengono memorizzati direttamente in modo inline (8 parametri, 2 codici di formato); per ogni messaggio non viene allocata memoria heap separata per queste liste. Solo quando si supera la capacità inline si ricorre alla heap.

Nella fase di avvio sono supportate le versioni da v3.0 a v3.2: la lunghezza della chiave in `CancelRequest` e `BackendKeyData` viene analizzata in base alla lunghezza effettiva sul wire; in v3.2 la chiave può variare da 4 a 256 byte. `PG19_PARAMETER_STATUS` indica i parametri standard da restituire al termine dell'avvio di PG 19.

## Utilizzo

### Messaggi e frame

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // I parametri di avvio prendono in prestito il builder e devono rimanere validi fino al completamento della codifica
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query e Sync sono due messaggi adiacenti; il parser li estrae consecutivamente dallo stesso segmento di byte
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Per gli interi estesi si utilizzano un OID fisso e il formato binario big-endian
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

Per un esempio completo, consultare `examples/wire_round_trip.rs`.

I risultati della decodifica prendono in prestito i byte di input; pertanto, il messaggio precedente deve essere scartato prima della decodifica successiva.

### Autenticazione

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In un deployment reale, il verifier proviene da pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fisso facilita la riproduzione; il server può invece utilizzare ServerExchange::random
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

Per un esempio completo, consultare `examples/scram_handshake.rs`.

## Interfacce

### Avvio e frontend

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; il `secret` di `CancelRequest` è uno slice preso in prestito, con lunghezza compresa tra 4 e 256 byte. I parametri di avvio forniscono accessori per `user`, `database`, `options` e `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: numeri di versione del protocollo; `SslRequest { direct }` indica una connessione TLS diretta in cui il primo byte è già un TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametri di negoziazione dell'avvio di PG 19.
- `StartupParamBuilder`: assembla coppie di parametri `name\0value`; `StartupParam` ne itera i byte prendendoli in prestito.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: indica se il marcatore `p` condiviso debba essere analizzato come password in chiaro/MD5 o come risposta SASL.

### Backend

- `BeMessage`: tutti i messaggi `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: tutti i campi `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE a cinque byte; le condizioni più comuni sono fornite tramite costanti associate. Tra queste: timeout della transazione `25P04`, timeout della transazione inattiva `25P03`, blocco non disponibile `55P03`, timeout della sessione inattiva `57P05`, transazione fallita `25P02`, deadlock `40P01` e operazione disabilitata all'interno di una transazione attiva `25001`.
- `FieldDescription`: nome della colonna, OID della tabella, numero dell'attributo, OID del tipo, lunghezza, modificatori del tipo e formato; `new_array` genera una colonna di array unidimensionale; se il tipo degli elementi non ha un OID per gli array, restituisce `None`.

### Codifica e limiti

- `WireBuf`: interfaccia di destinazione per la codifica; `Vec<u8>` ne è l'implementazione predefinita. Lo strato di rete può implementarla per blocchi di invio preallocati, scrivendo direttamente i messaggi in tali blocchi.
- `MAX_FRAME_LEN`: limite predefinito per un singolo frame, pari a 64 MiB; una lunghezza dichiarata superiore a questo limite viene rifiutata.
- `MAX_UNAUTH_FRAME_LEN`: limite per un singolo frame prima del completamento dell'autenticazione, pari a 16 KiB, per evitare l'espansione dei buffer su connessioni non autenticate.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: limiti massimi per il numero di parametri, colonne di risultato ed elementi di array.
- `MAX_SASL_METHOD`: limite massimo al numero di meccanismi SASL annunciati in una singola richiesta di autenticazione.
- `MAX_STARTUP_PACKET_LEN`: limite per il pacchetto di avvio, coerente con i 10000 byte di PostgreSQL.

### OID dei tipi e Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mappatura unificata tra OID scalari e OID di array; riutilizza direttamente `anydb_pg_err::OidMap` e `SqlType`, senza mantenere tabelle duplicate per gli OID di array; `typlen` copre i tipi a larghezza fissa, `cstring` è `-2`, `vector` è a lunghezza variabile.
- `DynamicOidMap`: apprende dinamicamente gli OID del lato di pubblicazione in base al `Type ('Y')` nel flusso di replica e consente ricerche bidirezionali tramite OID o nome di tipo per `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` e `vector`.
- `encode_datum_text`, `encode_datum_binary`: gli interi vengono scritti direttamente nel buffer di output tramite `itoa`, mentre i numeri in virgola mobile tramite `zmij`.
- `encode_datum_typed`: in base al tipo di colonna, distingue i prefissi testuali e il flag binario `is_cidr` per `inet` e `cidr`; per `timestamptz` aggiunge l'offset `+00` alla rappresentazione testuale.
- `DecodeBuf`: decodifica i formati testuale e binario; il testo e le stringhe di byte fanno riferimento all'input, mentre `numeric`, `bytea` con escape, `vector` e `varbit` binario fanno riferimento a un buffer interno.
- Coprore `bool`, tutte le larghezze intere, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` e `numeric`.
- `pg_lsn` viene decodificato come `Uint8`, `varbit` testuale viene decodificato come `Text`; nessuno dei due dispone di una variante autonoma in `Datum`.
- `infinity` per `timestamp` e gli array multidimensionali non rientrano nell'ambito di rappresentazione di `Datum`; viene restituito un errore `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formati testuale e binario per array a una dimensione, con codifica elemento per elemento in base al tipo dichiarato.
- `encode_record_binary`, `decode_record_binary`: sequenza binaria dei campi di un `record` composito anonimo (OID 2249); il payload di ciascun campo viene conservato così com'era in base al proprio tipo e possono essere annidati array come `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: andata e ritorno binaria degli array di tipo `_record` (OID 2287); l'intestazione dell'array e la lunghezza di ciascun elemento vengono analizzate tramite strutture a lunghezza fissa.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: strutture `zerocopy` a lunghezza fissa che utilizzano `I32`/`U32` big-endian; i prefissi di array e record composti non vengono più suddivisi manualmente tramite offset in byte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: costanti OID standard per `record`, `_record` e `unknown`; i parametri `unknown` vengono legati come testo sia nel formato testuale che in quello binario.

### SCRAM e MD5

- `ServerSecret`: analizza, genera e restituisce `SCRAM-SHA-256$<iterazioni>:<sale>$<StoredKey>:<ServerKey>`.
- Client e server applicano SASLprep (RFC 4013) alla password prima di PBKDF2; in caso di impossibilità di normalizzazione, si passa ai byte originali, in modo coerente con PostgreSQL.
- `ServerExchange`: handshake a tre passaggi del server; `client_first` restituisce `server-first-message`, `client_final` verifica la prova e restituisce `server-final-message`.
- `ClientExchange`: handshake del client; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genera la risposta PostgreSQL obsoleta `md5(md5(password || user) || salt)`.

### Replica logica

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) e `HotStandbyFeedback` (`'h'`) sui flussi `CopyBoth`; durante la codifica non include il marcatore esterno `CopyData` e `parse` riceve analogamente il relativo payload.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, nonché le transazioni in streaming della v2, `BeginPrepare ('b')` e la preparazione a due fasi della v3, e `StreamAbort` esteso della v4; `Prepare` e `StreamPrepare` hanno lo stesso layout e iniziano entrambi con `flag`. A partire dalla v2, le transazioni in streaming seguono i byte dei marcatori `Message`/`Type`/`Relation` con `xid` e forniscono `parse_in_stream`.
- `PgOutputVersion`: da `V1` a `V4`; `StreamAbort` nelle versioni v2/v3 include solo `xid` e `subxid`, la v4 aggiunge `abort_lsn` e `abort_time`; codifica e decodifica adottano rigorosamente il layout in base alla versione.
- `TupleData`, `TupleValue`, `OldTuple`: i quattro valori di colonna `'n'`, `'u'`, `'t'`, `'b'` vengono presi in prestito senza copia (zero-copy) dai byte del frame.
- `PgLsn`: visualizzazione e analisi in formato esadecimale `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` e `PG_EPOCH_UNIX_DAY` indicano l'offset rispetto all'epoca del 2000-01-01.
