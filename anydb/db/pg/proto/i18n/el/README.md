# anydb_pg_proto

Αποκωδικοποιητής και κωδικοποιητής σε καθαρό Rust για το καλωδιακό πρωτόκολλο PostgreSQL v3: μηνύματα front-end και back-end, αμφίδρομη χειραψία SCRAM-SHA-256, κωδικοποίηση/αποκωδικοποίηση κειμενικών και δυαδικών μορφών σε διασύνδεση με `anydb_base::Datum`, καθώς και `CopyBoth` και `pgoutput` v1–v4 που απαιτούνται για τη λογική αντιγραφή.

Δεν εξαρτάται από ασύγχρονο runtime και δεν κατέχει socket. Τα μηνύματα δανείζονται απευθείας τα παραληφθέντα byte· η κωδικοποίηση γράφεται σε ένα `WireBuf` που υλοποιεί ο καλών, ώστε το στρώμα δικτύου να γράφει απευθείας σε συσσωρευμένα (pool) μπλοκ αποστολής και να επαναπληρώνει επιτόπου το μήκος τεσσάρων byte. Η διαίρεση σε θραύσματα και η συγχώνευση πακέτων (TCP coalescing) αναλύονται στο στρώμα δικτύου· αυτό το crate επαληθεύει μόνο τον αριθμό byte ανά πλαίσιο και τον αριθμό παραμέτρων.

Στις επεκταμένες ερωτήσεις, τα OID παραμέτρων του `Parse`, οι τιμές παραμέτρων και οι κωδικοί μορφής του `Bind` αποθηκεύονται inline για συνηθισμένες κλίμακες (8 παράμετροι, 2 κωδικοί μορφής), χωρίς ξεχωριστή κατανομή heap ανά μήνυμα για αυτές τις λίστες· μόνο όταν ξεπερνιέται η inline χωρητικότητα γίνεται fallback στη heap.

Η φάση εκκίνησης υποστηρίζει από v3.0 έως v3.2: το μήκος του κλειδιού στα `CancelRequest` και `BackendKeyData` αναλύεται βάσει του μήκους που μεταδίδεται στο stream· το v3.2 μπορεί να φέρει κλειδιά 4 έως 256 byte. Το `PG19_PARAMETER_STATUS` παρέχει τις προτυπωμένες παραμέτρους που πρέπει να επιστραφούν μετά την ολοκλήρωση της εκκίνησης του PG 19.

## Χρήση

### Μηνύματα και πλαίσια

```rust
use std::error::Error;

use anydb_base::{Datum, SqlType};
use anydb_pg_proto::{
  AuthKind, DecodeBuf, FeMessage, FeStartupPacket, ProtocolVersion,
  StartupParamBuilder, encode_datum_binary,
};

fn main() -> Result<(), Box<dyn Error>> {
  // Οι παράμετροι εκκίνησης δανείζονται από τον builder· πρέπει να παραμένουν ζωντανές μέχρι να ολοκληρωθεί η κωδικοποίηση
  let mut builder = StartupParamBuilder::new();
  builder.insert("user", "alice")?;
  builder.insert("database", "app")?;
  let startup = FeStartupPacket::StartupMessage {
    version: ProtocolVersion::new(3, 0),
    param: builder.as_param(),
  };
  let mut wire = Vec::new();
  startup.encode(&mut wire)?;

  // Η ερώτηση και το Sync είναι δύο γειτονικά μηνύματα· ο αναλυτής τα εξάγει διαδοχικά από το ίδιο τμήμα byte
  let mut wire = Vec::new();
  FeMessage::Query { query: "SELECT 1" }.encode(&mut wire)?;
  FeMessage::Sync.encode(&mut wire)?;
  let mut input = wire.as_slice();
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Query { query: "SELECT 1" });
  let message = FeMessage::parse_with(&mut input, AuthKind::Password)?.unwrap();
  assert_eq!(message, FeMessage::Sync);

  // Οι επεκταμένοι ακέραιοι χρησιμοποιούν σταθερό OID και big-endian δυαδική μορφή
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

Για πλήρες παράδειγμα, δείτε το `examples/wire_round_trip.rs`.

Το αποτέλεσμα αποκωδικοποίησης δανείζεται τα εισερχόμενα byte, οπότε το προηγούμενο μήνυμα πρέπει να απορρίπτεται πριν από την επόμενη ανάλυση.

### Πιστοποίηση

```rust
use std::error::Error;

