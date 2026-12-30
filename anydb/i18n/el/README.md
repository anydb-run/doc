<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Κάντε κλικ για δοκιμή της διανεμομένης βάσης δεδομένων AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

Στην εποχή του τεχνητού νου, οι κύριοι χρήστες των βάσεων δεδομένων μετατρέπονται από ανθρώπους σε αυτόνομους πράκτορες.

Μία συνομιλία, ένα έργο, μία δημιουργία εφαρμογής — οι βάσεις δεδομένων δημιουργούνται από οπουδήποτε, ανά πάσα στιγμή, με συνεχή αύξηση.

Αυτό το νέο πρότυπο απεριόριστων βάσεων δεδομένων διαπερνά άμεσα τις παραδοσιακές αρχιτεκτονικές:

- Απέραντος όγκος μικρο-βάσεων δεδομένων που ξεπερνούν τα όρια:

  Οι παραδοσιακές βάσεις δεδομένων διαχωρίζουν διεργασίες, κοινόχρηστη μνήμη και pool συνδέσεων ανά παράδειγμα, καταναλώνοντας τεράστιες ποσότητες μνήμης ακόμα και όταν παραμένουν αδρανή.

  Μπροστά σε άπειρα μικρο-αποθετήρια δεδομένων που δημιουργούνται σε οποιαδήποτε στιγμή και μένουν σε μακροχρόνια ύπνο, ο υλικός εξοπλισμός στέκεται αβοήθητος.

- Υψηλή πολυπλοκότητα λειτουργίας και συντήρησης:

  Καθώς το κόστος ανάπτυξης συνεχώς μειώνεται, η δημιουργία ιστοτόπου «με μία φράση» γίνεται κανόνας.

  Η δημιουργία περιβάλλοντος και η ρύθμιση κλειδιών για τους πράκτορες γίνεται νέο κόστος συντήρησης.

  Βάσεις δεδομένων, αποθήκευση αντικειμένων, τοπομετόνυμα, πιστοποιητικά, ηλεκτρονικά μηνύματα, προγραμματισμένες εργασίες, και άλλα πολλά.

  Πολλαπλά συστήματα λειτουργούν ανεξάρτητα, με υψηλό κόστος συντήρησης.

- Περιορισμένη κλιμάκωση:

  Λύσεις όπως το [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/) βασίζονται σε SQLite και αποθήκευση αντικειμένων. Αν και ξεκινούν ελαφριά, το όριο χωρητικότητας ανά βάση είναι μόλις 10 GB και οι εγγραφές περιορίζονται από μονόσημο σημείο και σειριακή επεξεργασία.

  Μόλις μία απλή εφαρμογή που δημιουργήθηκε κατά βούληση δει ξαφνική έκρηξη του traffic και των δεδομένων, θα κτυπήσει γρήγορα τα οροφήματα χωρητικότητας και ροής της αρχιτεκτονικής.

Νέα εποχή απαιτεί νέα αρχιτεκτονική.

Το AnyDB δημιουργήθηκε για ακριβώς αυτόν τον σκοπό: χτίστηκε από την αρχή σε Rust και αποτελεί ενοποιημένο full-stack platform, σχεδιασμένο ειδικά για την εποχή της τεχνητής νοημοσύνης, με υποστήριξη άπειρων αποθετηρίων δεδομένων.

AnyDB = αποθήκευση αντικειμένων + βάση δεδομένων + runtime serverless functions + προγραμματισμένες εργασίες + διακομιστής email + αυτόματη απόκτηση πιστοποιητικών + ανάλυση τοπομετονοματών + …

## Πλεονεκτήματα αρχιτεκτονικής

### Υποστήριξη άπειρων αποθετηρίων δεδομένων και άπειρων πινάκων

Στα παραδοσιακά RDBMS, κάθε δημιουργία νέου αποθετηρίου δεδομένων ή πίνακα απαιτεί νέο κατάλογο και πολλαπλά φυσικά αρχεία στο filesystem, αντιγραφή καταλόγων συστήματος, και κατανομή πολλαπλών MB δίσκου μαζί με σημαντική ποσότητα μνήμης και file handles. Η δημιουργία δεκαριχιλιάδων τέτοιων αντικειμένων παραλύει τον κόμβο.

