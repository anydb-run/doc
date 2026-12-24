# anydb_pg_proto

Codec πρωτοκόλλου καλωδίου PostgreSQL v3 υλοποιημένος καθαρά σε Rust: υποστηρίζει μηνύματα front-end και back-end, χειραψίονο SCRAM-SHA-256 διευθύντομα, μορφές κειμένου και binary που αλληλεπιδρούν με `anydb_base::Datum`, καθώς και codec `CopyBoth` και `pgoutput` v1–v4 για λογική αντιγραφή.

Χωρίς εξάρτηση από ασύγχρονο runtime, δεν κατέχει ιδιοκτησία socket. Τα μηνύματα δανείζουν απευθείας τα ληφθέντα bytes. Η κωδικοποίηση γράφει σε `WireBuf` που υλοποιεί ο καλών· το επίπεδο δικτύου μπορεί να τα γράψει απευθυσία σε pooled buffer αποστολής και να συμπληρώσει in-place το πεδίο μήκους 4 bytes. Η πλαιρίωση και η συγχώνευση αντιμετωπίζονται από το επίπεδο δικτύου· αυτό το crate επιβεβαιώνει μόνο τον αριθμό bytes και params ανά πλαίσιο.

Για το extended query, τα OID params του `Parse`, οι τιμές params και format codes του `Bind` αποθηκεύονται inline για συνηθισμένα μεγέθη (8 params, 2 format codes). Αυτές οι λίστες δεν κάνουν heap allocation ανά μήνυμα. Heap allocation γίνεται μόνο όταν ξεπεραστεί η inline χωρητικότητα.

Το startup stage υποστηρίζει από v3.0 έως v3.2: το μήκος κλειδιού του `CancelRequest` και `BackendKeyData` εξάγεται από το on-wire length. Το v3.2 μπορεί να μεταφέρει κλειδιά 4 έως 256 bytes. Η `PG19_PARAMETER_STATUS` παραθέτει τα standard params που ο server αναμένεται να αναφέρει μετά το startup PG 19.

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
  // Τα startup params δανείζονται από τον builder. Πρέπει να παραμένουν ζωντανά πριν ολοκληρωθεί η κωδικοποίηση.
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Το Query και το Sync είναι δύο συνεχόμενα μηνύματα. Ο parser εξάγει διαδοχικά από την ίδια byte slice.
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Τα extended integers χρησιμοποιούν fixed OID και big-endian binary format.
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

Δείτε το `examples/wire_round_trip.rs` για πλήρες παράδειγμα.

Το αποτέλεσμα αποκωδικοποίησης δανείζεται από τα εισερχόμενα bytes, οπότε το προηγούμενο μήνυμα πρέπει να απορριφθεί πριν την επόμενη analysis.

### Επαλήθευση

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Σε παραγωγικό περιβάλλον, οι validators προέρχονται από pg_authid.
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Το fixed nonce εξασφαλίζει αναπαραγωγιμότητα. Ο server μπορεί να μεταβεί σε `ServerExchange::random`.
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

Δείτε το `examples/scram_handshake.rs` για πλήρες παράδειγμα.

## API

### Εκκίνηση και Πρόσθιο

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`. Το `secret` στο `CancelRequest` είναι δανεισμένο slice με όριο μήκους 4–256 bytes. Τα startup params εκθέτουν accessors για `user`, `database`, `options`, `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: αριθμοί έκδοσης πρωτοκόλλου. Το `SslRequest { direct }` σημαίνει άμεση TLS σύνδεση, του οποίου το πρώτο byte είναι TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: παράμετροι διαπραγμάτευσης εκκίνησης PG 19.
- `StartupParamBuilder`: συμπληρώνει ζεύγη `name\0value`. Το `StartupParam` δανείζεται τον byte iterator του.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: καθορίζει αν το κοινό `p` flag θα-parse ως plaintext/MD5 password ή ως SASL response.

### Πίσω μέρος

