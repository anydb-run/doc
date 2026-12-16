# anydb_cli

`anydb` είναι το ενοποιημένο σημείο εισόδου γραμμής εντολών για το anydb: αποτελεί τόσο έναν αμιγώς Rust διαδραστικό πελάτη για PostgreSQL v3 όσο και ένα ολοκληρωμένο εργαλείο διαχείρισης για οργανισμούς, βάσεις δεδομένων, ρόλους, αναπαραγωγή και χρεώσεις. Το εκτελέσιμο αρχείο ονομάζεται `anydb`, το crate ονομάζεται `anydb_cli` και αποφεύγει σκόπιμα να εξαρτάται από το `app/embed`, ώστε να μπορεί να κατασκευάζεται παράλληλα με τον ενσωματωμένο μηχανισμό.

Το επίπεδο πρωτοκόλλου επαναχρησιμοποιεί απευθείας τη συσκευασία και τη μεταφορά TLS από το [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), καθώς και τα πακέτα εκκίνησης, το SCRAM-SHA-256, τη κωδικοποίηση/αποκωδικοποίηση των `RowDescription` και `DataRow` από το [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Οι εντολές διαχείρισης χώρου κλειδιών και ελέγχου υγείας προσπελαύνονται μέσω του PD HTTP API v2 και δεν απαιτούν την εκκίνηση του χρόνου εκτέλεσης του πελάτη TiKV.

## Χαρακτηριστικά

- Σε ένα περιβάλλον εκτέλεσης `hio` με έναν πυρήνα, οι συνδέσεις, το TLS και τα αιτήματα PD HTTP διαχειρίζονται όλα στον τρέχοντα πυρήνα, χωρίς κοινή κατάσταση μεταξύ νημάτων.
- Το `clap_args` αναλαμβάνει την ανάλυση της γραμμής εντολών και υποστηρίζει αυτόματα τα `--version` / `--help`· κάθε υποεντολή διαθέτει τη δική της ειδική σελίδα βοήθειας.
- Το `serde_nt` διαβάζει τη διαμόρφωση NestedText· η προτεραιότητα καθορίζεται σταθερά ως εξής: γραμμή εντολών > μεταβλητές περιβάλλοντος > `.nt` > προεπιλεγμένες τιμές.
- Η αυθεντικοποίηση υποστηρίζει καθαρό κείμενο, MD5 και SCRAM-SHA-256 (RFC 5802 / 7677).
- Οι επιλογές `--sslmode disable|allow|prefer|require|verify-ca|verify-full` και `--no-tls` ελέγχουν την ασφάλεια της μεταφοράς· η `--no-tls` έχει την υψηλότερη προτεραιότητα.
- Τα αποτελέσματα παρουσιάζονται ομοιόμορφα ως ευθυγραμμισμένοι πίνακες, CSV ή JSON· στο JSON, οι ακέραιοι, οι αριθμοί κινητής υποδιαστολής και τα λογικά στοιχεία διατηρούν τα εγγενή τους είδη, ενώ όλες οι υπόλοιπες τιμές εκδίδονται ως συμβολοσειρές.
- Όταν ο διακομιστής επιστρέφει τον κωδικό `42501`, η διεργασία τερματίζεται με μη μηδενικό κωδικό και εκτυπώνει ένα πρακτικό HINT.

## Κατασκευή και εκτέλεση

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Μπορείτε επίσης να το εκτελέσετε απευθείας:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Παγκόσμιες επιλογές

| Επιλογή | Περιγραφή |
| --- | --- |
| `--host <HOST>` | Διεύθυνση PostgreSQL / anydbd, προεπιλεγμένη `127.0.0.1` |
| `--port <PORT>` | Θύρα, προεπιλεγμένη `5432` |
| `--user <USER>` | Ρόλος σύνδεσης, ο οποίος μπορεί να γραφεί ως `role@org` |
| `--password <PASSWORD>` | Κωδικός πρόσβασης· αν δεν παρέχεται, διαβάζει την `PGPASSWORD` |
| `--database <DATABASE>` | Βάση δεδομένων προορισμού |
| `--org <ORG>` | Οργανισμός συνεδρίας· υπερισχύει του οργανισμού στο `role@org` |
| `--keyspace-prefix <PREFIX>` | Προθήκη χώρου κλειδιών για το API v2, προεπιλεγμένη `anydb` |
| `--pd <PD>` | Διεύθυνση PD HTTP, προεπιλεγμένη `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Επιβάλλει καθαρό κείμενο, αγνοώντας την `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; προεπιλογή `table` |
| `--config <PATH>` | Διαβάζει ένα αρχείο διαμόρφωσης `.nt` |

Ένα ρητά παρεχόμενο `--keyspace-prefix` αποστέλλεται στο anydbd ως η αρχική παράμετρος `keyspace` και χρησιμοποιείται παράλληλα από τις υποεντολές `keyspace` / `doctor` για πρόσβαση στο PD API v2.

Η δρομολόγηση σύνδεσης είναι ευθυγραμμισμένη με το `pg/server`:

1. `--org` μεταβιβάζεται μέσω της αρχικής παραμέτρου `org` και `options=-c org=...`.
2. `--user role@org` μεταβιβάζει απευθείας το σύνθετο όνομα ρόλου στον διακομιστή για ανάλυση.
3. Το TLS SNI χρησιμοποιεί το `--host`· όταν ένα πιστοποιητικό υπερισχύει της συμβατικής μορφής `<org>.domain`, ο διακομιστής αναλύει το org από την αριστερότερη ετικέτα.

## Αρχεία διαμόρφωσης

Παράδειγμα διαμόρφωσης NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

Το `default_org_timeout` χρησιμεύει ως εφεδρική τιμή για το `statement_timeout` μόνο όταν δεν έχουν καθοριστεί ρητά παράμετροι χρονικού ορίου στις εντολές `org create` / `org set-timeout`. Το CLI δεν επιβάλλει καθολικό απόλυτο όριο· το ενεργό όριο είναι η μικρότερη μη μηδενική τιμή μεταξύ των επιπέδων org, βάσης δεδομένων, ρόλου και συνεδρίας.

## Υποεντολές

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Η επιλογή `-c` μπορεί να επαναληφθεί. Στη διαδραστική λειτουργία, οι δηλώσεις τερματίζονται με `;`, ενώ τα `\q`, `quit` ή `exit` τερματίζουν τη συνεδρία. Τα `RowDescription` και `DataRow` αναλύονται απευθείας από το επίπεδο πρωτοκόλλου· η λειτουργία πίνακα συλλέγει τις γραμμές για τον υπολογισμό των πλατών των στηλών· υποστηρίζονται επίσης οι μορφές CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Η εντολή `load` εκτελεί από προεπιλογή μόνο φόρτωση· αν το keyspace απουσιάζει, προσθέστε το `--auto-create` για να εκδοθεί ένα αίτημα `POST /pd/api/v2/keyspaces`. Η εντολή `state` επιστρέφει μη μηδενικό κωδικό εξόδου όταν η κατάσταση δεν είναι `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Η εντολή `org use` εκτελεί το `SET anydb.org` στη τρέχουσα συνεδρία και δεν παραμένει μετά την έξοδο της διαδικασίας· οι επόμενες εντολές θα πρέπει να μεταβιβάζουν ρητά το `--org acme`.

Οι παράμετροι χρονικού ορίου υποστηρίζουν τα επιθήματα `ms`, `s`, `m`, `h` και `d`, δημιουργώντας `CREATE ORG ... WITH (...)` ή `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Όταν η εντολή `SET` υπερβαίνει το τρέχον όριο του οργανισμού ή ορίζει το ενδο-οργανωτικό όριο σε `0`, ο διακομιστής επιστρέφει `42501`· η CLI το εμφανίζει ως έχει και προτείνει τη μείωση της τιμής ή την επικοινωνία με τον `OrgAdmin`. Η εντολή `RESET` οδηγεί το υποεπίπεδο να επανέκλει το όριο του οργανισμού.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Οι ρόλοι αποθηκεύονται στον `SYS_META_ROLE` (φυσικός πίνακας 14) και απομονώνονται ανά οργανισμό· ένας ρόλος με το ίδιο όνομα είναι αόρατος στους άλλους οργανισμούς. Το `--conn-limit` και τα όρια χρονικού ορίου περιορίζονται εξίσου από το ανώτατο όριο του οργανισμού.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Η εντολή `verify-sync` εκτελεί σελιδοποίηση συνόλου κλειδιών μέσω `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), υπολογίζοντας καθοριστικό ρεύμα αθροίσματος ελέγχου XOF 256 bit (`ihash`) γραμμή προς γραμμή σε πραγματικό χρόνο, με μνήμη O(1). Κάθε μπλοκ συγκρίνει τον αριθμό γραμμών και το αθροίσμα ελέγχου· στην πρώτη αναντιστοιχία εμφανίζει τον αριθμό των επαληθευμένων γραμμών και επιστρέφει μηδενικό κωδικό εξόδου. Οι επιλογές `--sslmode` / `--no-tls` εφαρμόζονται ταυτόχρονα και στα δύο άκρα.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Ερωτήσεις μόνον αναγνώσεως στους πίνακες `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` και `pg_billing_usage_daily`. Η επιλογή `export` επιστρέφει αυτόματα σε CSV όταν η καθολική μορφή είναι `table`· χρησιμοποιήστε το `--format json` για εξαγωγή σε JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Ελέγχει διαδοχικά την έκδοση του PD, την κατάσταση του keyspace του API v2, τον αριθμό των Region, τη λίστα Store (συμπεριλαμβανομένου του `slow_score` εφόσον παρέχεται από το PD) και τη συνδεσιμότητα σε καθαρό κείμενο καθώς και την απόκριση `SSLRequest` στη θύρα PostgreSQL. Επιστρέφεται μη μηδενικός κωδικός εξόδου όταν αποτυγχάνουν οι έλεγχοι PD, TiKV (αριθμός Region ή κατάσταση Store) ή PostgreSQL, ή όταν λείπει ή είναι απενεργοποιημένο ένα keyspace, ένα Store είναι εκτός σύνδεσης ή tombstoned, ή το `slow_score` υπερβαίνει το 1· η πλήρης διαγνωστική έξοδος παράγεται παρ' όλα αυτά.

## Σημειώσεις TLS

- `disable`: Στέλνει μόνο ένα `StartupMessage` σε καθαρό κείμενο.
- `allow`: Στέλνει πρώτα ένα `StartupMessage` σε καθαρό κείμενο· αν ο διακομιστής το απορρίψει (π.χ. `28000`), επανασυνδέεται και αναβαθμίζεται σε TLS μέσω `SSLRequest`. Συμβατό με το libpq.
- `prefer`: Στέλνει πρώτα το `SSLRequest`· αναβαθμίζεται σε TLS αν ο διακομιστής το αποδεχτεί, ενώ επιστρέφει σε καθαρό κείμενο αν απορριφθεί ή αποτύχει η διαπραγμάτευση.
- `require`: Η αναβάθμιση σε TLS είναι υποχρεωτική, αλλά το πιστοποιητικό δεν επαληθεύεται (σύμφωνα με τη σημασιολογία του libpq).
- `verify-ca`: Επαληθεύει την αλυσίδα πιστοποιητικών αλλά όχι το όνομα κεντρικού υπολογιστή· `verify-full`: επαληθεύει τόσο την αλυσίδα όσο και το όνομα κεντρικού υπολογιστή. Το πιστοποιητικό ρίζας διαβάζεται πρώτα από το `SSL_CERT_FILE`· διαφορετικά, ελέγχονται διαδοχικά τα συνηθισμένα συστήματα πιστοποιητικών (Debian, RHEL, Alpine και άλλες διαδρομές), με τελική εναλλακτική λύση τον κατάλογο `SSL_CERT_DIR`.

## Γνωστοί περιορισμοί

- `repl slot-status` εμφανίζει το ακατέργαστο LSN από το `pg_replication_slots`· η καθυστέρηση από άκρο έως άκρο για το `pgoutput` και το TiKV `ResolvedTs` απαιτεί άμεση σύνδεση με το TiKV/CDC runtime, την οποία αυτό το CLI δεν δημιουργεί.
- `doctor` αναφέρει PD, keyspace, συνολικό αριθμό Region, κατάσταση Store (συμπεριλαμβανομένου του `slow_score` που εκτίθεται από το PD) και προσβασιμότητα θύρας PG· η κατανομή Region ανά πίνακα και ο εντοπισμός hotspot απαιτούν πρόσθετες διεπαφές στατιστικών στοιχείων του PD.

## Δοκιμές

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Κάλυψη δοκιμών:

- Ανάλυση `clap_args`, προτεραιότητα διαμόρφωσης `serde_nt`, `--sslmode` / `--no-tls` και μορφοποίηση στόχου `role@org`.
- Δημιουργία SQL, ανάλυση διάρκειας, μορφοποίηση JSON/CSV και λογική κατακερματισμού hash.
- Ένας ελαφρύς εικονικός ανταποκριτής PG Wire βασισμένος σε ακροατή `pg/net`: αυθεντικοποίηση cleartext και SCRAM-SHA-256, `shell -c`, `billing current`, επικύρωση DDL pass-through για `org create` και pass-through `42501`.
- `sslmode=allow` επανασυνδέεται και αναβαθμίζεται σε TLS αφού το καθαρό κείμενο απορριφθεί με `28000`· η σύνδεση παραμένει επαναχρησιμοποιήσιμη μετά από σφάλμα `hash_page`.
- Παρομοιάζει τα σημεία τερματισμού PD και PG για να επαληθεύσει ότι το `doctor` επιστρέφει κωδικό εξόδου διαφορετικό από το μηδέν όταν ένα Store είναι εκτός σύνδεσης ή υπερφορτωμένο, όταν απουσιάζει ο αριθμός των περιοχών ή όταν απορρίπτεται το απαιτούμενο TLS.