Στο AnyDB, κάθε οργάνωση, αποθετήριο δεδομένων και πίνακας αποτελεί απλώς ένα ελαφρύ αριθμητικό prefix σε ενοποιημένο χώρο κλειδιών — δεν δημιουργούνται φυσικά αρχεία, ούτε αποδίδονται ξεχωριστές διεργασίες ή σταθερές δεξαμενές μνήμης.

Η δημιουργία κενής οργάνωσης ή κενού αποθετηρίου δεδομένων προσθέτει ~1 KB μεταδεδομένων στον δίσκο· η δημιουργία κενού πίνακα προσθέτει μόνο μερικά εκατοντάδες bytes μεταδεδομένων.

Τα δεδομένα και τα μεταδεδομένα φορτώνονται on-demand και αποβάλλονται αυτόματα όταν είναι σε idle: ακόμα και όταν στον cluster υπάρχουν εκατομμύρια αποθετήρια δεδομένων και πίνακες που δημιουργήθηκαν από agents και μένουν σε μακροχρόνια ύπνο, το κόστος μνήμης σε idle είναι σχεδόν μηδενικό, ενώ η απόκριση σε request είναι άμεση.

### Ένα ενιαίο θεμέλιο καλύπτει ολόκληρο το stack, μειώνοντας το κόστος λειτουργίας

Ένα image φέρει ενιαία όλες τις ικανότητες που απαιτούνται για πλήρες website backend, ενεργοποιήσιμες on-demand:

- Κατανεμημένη σχεσιακή βάση δεδομένων (PostgreSQL-compatible, με built-in vector search και full-text search)
- Ανάγνωση και εγγραφή ζευγών κλειδιού-τιμής στο Valkey, σενάρια Lua και αναγνώσιμα αντίγραφα (ενεργοποίηση κατά απαίτηση)
- Αποθήκευση αντικειμένων συμβατή με S3
- Χώρος εκτέλεσης λειτουργιών χωρίς διακομιστή
- Κατανεμημένα scheduled jobs
- Διακομιστής αλληλογραφίας
- Αυτοματοποιημένη απόκτηση SSL certificates
- Αρχειοθετημένη ανάλυση ονομάτων τομέα

Δεν απαιτείται επανειλημμένη διαμόρφωση κλειδιών μεταξύ δεκάδων εξωτερικών cloud υπηρεσιών. Γύρω από κάθε οργανισμό μπορούν να ρυθμίζονται ενιαία οι εξουσιοδοτήσεις, τα όρια και η ανάκτηση πόρων με ένα μόνο κλικ.

Η ενσωμάτωση της serverless function runtime, του DB engine και της object storage σε μία διεργασία εξαλείφει απευθείας το overhead επικοινωνίας μεταξύ services και επιτυγχάνει αξιοσημείωτη βελτίωση απόδοσης:

- Αποφυγή multi-hop network και gateway overhead:

  Στα παραδοσιακά cloud architectures, ένα serverless function που αποτυπώνει DB queries διασχίζει network, TLS handshake και connection pool proxy (συνήθως 1–5 ms στον ίδιο rack, 10–30 ms σε διαφορετική ζώνη ή μέσω HTTP gateway)· η read/write σε cloud object storage από function ή DB απαιτεί HTTPS, signed authentication και gateway forwarding (10–50 ms ανά request, long-tail έως 50–150 ms).

  Αρκεί ένα business request να περιλαμβάνει λίγες DB queries και 1–2 file read/write, και μόνο το cross-service network RTT καταναλώνει δεκάδες έως εκατοντάδες ms.