- `BeMessage`: περιλαμβάνει όλα τα `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: πλήρη πεδία `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: 5-byte SQLSTATE. Συνήθη conditions παρέχονται ως associated constants. Περιλαμβάνει transaction timeout `25P04`, idle-in-transaction timeout `25P03`, lock unavailable `55P03`, idle session timeout `57P05`, transaction failure `25P02`, deadlock `40P01`, και απαγορευμένη operation σε ενεργό transaction `25001`.
- `FieldDescription`: όνομα στήλης, table OID, attribute number, type OID, width, type modifier και format. Το `new_array` δημιουργεί μονοδιάστατη array στήλη. Επιστρέφει `None` αν το element type δεν έχει array OID.

### Κωδικοποίηση και Περιορισμοί

- `WireBuf`: interface προορισμού κωδικοποίησης. Το `Vec<u8>` είναι η default implementation. Το επίπεδο δικτύου μπορεί να υλοποιήσει αυτό το interface για pooled buffer αποστολής, γράφοντας μηνύματα απευθυσία στο buffer.
- `MAX_FRAME_LEN`: default όριο ανά frame 64 MiB. Αναφερόμενο μήκος που υπερβαίνει αυτό το όριο απορρίπτεται.
- `MAX_UNAUTH_FRAME_LEN`: όριο ανά frame 16 KiB πριν ολοκληρωθεί η authentication, για πρόληψη buffer amplification σε unauthenticated συνδέσεις.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: οροί αριθμού params, αριθμού result columns και αριθμού array elements.
- `MAX_SASL_METHOD`: μέγιστος αριθμός SASL mechanisms που αναγγέλλονται σε μία authentication request.
- `MAX_STARTUP_PACKET_LEN`: μέγιστο μέγεθος startup packet, συμβατό με τα 10000 bytes του PostgreSQL.

### OID Τύπων και Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ενιαία mapping μεταξύ scalar και array OID, επαναχρησιμοποιώντας απευθυσία `anydb_pg_err::OidMap` και `SqlType`, χωρίς συντήρηση duplicate array OID table. Το `typlen` καλύπτει fixed-size types, το `cstring` είναι `-2`, το `vector` είναι variable-length.
- `DynamicOidMap`: μαθαίνει δυναμικά OID από τον εκδότη με βάση το μήνυμα `Type ('Y')` στη ροή αναπαραγωγής· υποστηρίζει αμφίδρομη αναζήτηση ανά OID ή όνομα τύπου για τους τύπους `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` και `vector`.
- `encode_datum_text`, `encode_datum_binary`: τα ακέραια γράφονται απευθείας στον φορέα εξόδου μέσω του `itoa`, ενώ τα δεκαδικά μέσω του `zmij`.
- `encode_datum_typed`: διακρίνει ανάλογα με τον τύπο της στήλης το κειμενικό πρόθεμα των `inet` και `cidr` και τη δυαδική σημαία `is_cidr`· προσθέτει τη μετατόπιση `+00` στο κείμενο των `timestamptz`.
- `DecodeBuf`: αποκωδικοποίηση κειμένου και δυαδικών δεδομένων· το κείμενο και τα byte-strings δανείζονται από την είσοδο, ενώ τα `numeric`, τα escape-ποιημένα `bytea`, τα `vector` και τα δυαδικά `varbit` δανείζονται από έναν εσωτερικό φορέα.
- Καλύπτει τους τύπους `bool`, όλα τα μεγέθη ακέραιων, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` και `numeric`.
- Το `pg_lsn` αποκωδικοποιείται ως `Uint8`, ενώ το κείμενο των `varbit` ως `Text`· κανένας από τους δύο δεν διαθέτει ειδική παραλλαγή στο `Datum`.
- Η τιμή `infinity` των `timestamp` και οι πολυδιάστατοι πίνακες υπερβαίνουν το εκφράσιμο εύρος του `Datum`· επιστρέφεται σφάλμα `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: κειμενικές και δυαδικές μορφές μονοδιάστατων πινάκων, στις οποίες κάθε στοιχείο κωδικοποιείται ξεχωριστά σύμφωνα με τον δηλωμένο τύπο του.
- `encode_record_binary`, `decode_record_binary`: αλληλουχία δυαδικών πεδίων για τον ανώνυμο σύνθετο τύπο `record` (OID 2249)· τα φορτία κάθε πεδίου διατηρούνται αυτούσια ανά τύπο, και πίνακες όπως το `text[]` μπορούν να είναι ενσωματωμένοι.
- `encode_record_array_binary`, `decode_record_array_binary`: δυαδική εισαγωγή/εξαγωγή για πίνακες `_record` (OID 2287)· η κεφαλίδα του πίνακα και το μήκος κάθε στοιχείου αναλύονται ομοιόμορφα μέσω δομών σταθερού μεγέθους.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: δομές σταθερού μεγέθους `zerocopy` με big-endian `I32`/`U32`· τα προθέματα των πινάκων και των σύνθετων καταγραφών δεν αποκομίζονται πλέον χειροκίνητα μέσω μετακίνησης byte.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: πρότυπες σταθερές OID για τους τύπους `record`, `_record` και `unknown`· οι παράμετροι `unknown` συνδέονται ως κείμενο και στις κειμενικές και στις δυαδικές μορφές.

