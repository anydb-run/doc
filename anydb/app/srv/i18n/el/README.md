# anydbd

Το `anydbd` είναι το daemon υπηρεσίας του anydb: δένει τον listener PostgreSQL σε `N` εργάσιμους πυρήνες, ενώ ένας ανεξάρτητος πυρήνας Infra αναλαμβάνει το catalog CDC, το GC και τη χρέωση, παρέχοντας ταυτόχρονα το management endpoint Prometheus.

Απευθύνεται σε σενάρια που απαιτούν εκτέλεση πολυενοικιαζόμενης υπηρεσίας συμβατής με PostgreSQL σε έναν υπολογιστή ή μέσα σε container. Κάθε εργάσιμος πυρήνας δένει τον δικό του listener `SO_REUSEPORT`, χωρίς κεντρικό προγραμματισμό· κάθε συνεδρία ανήκει αποκλειστικά σε έναν πυρήνα.

Η εκκίνηση πραγματικού cluster ακολουθεί το `server::run_topology`: το `anydb::run_topology` δημιουργεί τοπολογία δέσμευσης `N + 1` (πυρήνας Infra + εργάσιμοι πυρήνες), όπου κάθε εργάσιμος πυρήνας δένει τον δικό του listener και ο πρώτος εργάσιμος πυρήνας αναλαμβάνει ταυτόχρονα το management endpoint. Η διαμόρφωση `--mock` παραμένει στο μονοthreaded `serve`, ώστε να οδηγείται απευθείας για προσδιοριστικές δοκιμές.

Όταν ενεργοποιούνται ταυτόχρονα χαρακτηριστικά πολλαπλών μηχανών, ο ίδιος εργάσιμος πυρήνας, εκτός από τον listener PostgreSQL, δένει επίσης τις προεπιλεγμένες θύρες για τις υπόλοιπες μηχανές σύμφωνα με τα περιγραφείσα `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), με όλα τα πρωτόκολλα να μοιράζονται τον ίδιο event loop `hio`. Η επεξεργασία πρωτοκόλλων για μη-PostgreSQL μηχανές αναλαμβάνεται μεταγενέστερα από τα αντίστοιχα service crates· η τρέχουσα σύνθεση είναι υπεύθυνη για την ακρόαση, τον αριθμό εργάσιμων πυρήνων και την ευγενή διακοπή.

Το χαρακτηριστικό `pg` ενεργοποιεί ταυτόχρονα τη Wire υπηρεσία και το management endpoint· όταν ενεργοποιούνται μόνο τα `mariadb`, `oracle` ή `valkey`, το `serve` δένει αποκλειστικά την προεπιλεγμένη θύρα της αντίστοιχης μηχανής και το management endpoint δεν είναι διαθέσιμο. Κάθε μονοχαρακτηριστικό μεταγλωττίζεται ανεξάρτητα, χωρίς να προσελκύει άσχετες στοίβες πρωτοκόλλων.

## Προσαρμοσμένα πρόσθετα

Το `ServerApp` φορτώνει προεπιλεγμένα όλες τις ενσωματωμένες επεκτάσεις που ενεργοποιούνται από τα τρέχοντα χαρακτηριστικά και επιτρέπει την επιπλέον φόρτωση προσαρμοσμένων επεκτάσεων. Τα stateless πρόσθετα εγκαθίστανται αυτόματα κατά την εκκίνηση μέσω του `with_auto_plugin`, ενώ το `with_plugin` απλώς καταχωρίζει την επέκταση και περιμένει το `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Παράδειγμα προσαρμοσμένου πρόσθετου")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Για πρόσθετα που διατηρούν κατάσταση εντός πυρήνα, όπως `Rc` ή `Cell`, χρησιμοποιούνται τα `with_plugin_factory` ή `with_auto_plugin_factory`. Το closure του εργοστασίου μεταφέρεται μεταξύ πυρήνων, το ίδιο το παράδειγμα του πρόσθετου δεν απαιτεί `Send` και ανακατασκευάζεται από κάθε εργάσιμο πυρήνα:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Το πλήρες παράδειγμα βρίσκεται στο `examples/custom_plugin.rs`.

Οι μη απαιτούμενες ενσωματωμένες επεκτάσεις μπορούν να αφαιρεθούν στο `Cargo.toml`, διατηρώντας ταυτόχρονα τα απαιτούμενα χαρακτηριστικά μηχανής:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Μεταγλωττίζονται μόνο όσες από τις `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` και `hstore` έχουν ενεργοποιηθεί· οι μη ενεργοποιημένες επεκτάσεις και οι εξαρτήσεις τους δεν περιλαμβάνονται στο εκτελέσιμο.

## Κατασκευή και εκτέλεση

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

Το `--mock` χρησιμοποιεί προσδιοριστικό cluster εντός διεργασίας, κατάλληλο για ανάπτυξη και δοκιμές ενοποίησης. Χωρίς αυτή την παράμετρο, διαβάζεται το `--pd-endpoint-li`, μέσω του οποίου το PD αναλύει το keyspace, ανακαλύπτει τα store και δημιουργεί έναν πραγματικό πελάτη TiKV.