- In-process direct connection, σημαντική end-to-end επιτάχυνση:

  Το AnyDB ενσωματώνει την built-in `workerd` function runtime, το DB engine και την object storage σε μία διεργασία, μοιράζοντας τον ίδιο `hio` event loop· η πρόσβαση των functions στο DB, στην object storage και στους event triggers του κόμβου περνά απευθείας από in-process channels, χωρίς HTTP, χωρίς extra encryption handshake και χωρίς εξωτερική gateway forwarding.

  In-node, ένα single DB query και object read/write μειώνεται στο επίπεδο 0,1–0,5 ms (cross-node μέσω QUIC στο internal network, 0,5–2 ms).

  Σύγκριση με παραδοσιακή multi-service architecture: το latency ανά storage/DB communication μειώνεται 10–50 φορές· για τυπικά interfaces και agent tasks με διαδοχικές DB queries, file read/write και callback triggers, η end-to-end response speed βελτιώνεται συνήθως 5–20 φορές, και το long-tail latency σε υψηλό concurrency στενεί σημαντικά.

### Σημαντική μείωση του κόστους αποθήκευσης

- Object storage: erasure coding με transparent multi-level compression

  Σύγκριση με παραδοσιακό 3× replication που απαιτεί 3× δίσκο, το erasure coding χρειάζεται μόνο 1,5× (μικροί cluster: `2+1`, `4+2`) ή 1,25× (μεγάλοι cluster: `8+2`, `16+4`), εξοικονομώντας 50%–58%+ χώρου μόνο από τη redundancy.

  Με additional pure Rust `mzstd` και LZ4 multi-level transparent compression, σε logs, JSON και text-type objects εξοικονομείται επιπλέον 50%–75% (αποδοσμένα compressed AV και images auto-skip, χωρίς waste compute).

- Σχεσιακή βάση δεδομένων: σημαντική μείωση κόστους σε σύγκριση με παραδοσιακό PostgreSQL 3× replication

  Το παραδοσιακό HA PostgreSQL χρησιμοποιεί συνήθως topology 1 primary + 2 replicas (3× replication), όπου table data, indexes και logs αποθηκεύονται σε 3 αντίγραφα.

  Επιπλέον, το PostgreSQL προκαλεί single-value compression (TOAST, με `pglz` ή `lz4`) μόνο για fields > 2 KB· σε τυπικά business tables, τα small rows, τα short text και τα index pages δεν compress ουσιαστικά.

  Το AnyDB compress τους πίνακες και τα indexes ως data blocks με multi-level compression (hot tier: LZ4, warm/cold tier: `mzstd` με shared dictionaries), και στην erasure coding (1,5× ή 1,25×) για storage· το background merge χρειάζεται μόνο μία φορά.

  Συνδυασμός compression ratio + erasure coding: ακόμα και όταν τα business data είναι κυρίως large text (όπου το PostgreSQL έχει ήδη trigger TOAST compression), το συνολικό disk usage συνήθως είναι 1/3–1/5 του παραδοσιακού 3× replication· για typical small rows και multi-indexes, το disk usage φτάνει τα 1/5–1/10.

### Υπέρβαση των ορίων μιας βάσης δεδομένων και ομαλή οριζόντια κλιμάκωση

- Εξαιρετικά ελαφρύς εκκίνηση χωρίς μεταφορά δεδομένων κατά απότομη αύξηση όγκου:

  Το AnyDB στη βάση του είναι inherently built upon distributed sharded storage.

  Οι μικρο-βάσεις που δημιουργούνται εύκολα επεκτείνονται αυτόματα σε πολλαπλά τμήματα και κόμβους όταν αυξάνεται απότομα η κίνηση, χωρίς διακοπή λειτουργίας για διαχωρισμό ή μεταφορά μεταξύ διαφορετικών μηχανισμών.

- Ακατάστατο επίπεδο υπολογισμού:

  Όλα τα persistent data αποτίθενται στην object storage layer· τα compute nodes κρατούν τοπικά μόνο accelerator caches που μπορούν να απορριφθούν anytime.

  Τα compute nodes scale up/down anytime ανά traffic· ακόμα και σε unexpected crash, δεν απαιτείται recovery του local disk — μόλις expire το lease (default 15 s, configurable), άλλοι nodes auto-take over, με zero loss των committed transactions.

