# anydb_pg_proto

Codifica pura in Rust per il protocollo wire PostgreSQL v3: messaggi front-end e back-end, handshake bidirezionale SCRAM-SHA-256, formati testo e binario in interoperabilità con `anydb_base::Datum`, e codec `CopyBoth` e `pgoutput` v1–v4 per la replicazione logica.

Nessuna dipendenza da runtime asincrono, nessuna ownership del socket. I messaggi prestano direttamente i byte ricevuti; la codifica scrive in un `WireBuf` implementato dal chiamante, che lo strato di rete può scrivere direttamente nei buffer di invio in pool e riempire in sede la lunghezza di quattro byte. Il framing e il coalescing sono gestiti dallo strato di rete; questo crate valida solo i conteggi di byte per frame e i conteggi dei parametri.

Per le query estese, gli OID dei parametri di `Parse`, i valori dei parametri di `Bind` e i codici di formato sono memorizzati inline fino alle dimensioni comuni (8 parametri, 2 codici di formato); non viene effettuata alcuna allocazione in heap per messaggio per queste liste. L'allocazione in heap avviene solo quando la capacità inline viene superata.

La fase di avvio supporta da v3.0 a v3.2: la lunghezza della chiave per `CancelRequest` e `BackendKeyData` viene analizzata dalla lunghezza on-wire, e v3.2 può trasportare chiavi da 4 a 256 byte. `PG19_PARAMETER_STATUS` elenca i parametri standard che un server dovrebbe segnalare dopo il completamento dell'avvio PG 19.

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
  // I parametri di avvio prestano dal builder; devono restare attivi fino al completamento della codifica
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query e Sync sono due messaggi adiacenti; l'analizzatore li estrae sequenzialmente dalla stessa slice di byte
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Gli interi estesi utilizzano un OID fisso e il formato binario big-endian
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

Consulta `examples/wire_round_trip.rs` per un esempio completo.

I risultati decodificati prendono in prestito dai byte in ingresso, quindi il messaggio precedente deve essere eliminato prima della successiva analisi.

### Autenticazione

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In produzione, il verificatore proviene da pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fisso mantiene la riproducibilità; i server possono passare a ServerExchange::random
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

Consulta `examples/scram_handshake.rs` per un esempio completo.

## API

### Avvio e Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; il campo `secret` in `CancelRequest` è una slice in prestito con un limite di lunghezza da 4 a 256 byte. I parametri di avvio espongono i metodi di accesso `user`, `database`, `options` e `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: numeri di versione del protocollo; `SslRequest { direct }` indica una connessione TLS diretta in cui il primo byte è il TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametri di negoziazione di avvio per PG 19.
- `StartupParamBuilder`: concatena coppie di parametri `name\0value`; `StartupParam` prende in prestito il proprio iteratore di byte.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: seleziona se il marcatore condiviso `p` viene interpretato come password plain/MD5 o come risposta SASL.

### Back-End

