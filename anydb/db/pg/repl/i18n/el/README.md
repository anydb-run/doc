# anydb_pg_repl

Διπλής κατεύθυνσης λογική αναπαραγωγή μεταξύ του τυπικού PostgreSQL 19 και του TiKV.

Στην εξερχόμενη κατεύθυνση, το TiKV CDC μετατρέπεται σε `pgoutput` v1–v4, ενώ η αμετάβλητη υποδεέστερη βάση PostgreSQL 19 μπορεί να εκτελέσει απευθείας το `CREATE SUBSCRIPTION` στο `anydb`.

Στην εισερχόμενη κατεύθυνση καταναλώνονται τα δεδομένα από την τυπική κύρια βάση, διατηρούνται οι αμετάβλητες στήλες TOAST και κάθε εγγραφή επισημαίνεται, ώστε το εξερχόμενο CDC να μην επαναφέρει τις εγγραφές στην κύρια βάση.

## Εξερχόμενη κατεύθυνση

Ο `LsnTsoCodec` αντιστοιχίζει ένα χρονικό στίγμα υποβολής του TiKV σε τρεις θέσεις PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Η αντιστοίχιση αυτή ορίζει πλήρη διάταξη στα χαμηλότερα 59 bits του TSO. Κατά την εκκίνηση, το `assert_commit_ts` απορρίπτει χρονικά στίγματα που υπερβαίνουν το παράθυρο.

Το `PrimaryKeepalive.wal_end` δεν υπερβαίνει το `(min_unflushed_commit_ts - 1) << 1`, οπότε τα heartbeat δεν επιβεβαιώνουν συναλλαγές που δεν έχουν ακόμη παραδοθεί στην υποδεέστερη βάση.

Ο `ReplHandlerSpi` επεξεργάζεται τα `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` και `START_REPLICATION ... LOGICAL`. Το `systemid` λαμβάνεται από το `hash64(pd_cluster_id, keyspace_id)` και δεν εκτίθεται η ταυτότητα του PD.

Οι επιλογές `streaming`, `two_phase` και `messages` του `START_REPLICATION` μεταβιβάζονται αυτούσιες στο `StreamSetup` και στη ροή δημοσίευσης. Το `streaming` απαιτεί `proto_version` τουλάχιστον 2, ενώ το `two_phase` απαιτεί τουλάχιστον 3 και ενεργοποιημένο το `two_phase` κατά τη δημιουργία του υποδοχέα· διαφορετικά επιστρέφεται σφάλμα πρωτοκόλλου.

Η κατάσταση του υποδοχέα καταγράφεται στο `SYS_REPL_SLOT`, με την εποχή μίσθωσης να αυξάνεται μονότονα. Η λήψη, η επιβεβαίωση και η απελευθέρωση υλοποιούνται ως εγγραφές compare-and-put στις ήδη αναγνωσμένες γραμμές, οπότε δύο worker δεν μπορούν να κερδίσουν ταυτόχρονα την ίδια εποχή· ο παλιός worker λαμβάνει `LeaseFenced` και δεν υπεργράφει την επιβεβαιωμένη θέση. Κάθε `StandbyStatusUpdate` καλεί το `SetGCBarrier` του PD με `confirmed_commit_ts - 1`, εγκαθιστώντας GC Barrier που αναγνωρίζεται ως `anydb_ks{id}_slot_{id}` με προθήκη keyspace.

Το `SYS_REPL_SNAPSHOT` αποθηκεύει σε επίπεδο cluster καταγραφές `SNAPSHOT 'export' | 'use' | 'nothing'`, ώστε κάθε worker του `tablesync` σε οποιοδήποτε νήμα να διαβάζει το ίδιο `snapshot_ts`. Κατά την εξαγωγή του στιγμιότυπου καταχωρίζεται επίσης σημείο ασφάλειας της υπηρεσίας PD, ώστε να μην απορριφθεί από το GC πριν ολοκληρωθεί η αρχική `COPY`.

## Πλαίσια

Ο `ResolvedHeap` συγχωνεύει τη ροή δεδομένων και τα γεγονότα `SYS_META_OBJ` / `SYS_DDL_JOB` σε μία διατεταγμένη αλληλουχία βάσει `(commit_ts, start_ts)`.