use anydb_pg_proto::{ClientExchange, ServerExchange, ServerSecret};

fn main() -> Result<(), Box<dyn Error>> {
  // Σε πραγματική ανάπτυξη, το verifier προέρχεται από το pg_authid
  let salt = b"0123456789abcdef";
  let secret = ServerSecret::from_password(b"pencil", salt, 4_096)?;

  // Σταθερό nonce για αναπαραγωγή· ο διακομιστής μπορεί να χρησιμοποιήσει το ServerExchange::random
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

Για πλήρες παράδειγμα, δείτε το `examples/scram_handshake.rs`.

## Διασυνδέσεις

### Εκκίνηση και front-end

- `FeStartupPacket`: `StartupMessage`, `SSLRequest`, `GSSENCRequest`, `CancelRequest`· το `secret` του `CancelRequest` είναι δανεισμένο slice, περιορισμένο σε μήκος 4 έως 256 byte. Οι παράμετροι εκκίνησης παρέχουν accessors για `user`, `database`, `options`, `application_name`.
- `PROTOCOL_VERSION_3`, `PROTOCOL_VERSION_3_2`: αριθμοί έκδοσης πρωτοκόλλου· το `SslRequest { direct }` σημαίνει ότι το πρώτο byte είναι ήδη TLS ClientHello, δηλαδή άμεση σύνδεση TLS.
- `PG19_PARAMETER_STATUS`, `SERVER_VERSION`, `SERVER_VERSION_NUM`, `CLIENT_ENCODING`, `DATE_STYLE`, `TIME_ZONE`: παράμετροι διαπραγμάτευσης εκκίνησης του PG 19.
- `StartupParamBuilder`: κατασκευή ζευγών παραμέτρων `name\0value`· το `StartupParam` δανείζεται και επαναλαμβάνει τα byte του.
- `FeMessage`: `Query`, `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Sync`, `Flush`, `Terminate`, `CopyData`, `CopyDone`, `CopyFail`, `PasswordMessage`, `SaslInitialResponse`, `SaslResponse`.
- `AuthKind`: επιλέγει αν το κοινό πεδίο `p` αναλύεται ως κείμενο/MD5 κωδικός ή ως απάντηση SASL.

### Back-end

- `BeMessage`: όλα τα `Authentication*`, `ParameterStatus`, `BackendKeyData`, `ReadyForQuery`, `RowDescription`, `DataRow`, `CommandComplete`, `ParseComplete`, `BindComplete`, `CloseComplete`, `NoData`, `ParameterDescription`, `EmptyQueryResponse`, `NegotiateProtocolVersion`, `ErrorResponse`, `NoticeResponse`, `NotificationResponse`, `CopyInResponse`, `CopyOutResponse`, `CopyBothResponse`, `CopyData`, `CopyDone`, `CopyFail`.
- `ErrorResponse`: πλήρη πεδία `S`/`V`/`C`/`M`/`D`/`H`/`P`/`p`/`q`/`W`/`s`/`t`/`c`/`d`/`n`/`F`/`L`/`R`.
- `SqlState`: πενταψήφιο SQLSTATE· οι συχνές καταστάσεις παρέχονται μέσω συσχετισμένων σταθερών· περιλαμβάνει λήξη προθεσμίας συναλλαγής `25P04`, λήξη προθεσμίας ανενεργού συναλλαγής `25P03`, μη διαθεσιμότητα κλειδώματος `55P03`, λήξη προθεσμίας ανενεργού σύνδεσης `57P05`, αποτυχημένη συναλλαγή `25P02`, αδιέξοδο `40P01` και απαγορευμένη λειτουργία εντός ενεργής συναλλαγής `25001`.
- `FieldDescription`: όνομα στήλης, OID πίνακα, αριθμός ιδιότητας, OID τύπου, πλάτος, τροποποιητής τύπου και μορφή· το `new_array` δημιουργεί στήλη μονοδιάστατου πίνακα· επιστρέφει `None` όταν ο τύπος στοιχείου δεν διαθέτει OID πίνακα.

### Κωδικοποίηση και περιορισμοί

- `WireBuf`: διεπαφή στόχου κωδικοποίησης· το `Vec<u8>` είναι η προεπιλεγμένη υλοποίηση· το στρώμα δικτύου μπορεί να το υλοποιήσει για συσσωρευμένα μπλοκ αποστολής, ώστε να γράφει τα μηνύματα απευθείας στα μπλοκ.
- `MAX_FRAME_LEN`: προεπιλεγμένο ανώτατο όριο 64 MiB ανά πλαίσιο· οποιοδήποτε δηλωμένο μήκος που υπερβαίνει το όριο απορρίπτεται.
- `MAX_UNAUTH_FRAME_LEN`: ανώτατο όριο 16 KiB ανά πλαίσιο πριν από την ολοκλήρωση της πιστοποίησης, ώστε να αποφεύγεται η διεύρυνση buffer από μη πιστοποιημένες συνδέσεις.
- `MAX_PARAM_COUNT`, `MAX_FIELD_COUNT`, `MAX_ARRAY_LEN`: ανώτατα όρια αριθμού παραμέτρων, στηλών αποτελέσματος και στοιχείων πίνακα.
- `MAX_SASL_METHOD`: ανώτατος αριθμός μηχανισμών SASL που ανακοινώνονται σε μία αίτηση πιστοποίησης.
- `MAX_STARTUP_PACKET_LEN`: Μέγιστο μέγεθος πακέτου εκκίνησης, ταιριάζει με τα 10000 οκτάδα του PostgreSQL.

### OID τύπων και Datum

- `array_oid`, `element_oid`, `is_array_oid`, `type_len`: Ενιαίος χάρτης μεταξύ OID βαθμωτών τιμών και OID πινάκων, επαναχρησιμοποιώντας απευθείας το `anydb_pg_err::OidMap` και το `SqlType`, χωρίς διατήρηση επαναλαμβανομένου πίνακα OID πινάκων· το `typlen` καλύπτει τους τύπους σταθερού μήκους, το `cstring` είναι `-2`, το `vector` είναι μεταβλητού μήκους.
- `DynamicOidMap`: Μαθαίνει δυναμικά τα OID του εκδότη βάσει των `Type ('Y')` στη ροή αντιγραφής και επιτρέπει αμφίδρομη αναζήτηση ανά OID ή όνομα τύπου για τα `i8`, `u8`, `u16`, `u32`, `u64`, `i128`, `u128` και `vector`.
- `encode_datum_text`, `encode_datum_binary`: Τα ακέραια γράφονται απευθείας στον buffer εξόδου με το `itoa`, ενώ τα πραγματικού αριθμού με το `zmij`.
- `encode_datum_typed`: Διακρίνει ανά τύπο στήλης τα κειμενικά προθέματα για τα `inet` και `cidr`, καθώς και τη δυαδική σημαία `is_cidr`· για τα `timestamptz` προσθέτει στη κειμενική μορφή τη μετατόπιση `+00`.
- `DecodeBuf`: Αποκωδικοποίηση κειμένου και δυαδικών δεδομένων· το κείμενο και οι συμβολοσειρές οκτάδων δανείζονται από την είσοδο, ενώ τα `numeric`, το `bytea` μετά από escape, το `vector` και τα δυαδικά `varbit` δανείζονται από εσωτερικό buffer.
- Καλύπτει το `bool`, όλα τα εύρη ακέραιων, τα `float4`/`float8`, το `text`, το `bytea`, το `uuid`, το `timestamp`, το `timestamptz`, το `date`, το `time`, το `timetz`, το `interval`, το `vector`, το `jsonb`, το `pg_lsn`, το `bit`/`varbit`, τα `inet`/`cidr` και το `numeric`.
- Το `pg_lsn` αποκωδικοποιείται ως `Uint8`, το κειμενικό `varbit` ως `Text`· κανένα από τα δύο δεν διαθέτει ξεχωριστή παραλλαγή στο `Datum`.
- Η τιμή `infinity` του `timestamp` και οι πολυδιάστατοι πίνακες δεν περιλαμβάνονται στο πεδίο έκφρασης του `Datum`, επιστρέφεται σφάλμα `Unsupported`.
- `encode_array_text`, `decode_array_text`, `encode_array_binary`, `decode_array_binary`: Κειμενική και δυαδική μορφή μονοδιάστατων πινάκων, με κωδικοποίηση στοιχείο-προς-στοιχείο σύμφωνα με τον δηλωμένο τύπο.
- `encode_record_binary`, `decode_record_binary`: Δυαδική ακολουθία πεδίων για ανώνυμους σύνθετους τύπους `record` (OID 2249), όπου το φορτίο κάθε πεδίου διατηρείται αυτούσιο σύμφωνα με τον τύπο του και επιτρέπονται ενσωματωμένοι πίνακες όπως `text[]`.
- `encode_record_array_binary`, `decode_record_array_binary`: Δυαδική επανακωδICOΠΟΙΗΣΗ (round-trip) πινάκων `_record` (OID 2287), όπου τόσο η κεφαλίδα του πίνακα όσο και το μήκος κάθε στοιχείου αναλύονται ενιαία μέσω δομών σταθερού μήκους.
- `ArrayHead`, `ArrayDimHead`, `RecordHead`, `RecordFieldHead`: Δομές σταθερού μήκους `zerocopy` που χρησιμοποιούν big-endian `I32`/`U32`· τα προθέματα των πινάκων και των σύνθετων εγγραφών δεν υπολογίζονται πλέον χειροκίνητα μέσω μετατόπισης οκτάδων.
- `RECORD_OID`, `RECORD_ARRAY_OID`, `UNKNOWN_OID`: Πρότυπες σταθερές OID για τα `record`, `_record` και `unknown`· οι παράμετροι `unknown` δένονται ως κείμενο τόσο σε κειμενική όσο και σε δυαδική μορφή.

### SCRAM και MD5

- `ServerSecret`: Ανάλυση, δημιουργία και εξαγωγή `SCRAM-SHA-256$<αριθμός επαναλήψεων>:<αλάτι>$<StoredKey>:<ServerKey>`.
- Τόσο ο πελάτης όσο και ο διακομιστής εφαρμόζουν το SASLprep (RFC 4013) στον κωδικό πρόσβασης πριν από το PBKDF2· όταν δεν είναι δυνατή η κανονικοποίηση, επιστρέφουν τα αρχικά οκτάδα, σύμφωνα με το PostgreSQL.
- `ServerExchange`: Τριμερής χειραψία από τον διακομιστή· το `client_first` επιστρέφει το `server-first-message`, το `client_final` επαληθεύει την απόδειξη και επιστρέφει το `server-final-message`.
- `ClientExchange`: Χειραψία από τον πελάτη· `first`, `final_message`, `verify_server_final`.
- `md5_password`: Δημιουργεί την παραδοσιακή απάντηση MD5 του PostgreSQL: `md5(md5(password || user) || salt)`.

### Λογική αντιγραφή

- `ReplMsg`: Στη ροή `CopyBoth` περιλαμβάνει τα `XLogData` (`'w'`), `PrimaryKeepalive` (`'k'`), `StandbyStatusUpdate` (`'r'`) και `HotStandbyFeedback` (`'h'`)· κατά την κωδικοποίηση δεν περιλαμβάνεται το εξωτερικό σημάδι `CopyData`, ενώ η `parse` δέχεται επίσης μόνο το φορτίο του.
- `PgOutputMsg`: Περιλαμβάνει τα `Begin`, `Commit`, `Origin`, `Message ('M')`, `Type`, `Relation`, `Insert`, `Update`, `Delete`, `Truncate`, καθώς και συναλλαγές ροής v2, `BeginPrepare ('b')` / διφασικές συναλλαγές v3 και την επέκταση `StreamAbort` v4· τα `Prepare` και `StreamPrepare` έχουν ίδια διάταξη και ξεκινούν και τα δύο από το `flag`. Από την v2 και μετά, οι συναλλαγές ροής ακολουθούν αμέσως μετά τα οκτάδα των σημάνσεων `Message`/`Type`/`Relation` με το `xid`, και παρέχεται το `parse_in_stream`.
- `PgOutputVersion`: Από `V1` έως `V4`· στα v2/v3 το `StreamAbort` περιλαμβάνει μόνο τα `xid` και `subxid`, ενώ στο v4 προστίθενται τα `abort_lsn` και `abort_time`· η κωδικοποίηση και η αποκωδικοποίηση επιλέγουν αυστηρά τη διάταξη σύμφωνα με την έκδοση.
- `TupleData`, `TupleValue`, `OldTuple`: δανεισμός byte πλαισίου με μηδενική αντιγραφή για τους τέσσερις τύπους τιμών στηλών `'n'`, `'u'`, `'t'`, `'b'`.
- `PgLsn`: δεκαεξαδική αναπαράσταση και ανάλυση μορφής `X/YYYYYYYY`· `PG_EPOCH_UNIX_MICRO`, `PG_EPOCH_UNIX_DAY` δίνουν τη μετατόπιση της εποχής 2000-01-01.