Η διακοπή της διεργασίας γίνεται με `SIGTERM` ή `SIGINT`: η υπηρεσία σταματά να δέχεται νέες συνδέσεις και οι ανενεργές συνδέσεις κλείνουν αφού λάβουν `FATAL 57P01`· οι ενεργές συνεδρίες περιμένουν έως το `--shutdown-grace-ms` και, σε λήξη προθεσμίας, ανατρέπονται μέσω token διακοπής και απελευθερώνονται.

Οι τιμές `anydb_conn{state="active"|"idle"}` στο `/metrics` προέρχονται από κάθε `ServerStat` και αντικατοπτρίζουν τον τρέχοντα αριθμό συνεδριών και παρκαρισμένων συνδέσεων, όχι τον αριθμό εκτελέσεων δηλωμάτων.

## Γραμμή εντολών

- `--config <PATH>`: Διαβάζει το αρχείο διαμόρφωσης `.nt`.
- `--keyspace <NAME>`: Όνομα keyspace για το API v2, με προεπιλογή `anydb`.
- `--keyspace-id <24-BIT>`: Ρητή αναγνωριστική τιμή keyspace.
- `--auto-create-keyspace <true|false>`: Δημιουργεί το keyspace μέσω του PD API v2 αν δεν υπάρχει, με προεπιλογή ενεργοποιημένο· ρητή τιμή `false` αντικαθιστά την προεπιλογή.
- `--worker-core-cnt <N>`: Αριθμός εργάσιμων πυρήνων SQL· υπάρχει επιπλέον 1 πυρήνας Infra.
- `--pin-cpu-li <0,2,4>`: Ρητή λίστα δέσμευσης CPU.
- `--default-tenant-timeout <MS>`: Πρότυπο χρονικού ορίου για τη δημιουργία `CREATE TENANT`· η προεπιλογή `0` σημαίνει χωρίς όριο.
- `--tls-mode <disabled|allow|require>`: Λειτουργία ασφάλειας μεταφοράς· ρητό `disabled` δεν αναγράφεται ως `allow` από ζεύγος πιστοποιητικών.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: Πιστοποιητικό και ιδιωτικό κλειδί διακομιστή.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: Διευθύνσεις ακρόασης άκρυφης και ανεξάρτητης TLS· και οι δύο εφαρμόζονται ταυτόχρονα.
- `--admin-listen <ADDR>`: Διεύθυνση management endpoint, με προεπιλογή `127.0.0.1:9187`.
- `--pg-port <PORT>`: Θύρα στο όνομα τοπικού socket.
- `--uds-dir <DIR>`: Κατάλογος τοπικών socket· αν οριστεί, προστίθεται ακρόαση για `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: Περίοδος χάριτος διακοπής, με προεπιλογή `30000`.
- `--grpc-compression <none|gzip>` καθώς και `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: Συμπίεση gRPC του TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: Κρυφή μνήμη AutoID.
- `--pd-endpoint-li <A,B>`: Διευθύνσεις PD διαχωρισμένες με κόμμα.
- `--mock`: Χρήση προσδιοριστικού cluster εντός διεργασίας.

Η προτεραιότητα είναι σταθερά: γραμμή εντολών > αρχείο `.nt` > ενσωματωμένη προεπιλογή.

## Αρχείο διαμόρφωσης

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

Τόσο το `autoid.max_entries` όσο και το `autoid.max_entry` είναι διαθέσιμα και τα δύο είναι ισοδύναμα.

Το `default_tenant_timeout` επηρεάζει μόνο το πρότυπο φάσης δημιουργίας όταν το `CREATE TENANT` δεν καθορίζει ρητά όριο, και δεν αποτελεί αυστηρό ανώτατο όριο κατά την εκτέλεση.

## Διαχειριστικό API

- `GET /healthz`: Έλεγχος ετοιμότητας, επιστρέφει `ok`.
- `GET /livez`: Έλεγχος λειτουργικότητας, επιστρέφει `ok`.
- `GET /metrics`: Κείμενο Prometheus που περιλαμβάνει τον αριθμό συνδέσεων, την καθυστέρηση TSO, το `slow_score` του TiKV, την καθυστέρηση CDC, την ενημέρωση χρεώσεων, την υποχώρηση paging/bucket, την ανάλυση κλειδώσεων, τις επαναπροκλήσεις Region και την καθυστέρηση αντιγραφής. Ο αριθμός συνδέσεων και οι μετρήσεις αιτημάτων προέρχονται από πραγματικούς μετρητές των πυρήνων εργασίας και αλλάζουν αμέσως μετά την ερώτηση.

Κάθε σύνδεση στο διαχειριστικό API επεξεργάζεται σε ξεχωριστή εργασία· τα κεφαλαία ανάγνωσης έχουν χρόνο λήξης, ο αριθμός ταυτόχρονων συνδέσεων είναι περιορισμένος, και οι αργοί πελάτες δεν μπλοκάρουν τα `/metrics`, `/healthz` ή `/livez`.

## Δίκτυο και πυρήνας

Ο ακροατής ενεργοποιεί τα `SO_REUSEPORT` και `TCP_DEFER_ACCEPT` και ρυθμίζει keep-alive για τις συνδέσεις, καθώς και `TCP_USER_TIMEOUT` με την καλύτερη δυνατή προσπάθεια. Βασίζεται αποκλειστικά στην αυτόματη βελτιστοποίηση των sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, χωρίς να περιορίζει το `SO_RCVBUF`, ώστε να αποφεύγεται η απενεργοποίηση της αυτόματης ρύθμισης του παραθύρου λήψης.