- Οι επεκταμένοι τύποι (`i8..u128`, `vector`) εκπέμπουν το `Type ('Y')` πριν από την πρώτη αναφορά τους μέσω `Relation ('R')`.
- Ο `Relation` ορίζει μόνο το σημαδιό κύριου κλειδιού `0x01`· οι περιορισμοί `NOT NULL` και οι τιμές προεπιλογής παρέχονται από τον κατάλογο της υποδεέστερης βάσης.
- Για ένα `OldValue` που λείπει κατά την αρχική φόρτωση γίνεται αναζήτηση στο `commit_ts - 1`· αν εξακολουθεί να λείπει, προκύπτει σφάλμα και η ενημέρωση δεν αντιμετωπίζεται ποτέ ως εισαγωγή.
- Οι καταγραφές διακοπής του v4 περιέχουν 24 bytes για τα `abort_lsn` / `abort_time`.
- Οι συναλλαγές παράγονται γραμμή προς γραμμή και μεταξύ κάθε γραμμής εκκενώνεται η ουρά αποστολής· κάθε ροή αποθηκεύει προσωρινά έως 64 MiB (`ReplConfig::max_buffer_len`).

## Εισερχόμενη κατεύθυνση

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

Το `SslMode` δέχεται τις τιμές `disable`, `allow`, `prefer`, `require`, `verify-ca` και `verify-full`.

Ο `PgReplSubscriber` εκτελεί διαδοχικά τα `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, την αρχική `COPY` και το `START_REPLICATION ... (origin 'none', proto_version '4')`. Το `applied_lsn` παρέχει την τελευταία θέση υποβολής που έχει καταχωριστεί στο δίσκο· ο καλών μπορεί να την αποθηκεύσει μόνιμα και να τη μεταβιβάσει στο `resume_from` μετά την επανασύνδεση.

Η `InboundState` εφαρμόζει τα παραλαμβανόμενα μηνύματα στο `InboundSink`. Η `Origin` καταγράφει την πιο πρόσφατη θέση της πηγής και την καταναλώνει, ενώ το `Message` καταναλώνεται χωρίς να αλλάζει την κατάσταση. Το `BeginPrepare` ξεκινά συναλλαγή δύο φάσεων, ενώ το `Prepare` παραχωρείται στο `InboundSink::prepare`. Όταν συναντάται η στήλη `'u'`, διαβάζεται πρώτα η τρέχουσα γραμμή του TiKV και κατόπιν επαναγράφεται η αρχική της τιμή, χωρίς ποτέ να καταχωρίζεται `NULL`.

Το hook εγγραφής στο δίσκο λαμβάνει ταυτόχρονα `session_replication_role = replica` και η μηχανή επισημαίνει κάθε συναλλαγή με `REPL_INBOUND_SOURCE = 1`, σχηματίζοντας μαζί με το εξερχόμενο `filter_loop` αμφίδρομο βρόχο μηδενικής επαναφοράς.

## Όρια του backend

Ο `ReplBackend` αποτελεί τη μοναδική σύμβαση αποθήκευσης. Το επίπεδο ανάπτυξης τον υλοποιεί με πελάτη keyspace, προσωρινή μνήμη καταλόγου και πελάτη PD· το `pg/repl` βρίσκεται κάτω από το `pg/server` και εξαρτάται μόνο από το `pg/spi`.

Ο `PgReplService` υλοποιεί τον `ReplHandlerSpi`, ενώ η σύνδεση παραμένει υπό τον έλεγχο του διακομιστή, ο οποίος ανακατευθύνει συνδυαστικά εντολές SQL και αναπαραγωγής σύμφωνα με τις απαιτήσεις του `tablesync` του PostgreSQL 19.

## Περιορισμοί

- Απόρριψη εντολών φυσικής αντιγραφής (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Οι εντολές `DELETE` σε πίνακες με `REPLICA IDENTITY NOTHING` απορρίπτονται: το `pgoutput` δεν μπορεί να παρέχει tuple κλειδιού.
- Το `prefer` ξεκινά με TLS και υποχωρεί σε μη κρυπτογραφημένη σύνδεση μόνο όταν ο διακομιστής απορρίψει την αναβάθμιση· το `allow` ξεκινά με μη κρυπτογραφημένη σύνδεση και, αν ο διακομιστής τη απορρίψει, επαναλαμβάνει με TLS. Αποτυχία ελέγχου ταυτότητας δεν επαναλαμβάνεται.
- Ο μηχανισμός είναι αποσυνδεδεμένος από το backend· οι end-to-end δοκιμές του προσαρμογέα TiKV με το container PostgreSQL 19 ανήκουν στη στιβάδα εγκατάστασης και ολοκλήρωσης.