- `BeMessage`: tutti gli `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: campi `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R` completi.
- `SqlState`: SQLSTATE a cinque byte; le condizioni comuni sono disponibili come costanti associate; include timeout di transazione `25P04`, timeout di sessione inattiva in transazione `25P03`, blocco non disponibile `55P03`, timeout di sessione inattiva `57P05`, transazione non riuscita `25P02`, deadlock `40P01` e operazione non consentita in transazione attiva `25001`.
- `FieldDescription`: nome della colonna, OID della tabella, numero dell'attributo, OID del tipo, larghezza, modificatore di tipo e formato; `new_array` produce una colonna array unidimensionale, restituendo `None` quando il tipo di elemento non ha un OID di array.

### Codifica e limiti

- `WireBuf`: interfaccia di destinazione per la codifica; `Vec<u8>` è l'implementazione predefinita; il layer di rete può implementarla per buffer di invio poolizzati, per scrivere i messaggi direttamente nel buffer.
- `MAX_FRAME_LEN`: limite predefinito per frame di 64 MiB; una lunghezza dichiarata che supera questo limite viene rifiutata.
- `MAX_UNAUTH_FRAME_LEN`: limite per frame di 16 KiB prima del completamento dell'autenticazione, per impedire a connessioni non autenticate di amplificare l'uso del buffer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: limiti superiori per il numero di parametri, il numero di colonne di risultato e il numero di elementi dell'array.
- `MAX_SASL_METHOD`: limite superiore per il numero di meccanismi SASL annunciati in una singola richiesta di autenticazione.
- `MAX_STARTUP_PACKET_LEN`: dimensione massima del packet di startup, coerente con i 10000 byte di PostgreSQL.

### OID dei tipi e Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapping unificato tra OID scalari e OID di array, riusando direttamente `anydb_pg_err::OidMap` e `SqlType` senza mantenere una tabella duplicata degli OID di array; `typlen` copre i tipi a larghezza fissa, `cstring` è `-2`, `vector` è a lunghezza variabile.
- `DynamicOidMap`: impara gli OID dinamici dal publisher in base a `Type ('Y')` nello stream di replicazione; supporta la ricerca bidirezionale per OID o nome del tipo per `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` e `vector`.
- `encode_datum_text`, `encode_datum_binary`: gli interi vengono scritti tramite `itoa` e i float tramite `zmij` direttamente nel buffer di output.
- `encode_datum_typed`: distingue il prefisso testo e la flag binaria `is_cidr` tra `inet` e `cidr` in base al tipo della colonna; aggiunge un offset `+00` al testo `timestamptz`.
- `DecodeBuf`: decodifica in testo e binario; le stringhe di testo e byte vengono prese in prestito dall'input, mentre `numeric`, `bytea` con escape, `vector` e `varbit` binario vengono presi in prestito da un buffer interno.
- Copre `bool`, tutte le larghezze di interi, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` e `numeric`.
- `pg_lsn` viene decodificato in `Uint8` e il testo di `varbit` viene decodificato in `Text`; nessuno dei due ha una variante dedicata in `Datum`.
- Il valore `infinity` per `timestamp` e gli array multidimensionali sono al di fuori dell'intervallo esprimibile di `Datum`; viene restituito un errore `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formati testo e binario per array monodimensionali, codificando ciascun elemento secondo il tipo dichiarato.
- `encode_record_binary`, `decode_record_binary`: sequenza di campi binaria per un `record` composito anonimo (OID 2249); i payload dei campi vengono mantenuti invariati secondo i rispettivi tipi e array come `text[]` possono essere annidati.
- `encode_record_array_binary`, `decode_record_array_binary`: round-trip binario per array `_record` (OID 2287); l'header dell'array e la lunghezza di ciascun elemento vengono analizzati in modo uniforme tramite una struct di dimensioni fisse.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: struct `zerocopy` di dimensioni fisse che utilizzano `I32`/`U32` big-endian; i prefissi di array e record compositi non vengono più suddivisi manualmente tramite offset di byte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: costanti OID standard per `record`, `_record` e `unknown`; i parametri `unknown` vengono vincolati come testo sia nel formato testo che in quello binario.

### SCRAM e MD5

- `ServerSecret`: analisi, generazione ed emissione di `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Sia client che server applicano SASLprep (RFC 4013) alla password prima di PBKDF2; se la normalizzazione non è possibile, si fa ricorso ai byte grezzi, in modo coerente con PostgreSQL.
- `ServerExchange`: handshake lato server in tre fasi; `client_first` restituisce `server-first-message`, `client_final` verifica la proof e restituisce `server-final-message`.
- `ClientExchange`: handshake lato client; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genera la risposta legacy PostgreSQL `md5(md5(password || user) || salt)`.

### Replica Logica

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) e `HotStandbyFeedback` (`'h'`) su uno stream `CopyBoth`; la codifica omette il marker esterno `CopyData` e `parse` accetta anch'esso il payload.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, oltre a transazioni streaming v2, `BeginPrepare ('b')`/due fasi v3 e `StreamAbort` esteso v4; `Prepare` e `StreamPrepare` condividono lo stesso layout, entrambi a partire da `flag`. Dalla v2 in poi, le transazioni streaming posizionano `xid` immediatamente dopo il byte marker `Message`/`Type`/`Relation` ed è disponibile `parse_in_stream`.
- `PgOutputVersion`: da `V1` a `V4`; `StreamAbort` contiene solo `xid` e `subxid` in v2/v3, v4 aggiunge `abort_lsn` e `abort_time`; codifica e decodifica selezionano rigorosamente il layout per versione.
- `TupleData`, `TupleValue`, `OldTuple`: prestito senza copia dei byte del frame per i quattro tipi di valore di colonna `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: visualizzazione e analisi esadecimali di `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` e `PG_EPOCH_UNIX_DAY` forniscono offset dall'epoca 2000-01-01.
