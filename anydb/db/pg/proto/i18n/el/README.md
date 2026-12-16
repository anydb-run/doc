# anydb_pg_proto

Καθαρό Rust codec για το wire protocol v3 του PostgreSQL: μηνύματα front-end και back-end, handshake SCRAM-SHA-256 σε και τις δύο κατευθύνσεις, μορφές κειμένου και binary που συνεργάζονται με το `anydb_base::Datum`, καθώς και codec `CopyBoth` και `pgoutput` v1–v4 για λογική αναπαραγωγή.

Χωρίς εξάρτηση από async runtime, χωρίς κατοχή socket. Τα μηνύματα δανείζονται απευθείας τα bytes λήψης· η κωδικοποίηση γράφει σε `WireBuf` που υλοποιείται από τον κλητή, το οποίο το network layer μπορεί να γράψει απευθείας σε pooled send buffers και να συμπληρώσει το μήκος τεσσάρων bytes in place. Το framing και το coalescing διαχειρίζονται από το network layer· αυτό το crate ελέγχει μόνο τους αριθμούς bytes ανά frame και τους αριθμούς παραμέτρων.

Για επεκταμένα queries, οι OIDs παραμέτρων `Parse`, οι τιμές παραμέτρων `Bind` και οι format codes αποθηκεύονται inline μέχρι συνηθισμένα μεγέθη (8 παράμετροι, 2 format codes)· δεν γίνεται heap allocation ανά μήνυμα για αυτές τις λίστες. Η heap allocation ενεργοποιείται μόνο όταν ξεπεραστεί η inline χωρητικότητα.

Η φάση εκκίνησης υποστηρίζει από v3.0 έως v3.2: το μήκος κλειδιού για `CancelRequest` και `BackendKeyData` αναλύεται από το μήκος στο wire, και το v3.2 μπορεί να μεταφέρει κλειδιά από 4 έως 256 bytes. Το `PG19_PARAMETER_STATUS` ενοποιεί τα τυπικά parameters που ο server πρέπει να αναφέρει μετά την ολοκλήρωση της εκκίνησης PG 19.

## Χρήση

### Μηνύματα και Πλαίσια

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Οι startup params δανείζονται από τον builder· πρέπει να παραμένουν ζωντανοί μέχρι την ολοκλήρωση της κωδικοποίησης
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Query και Sync είναι δύο γειτονικά μηνύματα· ο parser τα εξάγει διαδοχικά από το ίδιο byte slice
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Οι επεκταμένοι ακέραιοι χρησιμοποιούν σταθερό OID και big-endian binary format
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

Βλ. `examples/wire_round_trip.rs` για ένα πλήρες παράδειγμα.

Τα αποκωδικοποιημένα αποτελέσματα αναφέρονται στα πεδία εισόδου, οπότε το προηγούμενο μήνυμα πρέπει να απορριφθεί πριν την επόμενη ανάλυση.

### Επαλήθευση

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Σε περιβάλλον παραγωγής, ο ελεγκτής προέρχεται από pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Ένας σταθερός nonce διατηρεί την αναπαραγωγιμότητα; οι διακομιστές μπορούν να χρησιμοποιήσουν το ServerExchange::random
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

Βλ. `examples/scram_handshake.rs` για ένα πλήρες παράδειγμα.

## ΣΥΑ

### Εκκίνηση και Πρόσθιο

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`; το `secret` στο `CancelRequest` είναι ένα δανεισμένο κατάτμημα με όριο μήκους 4 έως 256 πεδίων. Οι παράμετροι εκκίνησης προσφέρουν πρόσβαση στα `user`, `database`, `options` και `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: αριθμοί έκδοσης πρωτοκόλλου; το `SslRequest { direct }` υποδεικνύει άμεση σύνδεση TLS όπου το πρώτο πεδίο είναι το TLS ClientHello.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: παράμετροι διαπραγμάτευσης εκκίνησης PG 19.
- `StartupParamBuilder`: συνδυάζει ζεύγη παραμέτρων `name\0value`; το `StartupParam` δανείζεται τον επαναληπτή πεδίων του.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: καθορίζει αν ο κοινός δείκτης `p` αναλύεται ως απλό/MD5 κωδικό ή ως απάντηση SASL.

### Πίσω μέρος