- Υποστήριξη hot scaling:

  Τα storage nodes και τα storage pools υποστηρίζουν online expansion χωρίς downtime, χωρίς να απαιτείται shutdown για data migration ή rebuild old data.

  Π.χ. στο αρχικό στάδιο, με 3 servers δημιουργήθηκε storage pool `2+1`· με την αύξηση των data, προσθέτοντας νέους servers, μπορείτε απευθείας να mount νέο pool σε `8+2` (πιο space-efficient) και να αυξήσετε το weight του, ώστε τα νέα data να ρέουν αυτόματα εκεί.

  Όταν χρειάζεται να retire παλιούς servers, βάλτε το weight του παλιού pool σε 0· το background θα μετακινήσει τα old data στο νέο pool με rate limiting, δίνοντας priority στα live read/write. Μετά την ολοκλήρωση, το παλιό pool μπορεί να retire με ασφάλεια.

- Αποσύζευξη συγχώνευσης στο παρασκήνιο από τις διαδικτυακές αναζητήσεις:

  Τα disk-intensive data merge και garbage collection μπορούν να απομονωθούν σε independent low-cost servers για async execution, χωρίς να compete για compute ή disk bandwidth με τα live queries, εξασφαλίζοντας stable latency σε high concurrency.

### In-house runtime και connection dormancy

