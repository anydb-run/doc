# anydb_pg_proto

Codec del protocollo wire v3 di PostgreSQL in Rust puro: supporta messaggi front-end e back-end, handshake bidirezionale SCRAM-SHA-256, formati testuali e binari interoperabili con `anydb_base::Datum`, nonché i codec `CopyBoth` e `pgoutput` v1–v4 per la replicazione logica.

Nessuna dipendenza da un runtime asincrono; non detiene la proprietà del socket. I messaggi prestano i byte ricevuti; la codifica scrive nel `WireBuf` implementato dal chiamante, e il layer di rete può scriverlo direttamente nel buffer di invio poolizzato e riempire in posizione il campo di lunghezza a quattro byte. La frammentazione e la fusione sono gestite dal layer di rete; questo crate valida soltanto il numero di byte e il numero di parametri per ciascun frame.

Per le query estese, gli OID dei parametri di `Parse`, i valori dei parametri e i codici di formato di `Bind` sono memorizzati in linea per le dimensioni comuni (8 parametri, 2 codici di formato); queste liste non richiedono allocazioni in heap per ogni messaggio. L'allocazione in heap avviene solo quando si supera la capacità inline.

La fase di avvio supporta da v3.0 a v3.2: la lunghezza della chiave di `CancelRequest` e `BackendKeyData` è derivata dalla lunghezza sul wire; v3.2 può trasportare chiavi da 4 a 256 byte. `PG19_PARAMETER_STATUS` elenca i parametri standard che il server PG 19 deve comunicare a completamento dell'avvio.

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
  // I parametri di avvio sono prestati dal builder; devono restare vivi fino al completamento della codifica
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query e Sync sono due messaggi adiacenti; il parser li estrae in sequenza dalla medesima slice di byte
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

Vedere `examples/wire_round_trip.rs` per un esempio completo.

I risultati di decodifica sono prestati dai byte di input, pertanto il messaggio precedente deve essere rilasciato prima della successiva analisi.

### Autenticazione

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // In produzione, i validatori provengono da pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Un nonce fisso garantisce la riproducibilità; il server può passare a ServerExchange::random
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

Vedere `examples/scram_handshake.rs` per un esempio completo.

## API

