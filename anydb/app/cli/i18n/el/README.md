# anydb_cli

Το `anydb` είναι η ενιαία γραμμή εντολών (CLI) εισόδου του anydb: λειτουργεί τόσο ως καθαρά Rust διαδραστικό πελατικό πρόγραμμα για το PostgreSQL v3, όσο και ως ολοκληρωμένο εργαλείο διαχείρισης για οργανισμούς, βάσεις δεδομένων, ρόλους, αναπαραγωγή και τιμολόγηση. Το binary ονομάζεται `anydb`, το crate ονομάζεται `anydb_cli`, και αποφεύγεται εν γνώσει η εξάρτηση από το `app/embed`, ώστε να επιτρέπει παράλληλη συναρμολόγηση με τη βυθισμένη μηχανή.

Το στρώμα πρωτοκόλλου επαναχρησιμοποιεί απευθείας τη μορφή πλαισίων και τη μεταφορά TLS από το [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), καθώς και την κωδικοποίηση/αποκωδικοποίηση των πακέτων εκκίνησης, SCRAM-SHA-256, `RowDescription` και `DataRow` από το [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Οι εντολές χώρου κλειδιών και ελέγχου υγείας προσπελάζονται μέσω του PD HTTP API v2, χωρίς να απαιτείται εκκίνηση του runtime του πελάτη TiKV.

## Λειτουργίες

- Υπό το μονοπυρήνιο runtime `hio`, οι συνδέσεις, το TLS και οι αιτήσεις PD HTTP επεξεργάζονται όλες στον τρέχοντα πυρήνα, χωρίς κοινή κατάσταση μεταξύ των νημάτων.
- Το `clap_args` διαχειρίζεται την ανάλυση της γραμμής εντολών και υποστηρίζει αυτόματη παροχή `--version` / `--help`. Κάθε υποεντολή διαθέτει ξεχωριστή σελίδα βοήθειας.
- Το `serde_nt` χρησιμοποιείται για την ανάγνωση ρυθμίσεων NestedText. Η προτεραιότητα είναι σταθερή: γραμμή εντολών > μεταβλητές περιβάλλοντος > αρχείο `.nt` > προεπιλεγμένες τιμές.
- Η πιστοποίηση υποστηρίζει απλό κείμενο, MD5 και SCRAM-SHA-256 (RFC 5802 / 7677).
- Το `--sslmode disable|allow|prefer|require|verify-ca|verify-full` και το `--no-tls` χρησιμοποιούνται για τον έλεγχο της ασφάλειας μεταφοράς. Το `--no-tls` έχει την υψηλότερη προτεραιότητα.
- Τα αποτελέσματα προβάλλονται ενιαία σε μορφή ευθυγραμμισμένου πίνακα, CSV ή JSON. Στη JSON, οι ακέραιοι, τα πραγματικοί αριθμοί και τα booleans διατηρούν τον αρχικό τους τύπο, ενώ όλες οι υπόλοιπες τιμές προβάλλονται ως συμβολοσειρές.
- Όταν ο server επιστρέφει `42501`, η διαδικασία λήγει με μη μηδενικό κωδικό εξόδου και εκτυπώνεται μια εφικτή υποδήλωση HINT.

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
| `--port <PORT>` | Θύρα, προεπιλεγμένη `5432` |
| `--user <USER>` | Ρόλος σύνδεσης. Μπορεί να γραφτεί στη μορφή `role@org` |
| `--password <PASSWORD>` | Κωδικό πρόσβασης. Αν δεν παρέχεται, διαβάζεται το `PGPASSWORD` |
| `--database <DATABASE>` | Βάση δεδομένων προορισμού |
| `--org <ORG>` | Οργανισμός συνεδρίας. Η προτεραιότητά του είναι υψηλότερη από τον οργανισμό στο `role@org` |
| `--keyspace-prefix <PREFIX>` | Πρόθημα χώρου κλειδιών API v2, προεπιλογή `anydb` |
| `--pd <PD>` | Διεύθυνση PD HTTP, προεπιλεγμένη `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Εξαναγκαστική μεταφορά απλού κειμένου, αγνόηση του `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`. Προεπιλογή `table` |
| `--config <PATH>` | Διαβάζει ένα αρχείο διαμόρφωσης `.nt` |

Το ρητώς παρεχόμενο `--keyspace-prefix` μεταδίδεται ως παράμετρος εκκίνησης `keyspace` στον anydbd και χρησιμοποιείται ταυτόχρονα από τις υποεντολές `keyspace` / `doctor` για πρόσβαση στο PD API v2.

Η διαδρομή σύνδεσης είναι συνεπής με το `pg/server`:

1. Το `--org` μεταδίδεται μέσω της παραμέτρου εκκίνησης `org` και του `options=-c org=...`.
2. Το `--user role@org` μεταδίδει το σύνθετο όνομα ρόλου απευθείας στον server για ανάλυση.
3. Το TLS SNI χρησιμοποιεί το `--host`. Όταν το πιστοποιητικό καλύπτει τη σύμβαση `<org>.domain`, ο server εξαγάγει τον org από το αριστερότερο ετικέτα.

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

Το `default_org_timeout` λειτουργεί ως εφεδρική τιμή για το `statement_timeout` μόνο όταν δεν έχει οριστεί ρητώς παράμετρος timeout στις `org create` / `org set-timeout`. Η CLI δεν θέτει παγκόσμιο σκληρό όριο. Ο πρακτικά ισχύων περιορισμός είναι η ελάχιστη μη μηδενική τιμή στα επίπεδα org, βάσης, ρόλου και συνεδρίας.

## Υποεντολές

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

Το `-c` υποστηρίζει επανάληψη. Στη διαδραστική λειτουργία, οι εντολές καταλήγουν με `;` και τα `\q`, `quit` ή `exit` τερματίζουν τη συνεδρία. Τα `RowDescription` και `DataRow` ανάλυονται απευθείας από το στρώμα πρωτοκόλλου. Η λειτουργία πίνακα συγκεντρώνει σειρές για τον υπολογισμό του πλάτους των στηλών. Οι μορφές CSV / JSON υποστηρίζονται επίσης.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

Το `load` εκτελεί εξ ορισμού μόνο τη φόρτωση. Αν ο keyspace δεν υπάρχει, μπορεί να προστεθεί `--auto-create` για εκτέλεση αιτήματος `POST /pd/api/v2/keyspaces`. Όταν η κατάσταση δεν είναι `ENABLED`, το `state` επιστρέφει μη μηδενικό κωδικό εξόδου.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

Το `org use` εκτελεί `SET anydb.org` στην τρέχουσα συνεδρία, αλλά η ρύθμιση δεν διατηρείται μετά τον τερματισμό της διαδικασίας. Οι επόμενες εντολές πρέπει να μεταδίδουν ρητά `--org acme`.

Οι παράμετροι timeout υποστηρίζουν τα επίθημα `ms`, `s`, `m`, `h` και `d`, παράγοντας `CREATE ORG ... WITH (...)` ή `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Όταν το `SET` υπερβαίνει το όριο του τρέχοντος οργανισμού ή όταν το εσωτερικό όριο του οργανισμού ορίζεται σε `0`, ο server επιστρέφει `42501`. Η CLI εμφανίζει το σφάλμα ως έχει και προτείνει να μειωθεί η τιμή ή να επικοινωνηθεί με τον `OrgAdmin`. Το `RESET` επιτρέπει στα υποεπίπεδα να επαναλαμβάνουν το όριο του οργανισμού.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Οι ρόλοι αποθηκεύονται στο `SYS_META_ROLE` (φυσικός πίνακας 14) και απομονώνονται ανά οργανισμό. Ρόλοι με το ίδιο όνομα δεν είναι ορατοί σε άλλους οργανισμούς. Το `--conn-limit` και τα όρια timeout περιορίζονται επίσης από το όριο του οργανισμού.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

Το `verify-sync` εκτελεί σελιδομετρία συνόλου κλειδιών μέσω `ORDER BY <pk>` (δηλαδή `WHERE (pk...) > (last_pk...)`), υπολογίζοντας ρευστά γραμμή προς γραμμή σε O(1) μνήμη ένα καθοριστικό XOF hash 256 bits (`ihash`). Κάθε μπλοκ συγκρίνει τον αριθμό γραμμών και τις τιμές hash. Στη πρώτη ανίχνευση διαφοράς, εμφανίζει τον αριθμό των επαληθευμένων γραμμών και επιστρέφει μη μηδενικό κωδικό εξόδου. Τα `--sslmode` / `--no-tls` εφαρμόζονται ταυτόχρονα και στα δύο άκρα.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Αναγνώσιμες μόνο ερωτήσεις στο `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` και `pg_billing_usage_daily`. Όταν η καθολική μορφή είναι `table`, η εντολή `export` επιστρέφει αυτόματα σε CSV· χρησιμοποιήστε το `--format json` για εξαγωγή σε JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Ελέγχει διαδοχικά την έκδοση του PD, την κατάσταση του χώρου κλειδιών της API v2, τον αριθμό των Region, τη λίστα των Store (αν το PD παρέχει το `slow_score`, το ελέγχει επίσης), καθώς και τη σύνδεση σε καθαρό κείμενο και την απόκριση `SSLRequest` της θύρας PostgreSQL. Όταν ο έλεγχος του PD, του TiKV (αριθμός Region ή κατάσταση Store) ή του PostgreSQL αποτύχει, ή όταν ο χώρος κλειδιών απουσιάζει/είναι απενεργοποιημένος, τα Store είναι εκτός σύνδεσης/έχουν τεθεί σε tombstone ή το `slow_score` υπερβαίνει το 1, το πρόγραμμα επιστρέφει μη μηδενικό κωδικό εξόδου· παρ' όλα αυτά, παράγεται πλήρης διάγνωση.

## Σημειώσεις σχετικά με το TLS

- `disable`: Στέλνει μόνο το `StartupMessage` σε καθαρό κείμενο.
- `allow`: Στέλνει πρώτα το `StartupMessage` σε καθαρό κείμενο· αν ο διακομιστής το απορρίψει (π.χ. επιστρέφοντας `28000`), επανασυνδέεται και αναβαθμίζει τη σύνδεση σε TLS μέσω `SSLRequest`. Συμπεριφέρεται σύμφωνα με τη συμπεριφορά του libpq.
- `prefer`: Στέλνει πρώτα το `SSLRequest`· αν ο διακομιστής το αποδεχτεί, αναβαθμίζει τη σύνδεση σε TLS, ενώ αν το απορρίψει ή η χειραψία αποτύχει, επιστρέφει σε σύνδεση σε καθαρό κείμενο.
- `require`: Απαιτεί αναβάθμιση σε TLS, χωρίς επαλήθευση πιστοποιητικού (σύμφωνα με τη σημασιολογία του libpq).
- `verify-ca`: Επαληθεύει την αλυσίδα πιστοποιητικών, αλλά όχι το όνομα κεντρικού υπολογιστή· `verify-full`: Επαληθεύει τόσο την αλυσίδα πιστοποιητικών όσο και το όνομα κεντρικού υπολογιστή. Διαβάζει πρώτα το πιστοποιητικό ρίζας από το `SSL_CERT_FILE`· αν δεν το εντοπίσει, δοκιμάζει διαδοχικά συνηθισμένα συστημικά πακέτα πιστοποιητικών (Debian, RHEL, Alpine και άλλες διαδρομές) και, τελικά, επιστρέφει στον κατάλογο `SSL_CERT_DIR`.

## Γνωστοί περιορισμοί

- Η έξοδος του `repl slot-status` παρουσιάζει το ακαθάριστο LSN από το `pg_replication_slots`· η καθυστέρηση από άκρο σε άκρο μεταξύ του `pgoutput` και του `ResolvedTs` του TiKV απαιτεί απευθείας σύνδεση με το TiKV/CDC runtime, κάτι που αυτό το CLI δεν πραγματοποιεί.
- Το `doctor` αναφέρει την κατάσταση του PD, του χώρου κλειδιών, του συνολικού αριθμού Region, της υγείας των Store (συμπεριλαμβανομένου του `slow_score` που παρέχει το PD) και της προσβασιμότητας της θύρας PG· η κατανομή Region σε επίπεδο πίνακα και ο εντοπισμός σημείων υπερφόρτωσης απαιτούν πρόσθετες διεπαφές στατιστικών του PD.

## Δοκιμές

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Περιοχή κάλυψης δοκιμών:

- Ανάλυση `clap_args`, προτεραιότητα διαμόρφωσης `serde_nt`, `--sslmode` / `--no-tls` και μορφή στόχου `role@org`.
- Δημιουργία SQL, ανάλυση διάρκειας, μορφοποίηση JSON/CSV και λογική διαχωρισμού σε θραύσματα με hash.
- Ελαφρύς προσομοιωτής ανταποκρίσεων PG Wire βασισμένος στον ανιχνευτή `pg/net`: υποστηρίζει έλεγχο ταυτότητας σε καθαρό κείμενο και SCRAM-SHA-256, το `shell -c`, την άμεση διαβίβαση DDL για τα `billing current` και `org create`, καθώς και την άμεση διαβίβαση του `42501`.
- Η `sslmode=allow` επανασυνδέεται και αναβαθμίζει τη σύνδεση σε TLS όταν μια σύνδεση σε καθαρό κείμενο απορριφθεί λόγω σφάλματος `28000`· ακόμη και αν προκύψει σφάλμα `hash_page`, η σύνδεση παραμένει επαναχρησιμοποιήσιμη.
- Προσομοιώνει τα σημεία σύνδεσης PD και PG για να επαληθεύσει αν το `doctor` επιστρέφει μη μηδενικό κωδικό εξόδου όταν τα Store είναι εκτός σύνδεσης ή υπερφορτωμένα, όταν απουσιάζει ο αριθμός των Region ή όταν απαιτούμενο TLS απορρίπτεται.