- `BeMessage`: όλα τα `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: πλήρη πεδία `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: πενταψήφιο SQLSTATE· συνηθισμένες συνθήκες είναι διαθέσιμες ως συσχετισμένες σταθερές· περιλαμβάνει λήξη χρόνου συναλλαγής `25P04`, λήξη χρόνου αδράνειας σε συναλλαγή `25P03`, μη διαθέσιμο κλείδωμα `55P03`, λήξη χρόνου αδράνειας συνεδρίας `57P05`, αποτυχημένη συναλλαγή `25P02`, αδιέξοδο `40P01` και απαγόρευση λειτουργίας σε ενεργή συναλλαγή `25001`.
- `FieldDescription`: όνομα στήλης, OID πίνακα, αριθμός χαρακτηριστικού, OID τύπου, πλάτος, τροποποιητής τύπου και μορφή· η `new_array` παράγει μονοδιάστατη στήλη πίνακα, επιστρέφοντας `None` όταν ο τύπος στοιχείου δεν διαθέτει array OID.

### Κωδικοποίηση και Περιορισμοί

- `WireBuf`: διεπαφή προορισμού κωδικοποίησης· το `Vec<u8>` είναι η προεπιλεγμένη υλοποίηση· το επίπεδο δικτύου μπορεί να το υλοποιήσει για επαναχρησιμοποιούμενα buffers αποστολής ώστε να γράφει μηνύματα απευθείας στο buffer.
- `MAX_FRAME_LEN`: προεπιλεγμένο όριο ανά πλαίσιο 64 MiB· ένα δηλωμένο μήκος που υπερβαίνει αυτό το όριο απορρίπτεται.
- `MAX_UNAUTH_FRAME_LEN`: όριο ανά πλαίσιο 16 KiB πριν ολοκληρωθεί η πιστοποίηση, εμποδίζοντας μη πιστοποιημένες συνδέσεις να προκαλέσουν διόγκωση χρήσης buffer.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ανώτατα όρια για αριθμό παραμέτρων, αριθμό στηλών αποτελέσματος και αριθμό στοιχείων πίνακα.
- `MAX_SASL_METHOD`: ανώτατο όριο στον αριθμό των μηχανισμών SASL που διαφημίζονται σε ένα μόνο αίτημα πιστοποίησης.
- `MAX_STARTUP_PACKET_LEN`: μέγιστο μέγεθος πακέτου εκκίνησης, σύμφωνα με τα 10000 bytes του PostgreSQL.

### OID Τύπων και Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: ενωμένη αντιστοίχιση μεταξύ scalar και array OIDs, επαναχρησιμοποιώντας απευθείας το `anydb_pg_err::OidMap` και το `SqlType` χωρίς να διατηρείται διπλότυπο πίνακα array OID· το `typlen` καλύπτει τύπους σταθερού πλάτους, το `cstring` είναι `-2`, το `vector` είναι μεταβλητού μήκους.
- `DynamicOidMap`: μαθαίνει δυναμικά OIDs από τον εκδότη βασισμένα στο `Type ('Y')` στη ροή αντιπροσώπευσης· υποστηρίζει αμφίπλευρη αναζήτηση ανά OID ή όνομα τύπου για `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` και `vector`.
- `encode_datum_text`, `encode_datum_binary`: οι ακέραιοι γράφονται μέσω `itoa` και οι πραγματικοί μέσω `zmij` απευθείας στον φορέα εξόδου.
- `encode_datum_typed`: διακρίνει το κειμενικό πρόθεμα και τη δυαδική σημαία `is_cidr` μεταξύ `inet` και `cidr` βάσει του τύπου της στήλης· προσθέτει μετατόπιση `+00` στο κείμενο `timestamptz`.
- `DecodeBuf`: αποκωδικοποίηση κειμένου και δυαδικών· οι κειμενικές και byte συμβολοσειρές δανείζονται από την είσοδο, ενώ τα `numeric`, τα escape `bytea`, τα `vector` και τα δυαδικά `varbit` δανείζονται από έναν εσωτερικό φορέα.
- Καλύπτει το `bool`, όλα τα πλάτη ακέραιων, `float4`/`float8`, `text`, `bytea`, `uuid`, `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, `vector`, `jsonb`, `pg_lsn`, `bit`/`varbit`, `inet`/`cidr` και `numeric`.
- Το `pg_lsn` αποκωδικοποιείται σε `Uint8` και το κείμενο `varbit` σε `Text`· κανένα από τα δύο δεν διαθέτει εξειδικευμένη παραλλαγή στο `Datum`.
- Το `infinity` για `timestamp` και οι πολυδιάστατοι πίνακες υπερβαίνουν το εκφραστικό εύρος του `Datum`· επιστρέφεται σφάλμα `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: κειμενικές και δυαδικές μορφές για μονοδιάστατους πίνακες, με κωδικοποίηση κάθε στοιχείου σύμφωνα με τον αναφερόμενο τύπο του.
- `encode_record_binary`, `decode_record_binary`: δυαδική σειρά πεδίων για ανώνυμο σύνθετο `record` (OID 2249)· τα φορτία πεδίων διατηρούνται ως έχουν σύμφωνα με τους αντίστοιχους τύπους τους, και πίνακες όπως `text[]` μπορούν να ενσωματωθούν.
- `encode_record_array_binary`, `decode_record_array_binary`: δυαδική πλήρης διαδρομή για πίνακες `_record` (OID 2287)· το κεφάλαιο του πίνακα και το μήκος κάθε στοιχείου αναλύονται ομοιόμορφα μέσω δομής σταθερού μεγέθους.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: δομές σταθερού μεγέθους `zerocopy` που χρησιμοποιούν big-endian `I32`/`U32`· τα προθέματα πίνακα και σύνθετου εγγραφής δεν εξάγονται πλέον χειροκίνητα βάσει byte offset.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: τυπικές σταθερές OID για `record`, `_record` και `unknown`· οι παράμετροι `unknown` δεσμεύονται ως κείμενο τόσο στην κειμενική όσο και στην δυαδική μορφή.

