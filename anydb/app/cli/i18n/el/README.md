# anydb_cli

Το `anydb` αποτελεί την ενιαία διαδρομή γραμμής εντολών του anydb: λειτουργεί τόσο ως διαδραστικός πελάτης PostgreSQL v3 υλοποιημένος εξ ολοκλήρου σε Rust, όσο και ως ολοκληρωμένο εργαλείο διαχείρισης για ενοικιαστές, βάσεις δεδομένων, ρόλους, αντιγραφές και χρεώσεις. Το εκτελέσιμο ονομάζεται `anydb`, το crate ονομάζεται `anydb_cli` και, εκ προθέσεως, δεν εξαρτάται από το `app/embed`, ώστε να μπορεί να κατασκευαστεί παράλληλα με τον ενσωματωμένο μηχανισμό.

Το επίπεδο πρωτοκόλλου επαναχρησιμοποιεί απευθείας τη διαίρεση σε πλαίσια και τη μετάδοση TLS από το [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), καθώς και το πακέτο εκκίνησης, το SCRAM-SHA-256 και την κωδικοποίηση/αποκωδικοποίηση των `RowDescription` και `DataRow` από το [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Οι εντολές keyspace και επιθεώρησης υγείας προσπελαύνονται μέσω του PD HTTP API v2, χωρίς να απαιτείται η εκκίνηση του χρόνου εκτέλεσης του πελάτη TiKV.

## Χαρακτηριστικά

- Λειτουργικό περιβάλλον `hio` ενός πυρήνα: οι συνδέσεις, το TLS και τα αιτήματα PD HTTP ολοκληρώνονται στον τρέχοντα πυρήνα, χωρίς κοινή κατάσταση μεταξύ νημάτων.
- Το `clap_args` αναλαμβάνει την ανάλυση της γραμμής εντολών και υποστηρίζει αυτόματα τα `--version` / `--help`· κάθε υποεντολή διαθέτει ξεχωριστή σελίδα βοήθειας.
- Το `serde_nt` διαβάζει τη διαμόρφωση NestedText· η σειρά προτεραιότητας είναι σταθερά: γραμμή εντολών > μεταβλητές περιβάλλοντος > `.nt` > προεπιλεγμένες τιμές.
- Η πιστοποίηση υποστηρίζει cleartext, MD5 και SCRAM-SHA-256 (RFC 5802 / 7677).
- Οι `--sslmode disable|allow|prefer|require|verify-ca|verify-full` και `--no-tls` ελέγχουν την ασφάλεια της μετάδοσης· η `--no-tls` έχει την υψηλότερη προτεραιότητα.
- Τα αποτελέσματα εκτυπώνονται ενιαία σε στοιχειωμένο πίνακα, CSV ή JSON· στο JSON οι ακέραιοι, τα δεκατικά και οι λογικές τιμές διατηρούν το αρχικό τους είδος, ενώ τα υπόλοιπα εκτυπώνονται ως συμβολοσειρές.
- Όταν ο διακομιστής επιστρέφει τον κωδικό `42501`, η διεργασία τερματίζεται με μη μηδενικό κωδικό εξόδου και εκτυπώνει ένα πρακτικό HINT.

## Κατασκευή και εκτέλεση

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Μπορείτε επίσης να εκτελέσετε απευθείας:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Παγκόσμιες επιλογές

| Επιλογή | Περιγραφή |
| --- | --- |
| `--host <HOST>` | Διεύθυνση PostgreSQL / anydbd, προεπιλεγμένη `127.0.0.1` |
| `--port <PORT>` | Λιμένας, προεπιλεγμένος `5432` |
| `--user <USER>` | Ρόλος σύνδεσης· μπορεί να γραφεί ως `role@tenant` |
| `--password <PASSWORD>` | Κωδικός πρόσβασης· αν δεν δοθεί, διαβάζεται από το `PGPASSWORD` |
| `--database <DATABASE>` | Στόχος βάσης δεδομένων |
| `--tenant <TENANT>` | Ενοικιαστής συνεδρίας· υπερισχύει του ενοικιαστή στο `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Προθήκη keyspace για το API v2, προεπιλεγμένη `anydb` |
| `--pd <PD>` | Διεύθυνση PD HTTP, προεπιλεγμένη `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Επιβάλλει μη κρυπτογραφημένη μετάδοση και αγνοεί το `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, προεπιλεγμένη `table` |
| `--config <PATH>` | Διαβάζει αρχείο διαμόρφωσης `.nt` |

Η ρητά καθορισμένη `--keyspace-prefix` αποστέλλεται στο anydbd ως παράμετρος εκκίνησης `keyspace` και είναι παράλληλα διαθέσιμη στις υποεντολές `keyspace` / `doctor` για πρόσβαση στο PD API v2.

Η διαδρομή σύνδεσης ευθυγραμμίζεται με το `pg/server`:

1. Το `--tenant` μεταβιβάζεται μέσω της παραμέτρου εκκίνησης `tenant` και της `options=-c tenant=...`.
2. Το `--user role@tenant` παραδίδει απευθείας στον διακομιστή το σύνθετο όνομα ρόλου για ανάλυση.
3. Το TLS SNI χρησιμοποιεί το `--host`· όταν τα πιστοποιητικά υπερκαλύπτουν σύμφωνα με τη σύμβαση `<tenant>.domain`, ο διακομιστής ανακτά τον ενοικιαστή από το αριστερότερο ετικετοειδές τμήμα.

## Αρχείο διαμόρφωσης

Παράδειγμα διαμόρφωσης NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

Το `default_tenant_timeout` λειτουργεί ως εφεδρική τιμή για το `statement_timeout` μόνο όταν στις `tenant create` / `tenant set-timeout` δεν παρέχεται ρητά καμία παράμετρος χρονικού ορίου. Το CLI δεν επιβάλλει κάποιο καθολικό απόλυτο όριο· το τελικό όριο προκύπτει ως η μικρότερη μη μηδενική τιμή μεταξύ των τεσσάρων επιπέδων: ενοικιαστής, βάση δεδομένων, ρόλος και συνεδρία.

## Υποεντολές

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Η `-c` μπορεί να επαναληφθεί. Στη διαδραστική λειτουργία οι εντολές τερματίζονται με `;`, ενώ τα `\q`, `quit` και `exit` αποχωρούν. Τα `RowDescription` και `DataRow` αναλύονται απευθείας από το επίπεδο πρωτοκόλλου· στη μορφή πίνακα συλλέγονται οι γραμμές για υπολογισμό του πλάτους των στηλών, ενώ υποστηρίζονται επίσης οι μορφές CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Η `load` προκαλεί απλώς φόρτωση· αν λείπει, με την προσθήκη της `--auto-create` εκτελεί το `POST /pd/api/v2/keyspaces`. Η `state` επιστρέφει μη μηδενικό κωδικό εξόδου όταν η κατάσταση δεν είναι `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

Η `tenant use` εκτελεί το `SET anydb.tenant` στην τρέχουσα συνεδρία· η αλλαγή δεν διατηρείται μετά τον τερματισμό της διεργασίας. Στις επόμενες εντολές δηλώστε ρητά το `--tenant acme`.

Οι παράμετροι χρονικού ορίου υποστηρίζουν τα επιθήματα `ms`, `s`, `m`, `h` και `d`, παράγοντας `CREATE TENANT ... WITH (...)` ή `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Όταν μια `SET` υπερβαίνει το όριο του τρέχοντος ενοικιαστή ή ορίζει το εντός-ενοικιαστήριο όριο σε `0`, ο διακομιστής επιστρέφει τον `42501`· το CLI τον εμφανίζει αυτούσιο και προτείνει μείωση της τιμής ή επικοινωνία με τον `TenantAdmin`. Η `RESET` αναγκάζει τα κατώτερα επίπεδα να κληρονομήσουν εκ νέου το όριο του ενοικιαστή.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Οι ρόλοι αποθηκεύονται στο `SYS_META_ROLE` (φυσικός πίνακας 14) και απομονώνονται ανά ενοικιαστή· ονόματα ρόλων σε άλλους ενοικιαστές δεν είναι ορατά. Το `--conn-limit` και τα όρια χρονικού ορίου υπάγονται επίσης στα ανώτατα όρια του ενοικιαστή.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Το `verify-sync` εκτελεί σελιδοποίηση keyset με βάση το `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), υπολογίζοντας σε ροή ανά γραμμή ένα ντετερμινιστικό XOF αθροίσμα ελέγχου 256 bit (`ihash`), με χρήση μνήμης O(1). Για κάθε μπλοκ συγκρίνει τον αριθμό γραμμών και το αθροίσμα· η πρώτη διαφορά εκτυπώνει τον αριθμό των επαληθευμένων γραμμών και επιστρέφει μη μηδενικό κωδικό εξόδου. Οι `--sslmode` / `--no-tls` ισχύουν ταυτόχρονα και στις δύο πλευρές.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Εκτελεί ερωτήματα μόνο-ανάγνωσης στις `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` και `pg_billing_usage_daily`. Όταν η παγκόσμια μορφή είναι `table`, το `export` μεταβαίνει αυτόματα σε CSV· είναι δυνατή η εξαγωγή σε JSON με `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Ελέγχει διαδοχικά την έκδοση PD, την κατάσταση του keyspace του API v2, τον αριθμό Region, τη λίστα Store (συμπεριλαμβανομένης της `slow_score`, εφόσον παρέχεται από το PD) και τη σύνδεση ασφαλούς κειμένου στην θύρα του PostgreSQL μαζί με την απόκριση `SSLRequest`. Επιστρέφει μη μηδενικό κωδικό εξόδου σε αποτυχία ανίχνευσης του PD, του TiKV (αριθμός Region ή κατάσταση Store) ή του PostgreSQL, καθώς και σε απουσία keyspace, μη ενεργοποίηση, εκτός σύνδεσης Store, tombstone ή `slow_score` μεγαλύτερο του 1, εκτυπώνοντας παράλληλα πλήρη αποτελέσματα διάγνωσης.

## Σημειώσεις TLS

- `disable`: στέλνει μόνο ασφαλές κείμενο `StartupMessage`.
- `allow`: στέλνει αρχικά ασφαλές κείμενο `StartupMessage`· αν ο διακομιστής το απορρίψει (π.χ. `28000`), επανασυνδέεται και αναβαθμίζει σε TLS μέσω `SSLRequest`. Συμπίπτει με τη συμπεριφορά του libpq.
- `prefer`: στέλνει πρώτα `SSLRequest`· αν ο διακομιστής το δεχτεί, αναβαθμίζει σε TLS· αν το απορρίψει ή αποτύχει η χειραψία, επιστρέφει σε ασφαλές κείμενο.
- `require`: απαιτεί αναβάθμιση σε TLS, χωρίς όμως επαλήθευση πιστοποιητικού (συμβατό με τη σημασιολογία του libpq).
- `verify-ca`: επαληθεύει την αλυσίδα πιστοποιητικών αλλά όχι το όνομα ξενικού υπολογιστή· `verify-full`: επαληθεύει τόσο την αλυσίδα πιστοποιητικών όσο και το όνομα ξενικού υπολογιστή. Το ριζικό πιστοποιητικό προτιμάται από την `SSL_CERT_FILE`· διαφορετικά ελέγχονται διαδοχικά τα συνηθισμένα συστήματα πιστοποιητικών (διαδρομές Debian, RHEL, Alpine κ.ά.) και, τέλος, γίνεται αναγραφή στον κατάλογο `SSL_CERT_DIR`.

## Γνωστά όρια

- Το `repl slot-status` εκτυπώνει το LSN (καθαρής μορφής) του `pg_replication_slots`· η καθυστέρηση άκρου-προς-άκρο του `pgoutput` και το `ResolvedTs` του TiKV απαιτούν απευθείας σύνδεση με το TiKV/CDC σε κατάσταση εκτέλεσης, η οποία δεν δημιουργείται από αυτό το CLI.
- Το `doctor` παρέχει πληροφορίες για το PD, το keyspace, τον συνολικό αριθμό Region, την υγεία των Store (συμπεριλαμβανομένης της `slow_score` που εκθέτει το PD) και την προσβασιμότητα της θύρας PG· η κατανομή Region ανά πίνακα και τα σημεία υπερφόρτωσης απαιτούν επιπλέον διεπαφές στατιστικών του PD.

## Δοκιμές

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Κάλυψη δοκιμών:

- Ανάλυση `clap_args`, προτεραιότητα διαμόρφωσης `serde_nt`, μορφοποίηση στόχων `--sslmode` / `--no-tls` και `role@tenant`.
- Παραγωγή SQL, ανάλυση διάρκειας, μορφοποίηση JSON/CSV και λογική διαχωρισμού αθροισμάτων ελέγχου σε μπλοκ.
- Ελαφρύ mock ανταποκριτή PG Wire που υλοποιείται με listener του `pg/net`: αυθεντικοποίηση με cleartext και SCRAM-SHA-256, `shell -c`, `billing current`, επαλήθευση ακριβούς DDL για `tenant create`, καθώς και διαβίβαση του `42501`.
- Αν το `sslmode=allow` απορριφθεί ως ασφαλές κείμενο με `28000`, επανασυνδέεται και αναβαθμίζει σε TLS· ακόμη και μετά από σφάλμα στο `hash_page`, η σύνδεση παραμένει επαναχρησιμοποιήσιμη.
- Προσομοιόνται τα άκρα PD και PG για να επαληθευτεί ότι το `doctor` επιστρέφει μη μηδενικό κωδικό εξόδου όταν ένα Store είναι εκτός σύνδεσης ή υπερφορτωμένο, όταν απουσιάζει ο αριθμός Region ή όταν απορρίπτεται η υποχρεωτική σύνδεση TLS.