### Avvio e Front-End

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; il `secret` in `CancelRequest` è una slice prestata, con lunghezza compresa tra 4 e 256 byte. I parametri di avvio espongono gli accessori `user`, `database`, `options` e `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: numeri di versione del protocollo; `SslRequest { direct }` segnala una connessione TLS diretta, il cui primo byte è il TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: parametri di negoziazione di avvio per PG 19.
- `StartupParamBuilder`: concatena coppie di parametri `name\0value`; `StartupParam` presta il proprio iteratore di byte.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: determina se il marcatore `p` condiviso viene interpretato come password in chiaro/MD5 o come risposta SASL.

### Back-End

- `BeMessage`: contiene tutti gli `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: tutti i campi `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: SQLSTATE di cinque byte; le condizioni comuni sono fornite come costanti associate; includono timeout transazionale `25P04`, timeout transazionale inattivo `25P03`, lock non disponibile `55P03`, timeout sessione inattiva `57P05`, fallimento transazionale `25P02`, deadlock `40P01` e operazione non consentita in transizione attiva `25001`.
- `FieldDescription`: nome della colonna, OID della tabella, numero dell'attributo, OID del tipo, larghezza, modificatore di tipo e formato; `new_array` genera una colonna array unidimensionale, restituendo `None` se il tipo elementare non dispone di un OID array.

### Codifica e limiti

- `WireBuf`: interfaccia di destinazione della codifica; `Vec<u8>` è l'implementazione predefinita; il layer di rete può implementare questa interfaccia per buffer di invio poolizzati, scrivendo i messaggi direttamente nel buffer.
- `MAX_FRAME_LEN`: limite predefinito per frame di 64 MiB; una lunghezza dichiarata che supera questo limite viene rifiutata.
- `MAX_UNAUTH_FRAME_LEN`: limite per frame di 16 KiB prima del completamento dell'autenticazione, per impedire a connessioni non autenticate di amplificare il consumo di buffer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: limiti rispettivamente sul numero di parametri, sul numero di colonne nei risultati e sul numero di elementi negli array.
- `MAX_SASL_METHOD`: limite sul numero di meccanismi SASL dichiarati in una singola richiesta di autenticazione.
- `MAX_STARTUP_PACKET_LEN`: dimensione massima del pacchetto di avvio, coerente con i 10000 byte di PostgreSQL.

### OID dei tipi e Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: mapping unificato tra OID scalari e array; riusa direttamente `anydb_pg_err::OidMap` e `SqlType`, eliminando la necessità di mantenere una tabella duplicata di OID array; `typlen` copre i tipi a lunghezza fissa, `cstring` corrisponde a `-2`, `vector` indica lunghezza variabile.
- `DynamicOidMap`: apprende dinamicamente gli OID dal publisher in base al `Type ('Y')` nel flusso di replica; supporta la ricerca bidirezionale per OID o nome di tipo per `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` e `vector`.
- `encode_datum_text`, `encode_datum_binary`: gli interi vengono scritti direttamente nel buffer di output tramite `itoa`, i numeri in virgola mobile tramite `zmij`.
- `encode_datum_typed`: in base al tipo di colonna distingue il prefisso testuale di `inet` e `cidr` nonché il flag binario `is_cidr`; aggiunge l'offset `+00` al testo di `timestamptz`.
- `DecodeBuf`: decodifica testuale e binaria; il testo e le stringhe di byte sono presi in prestito dall'input, mentre `numeric`, `bytea` con escape, `vector` e `varbit` binario sono presi in prestito da buffer interni.
- Copre `bool`, tutte le larghezze intere, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` e `numeric`.
- `pg_lsn` viene decodificato come `Uint8`, il testo di `varbit` viene decodificato come `Text`; nessuno dei due dispone di una variante dedicata in `Datum`.
- L'`infinity` di `timestamp` e gli array multidimensionali eccedono il range esprimibile di `Datum`; verrà restituito l'errore `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: formati testuali e binari per array a una dimensione, codificati elemento per elemento secondo il tipo dichiarato di ciascuno.
- `encode_record_binary`, `decode_record_binary`: sequenza di campi binari per il tipo composito anonimo `record` (OID 2249); il payload di ciascun campo è conservato così com'era secondo il proprio tipo, e array come `text[]` possono essere annidati.
- `encode_record_array_binary`, `decode_record_array_binary`: andata e ritorno binaria per array `_record` (OID 2287); l'intestazione dell'array e la lunghezza di ciascun elemento vengono parse in modo unificato tramite strutture a dimensione fissa.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: strutture `zerocopy` a dimensione fissa con `I32`/`U32` big-endian; i prefissi di array e record composti non vengono più sezionati manualmente tramite offset di byte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: costanti OID standard per `record`, `_record` e `unknown`; il parametro `unknown` è vincolato al testo sia nel formato testuale che in quello binario.

### SCRAM e MD5

- `ServerSecret`: analizza, genera ed emette `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Sia il client che il server applicano la normalizzazione SASLprep (RFC 4013) alla password prima di eseguire PBKDF2; in caso di fallimento della normalizzazione si passa ai byte grezzi, coerentemente con il comportamento di PostgreSQL.
- `ServerExchange`: handshake server in tre fasi; `client_first` restituisce `server-first-message`, `client_final` verifica la prova e restituisce `server-final-message`.
- `ClientExchange`: handshake lato client; `first`, `final_message`, `verify_server_final`.
- `md5_password`: genera la risposta `md5(md5(password || user) || salt)` delle versioni precedenti di PostgreSQL.

### Replica Logica

- `ReplMsg`: su un flusso `CopyBoth`, `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) e `HotStandbyFeedback` (`'h'`); durante la codifica viene omesso il marcatore esterno `CopyData`, e anche `parse` accetta tale payload.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, oltre alle transazioni in streaming v2, a `BeginPrepare ('b')` e al commit in due fasi v3, e a `StreamAbort` introdotto in v4; `Prepare` e `StreamPrepare` condividono lo stesso layout, entrambi a partire da `flag`. Da v2 in poi, le transazioni in streaming collocano `xid` immediatamente dopo i byte dei marcatori `Message`/`Type`/`Relation` e forniscono `parse_in_stream`.
- `PgOutputVersion`: da `V1` a `V4`; in v2/v3, `StreamAbort` trasporta solo `xid` e `subxid`, mentre v4 introduce `abort_lsn` e `abort_time`; codifica e decodifica selezionano il layout rigorosamente in base alla versione.
- `TupleData`, `TupleValue`, `OldTuple`: prestito in zero-copy dei byte dei frame per i quattro tipi di valore di colonna `'n'`, `'u'`, `'t'` e `'b'`.
- `PgLsn`: visualizzazione e parsing in esadecimale del formato `X/YYYYYYYY`; `PG_EPOCH_UNIX_MICRO` e `PG_EPOCH_UNIX_DAY` forniscono gli offset rispetto all'era del 2000-01-01.