### SCRAM και MD5

- `ServerSecret`: ανάλυση, δημιουργία και έκδοση `SCRAM-SHA-256$<iterations>:<salt>$<StoredKey>:<ServerKey>`.
- Και ο client και ο server εφαρμόζουν SASLprep (RFC 4013) στον κωδικό πρόσβασης πριν από το PBKDF2· εφόσον η κανονικοποίηση δεν είναι δυνατή, γίνεται επαναφορά στα αρχικά bytes, σύμφωνα με το PostgreSQL.
- `ServerExchange`: τριβάθμια διαπραγμάτευση πλευράς server· το `client_first` επιστρέφει `server-first-message`, το `client_final` επιβεβαιώνει την απόδειξη και επιστρέφει `server-final-message`.
- `ClientExchange`: διαπραγμάτευση πλευράς client· `first`, `final_message`, `verify_server_final`.
- `md5_password`: παράγει την απόκριση παλαιού τύπου PostgreSQL `md5(md5(password || user) || salt)`.

### Λογική Αναπαραγωγή

- `ReplMsg`: `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) και `HotStandbyFeedback` (`'h'`) σε ρεύμα `CopyBoth`· η κωδικοποίηση παραλείπει τον εξωτερικό σηματοδότη `CopyData`, ενώ η `parse` αποδέχεται εξίσου το φορτίο.
- `PgOutputMsg`: `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, καθώς και συναλλαγές ροής v2, `BeginPrepare ('b')`/διφασική εκτέλεση v3 και `StreamAbort` v4-εκτεταμένη· το `Prepare` και το `StreamPrepare` έχουν κοινή διάταξη και τα δύο ξεκινούν με `flag`. Από v2 και μετά, οι συναλλαγές ροής τοποθετούν το `xid` αμέσως μετά το byte σηματοδότη `Message`/`Type`/`Relation`, ενώ παρέχεται η `parse_in_stream`.
- `PgOutputVersion`: από `V1` έως `V4`· το `StreamAbort` μεταφέρει μόνο `xid` και `subxid` στις v2/v3, η v4 προσθέτει `abort_lsn` και `abort_time`· η κωδικοποίηση και αποκωδικοποίηση επιλέγουν αυστηρά τη διάταξη ανά έκδοση.
- `TupleData`, `TupleValue`, `OldTuple`: δανεισμός μηδενικής αντιγραφής από τα bytes του πλαισίου για τους τέσσερις τύπους τιμών στηλών `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: δεκαεξαδική απεικόνιση και ανάλυση του `X/YYYYYYYY`· τα `PG_EPOCH_UNIX_MICRO` και `PG_EPOCH_UNIX_DAY` παρέχουν μετατοπίσεις από το epoch 2000-01-01.