### SCRAM και MD5

- `ServerSecret`: αναλύει, δημιουργεί και εξάγει το `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Τόσο ο πελάτης όσο και ο διακομιστής εφαρμόζουν κανονικοποίηση SASLprep (RFC 4013) στον κωδικό πρόσβασης πριν από την εκτέλεση του PBKDF2· αν η κανονικοποίηση αποτύχει, χρησιμοποιούνται τα αρχικά byte, σύμφωνα με τη συμπεριφορά του PostgreSQL.
- `ServerExchange`: τριβήβαια χειραψία διακομιστή· το `client_first` επιστρέφει το `server-first-message`, ενώ το `client_final` επαληθεύει το απόδειγμα και επιστρέφει το `server-final-message`.
- `ClientExchange`: διαπραγμάτευση πλευράς client· `first`, `final_message`, `verify_server_final`.
- `md5_password`: παράγει την απόκριση `md5(md5(password || user) || salt)` του παλαιού PostgreSQL.

### Λογική Αναπαραγωγή

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) και `HotStandbyFeedback` (`'h'`) στη ροή `CopyBoth`· κατά την κωδικοποίηση παραλείπεται το εξωτερικό σημάδι `CopyData`, ενώ η `parse` δεχάζεται το ίδιο φορτίο.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, καθώς και συναλλαγές ροής v2, `BeginPrepare ('b')`/διφασική επιβεβαίωση v3 και το επεκταμένο `StreamAbort` v4· τα `Prepare` και `StreamPrepare` μοιράζονται την ίδια διάταξη και ξεκινούν από τη σημαία `flag`. Από τη v2 και μετά, οι συναλλαγές ροής τοποθετούν το `xid` αμέσως μετά τα byte σημάτων `Message`/`Type`/`Relation` και παρέχουν το `parse_in_stream`.
- `PgOutputVersion`: από `V1` έως `V4`· το `StreamAbort` στη v2/v3 περιλαμβάνει μόνο τα `xid` και `subxid`, ενώ στη v4 προστέθηκαν τα `abort_lsn` και `abort_time`· η κωδικοποίηση και η αποκωδικοποίηση επιλέγουν αυστηρά τη διάταξη ανά έκδοση.
- `TupleData`, `TupleValue`, `OldTuple`: δανεισμός χωρίς αντιγραφή των byte πλαισίων για τους τέσσερις τύπους τιμών στηλών `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: εμφάνιση και ανάλυση της δεκαεξαδικής μορφής `X/YYYYYYYY`· τα `PG_EPOCH_UNIX_MICRO` και `PG_EPOCH_UNIX_DAY` παρέχουν τη μετατόπιση ως προς την εποχή 2000-01-01.