- In-house async runtime και network library:

  Η βάση βασίζεται στο in-house [hio](https://atomgit.com/anydb/hio), που καλύπτει πλήρως async scheduling, file I/O και network stacks για TCP, UDP, TLS, HTTP και QUIC· στο Linux, default-ενεργοποιεί το `io_uring` με auto compatibility προς `epoll`.

  One-thread-per-core architecture με dedicated affinity· κάθε core έχει αποκλειστικό event loop και memory pool, eliminating cross-core lock contention και context switches στις hot paths.

  Σε σύγκριση 103 δοκιμών επιδόσεων σε 11 πραγματικές μηχανές διαφορετικών πλατφορμών, επιτυγχάνεται κατά μέσο όρο επιτάχυνση ×1,4 έναντι κοινών ασύγχρονων μηχανών εκτέλεσης Rust.

- Πολυάριθμες ανενεργές συνδέσεις σχεδόν μηδενικής κατανάλωσης μνήμης:

  Στο Linux, 20.000 idle TCP connections καταλαμβάνουν μόλις 311,2 KiB heap memory (15 bytes per connection).

  Μόλις μια connection γίνει idle, το σύστημα free τα read/write buffers και το execution context, αφήνοντας μόνο ένα minimal marker στο listening port — χωρίς further memory waste.

  Για connections που μένουν idle για extended periods, το session state compact further· τα ελεύθερα physical memory blocks periodically defragment και return στο OS.

  Σε νέο client request, το σύστημα instant-wake-up και restore το state, zero perception από το business.

## Quick start

Μία Docker command για single-node instance με persistent volume (απλώστε το default password με το δικό σας):

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Περισσότερα για local development, health checks και Compose orchestration δες [Development Environment](./deploy/dev.md)· για production bare-metal binary installation και HA cluster δες [Production Cluster](./deploy/cluster.md).

Το `ANYDB_POSTGRESQL_PASSWORD` χρησιμεύει αποκλειστικά στον ορισμό του προεπιλεγμένου κωδικού πρόσβασης του PostgreSQL· για παράλληλη αρχικοποίηση των κλειδιών πρόσβασης αποθήκευσης αντικειμένων S3, ανατρέξτε στην ενότητα [Αρχικοποίηση και διαχείριση διαπιστευτηρίων](./deploy/init.md).

## Πλοήγηση στο έγγραφο

- [Επισκόπηση αρχιτεκτονικής](./arch/overview.md): τοποθέτηση επιπέδων σε πλήρη στοίβα, διακυβέρνηση πολλαπλών ενοτάτων και μηχανισμοί ενοποίησης επιπέδων εντός κοινής διεργασίας.
- [Επίπεδο αποθήκευσης αντικειμένων](./arch/storage.md): συμβατότητα με το πρωτόκολλο S3, κωδικοποίηση διόρθωσης διαγραφής, ιεραρχική συμπίεση, δυναμική επέκταση σε λειτουργία, δρομολόγηση με συναίνεση και απευθείας εγγραφή σε φυσικούς δίσκους.
- [Επίπεδο σχεσιακής βάσης δεδομένων](./arch/db.md): συμβατότητα με το PostgreSQL, κινητήρας κλειδιού-αξίας για αντικειμενοστρέφη αποθήκευση, προσωρινή μνήρη δύο επιπέδων, υπολογισμός χωρίς κατάσταση και κατανεμημένες συναλλαγές.
- [Περιβάλλον εκτέλεσης λειΤουργιών και επεκτατικές υπηρεσίες](./arch/runtime.md): ενσωματωμένο περιβάλλον εκτέλεσης λειΤουργιών `workerd`, κατανεμημένες προγραμματιζόμενες εργασίες, ηλεκτρονικό ταχυδρομείο, πιστοποιητικά και ανάλυση ονομάτων τομέα.
- [Περιβάλλον ανάπτυξης](./deploy/dev.md): γρήγορη εκκίνηση μονοκόμβου με Docker, επαλήθευση διατηρησιμότητας, διαχείριση πολλαπλών οργανισμών και ορχήστρωση με Compose.
- [Κλάσटर παραγωγής](./deploy/cluster.md): πακέτα εγκατάστασης δυαδικών αρχείων για Linux και διαμοιρασμός μέσω systemd, τρικόμβουνο cluster υψηλής διαθεσιμότητας με διαχωρισμό αποθήκευσης και υπολογισμού.
- [Αρχικοποίηση και διαχείριση διαπιστευτηρίων](./deploy/init.md): κωδικός μονού κόμβου, αρχικοποίηση όλων των μηχανισμών (PostgreSQL και κλειδιά S3) και ανάκτηση διαχειριστή root.
- [Κατανομή αρμοδιοτήτων επιπέδου ελέγχου και διακριτικά](./deploy/control.md): κατανομή αρμοδιοτήτων μεταξύ βάσης δεδομένων και διεπαφής HTTP, εξουσιοδότηση εγγενών ρόλων και ενιαίο μοντέλο διακριτικών.
- [Ενεργοποίηση και δικαιώματα PostgreSQL](./pg/provision.md): διαχείριση πολλαπλών οργανισμών και βάσεων δεδομένων, εξουσιοδότηση ρόλων και ενσωματωμένες επεκτάσεις.
- [Ενεργοποίηση και εξουσιοδότηση Valkey](./valkey/provision.md), συμπεριλαμβανομένων της [σύνδεσης και ανάγνωσης/εγγραφής](./valkey/usage.md), της [εκτέλεσης σεναρίων Lua](./valkey/lua.md), των [αναγνώσιμων αντιγράφων](./valkey/replica.md) και της [αναζήτησης χρήσης](./valkey/metering.md).
- [Ενεργοποίηση και διαμόρφωση αποθήκευσης αντικειμένων](./storage/provision.md): δεξαμενές αποθήκευσης, κλειδιά πρόσβασης, σύνδεση πελατών και επέκταση σε λειτουργία.
- [Ενεργοποίηση και διαμόρφωση περιβάλλοντος εκτέλεσης λειΤουργιών](./fn/provision.md): δημοσίευση λειΤουργιών, κλήσεις ενεργοποιητών και δέσμευση εντός διεργασίας.
- [Αναφορά αρχείων διαμόρφωσης](./deploy/config.md): πλήρης περιγραφή του `node.nt`, των προαιρετικών `.nt` αρχείων ρόλων και των μεταβλητών περιβάλλοντος.
- [Ανάλυση ονομάτων τομέα](./dns/provision.md): αυθεντικές ζώνες και καταχωρίσεις, δυναμική σύνθεση καταχωρίσεων ηλεκτρονικού ταχυδρομείου.
- [Αυτοματοποίηση πιστοποιητικών](./cert/provision.md): αυτόματη έκδοση και ανανέωση μέσω ACME, φόρτωση σε λειτουργία και διανομή σε πολλαπλά τرمinals.
- [Υπηρεσία ηλεκτρονικού ταχυδρομείου](./mail/provision.md): ενεργοποίηση τομέα ηλεκτρονικού ταχυδρομείου, DKIM, δρομολόγηση ανακατεύθυνσης και λογαριασμοί αποστολής.

## Κατασκευή από τον πηγαίο κώδικα

Για μείωση μεγέθους δυαδικού αρχείου ανά ρόλο ή συμμετοχή στην ανάπτυξη πυρήνα, μπορεί να κλωνοποιηθεί απευθείας το αποθετήριο ανοιχτού κώδικα `anydb` και να γίνει μεταcompilation (προκαταρκτική εγκατάσταση αλυσίδας εργαλείων Rust και [Bun](https://bun.sh)):

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Λήψη ανεξάρτητου workerd σε κλειδωμένη έκδοση (απαιτείται για ανάλυση εξαρτήσεων χώρου εργασίας εφαρμογής)
./sync.js

# Μεταcompilation διακομιστή (anydbd) και εργαλείου γραμμής εντολών (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

Η προεπιλεγμένη μεταcompilation περιλαμβάνει ήδη PostgreSQL, S3, αποθήκευση αντικειμένων, κατανεμημένο κλειδί-αξία, συναίνεση, προγραμματισμένες εργασίες, ανάλυση ονομάτων τομέα και ηλεκτρονικό ταχυδρομείο, χωρίς απαιτούμενη εγκατάσταση Bazel. Για ενσωμάτωση του serverless περιβάλλοντος εκτέλεσης λειΤουργιών (`workerd`), εγκαταστήστε Bazel και ενεργοποιήστε το χαρακτηριστικό `worker_workerd`.

Παράδειγμα ανεξάρτητης κατασκευής ανά συνδυασμό ρόλων:

```sh
# Κατασκευή μόνο της βάσης αποθήκευσης (αντικείμενα, ζεύγη κλειδιού-τιμής, συναινετική απόφαση και συμπίεση)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Κατασκευή μόνο των πυλών PostgreSQL και S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Για συμμετοχή στην ανάπτυξη και εκτέλεση συνόλου δοκιμών, εκτελέστε `./init.sh` για εγκατάσταση κοινών σεναρίων ανάπτυξης και στη συνέχεια `./test.sh`· πριν από τη μεταcompilation, χρησιμοποιήστε `./sync.js --dry-run` για προεπαλήθευση καταλόγου χώρου εργασίας. Περαιτέρω πληροφορίες σχετικά με επαλήθευση χώρου εργασίας, δοκιμές ανά μέσο και εκτός σύνδεσης μεταcompilation: [Μεταcompilation και δοκιμές ενιαίου αποθετηρίου](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Σχετικά αποθετήρια και πρόσθετη ανάγνωση

- [Επίσημες εικόνες στο Docker Hub](https://hub.docker.com/r/anydb/anydb): Προκατασκευασμένες εικόνες για τις αρχιτεκτονικές Linux AMD64 και ARM64.
- [Οργάνωση δοχείων και περιβάλλον ανάπτυξης με ένα κλικ](https://github.com/anydb-run/docker): Οργάνωση ανάπτυξης σε έναν υπολογιστή και με δύο βάσεις δεδομένων, συγκριτικό περιβάλλον με αυτόχθονο PostgreSQL και κονσόλα μέσω δικτύου.
- [Σετ δοκιμών συμβατότητας](https://atomgit.com/anydb/compat): Επαλήθευση συμβατότητας από άκρο σε άκρο για πραγματικούς οδηγούς και εφαρμογές ανοιχτού κώδικα.
- [Χώρος εργασίας αξιολόγησης επιδόσεων](https://atomgit.com/anydb/bench): Βασικές δοκιμές με YCSB, TPC-H και μικτά φορτία αποθήκευσης αντικειμένων.
