# anydb_sysview

Κατάλογος εικονικού συστήματος του PostgreSQL 19: συνθέτει σε πραγματικό χρόνο τους `pg_catalog` και `information_schema`, χωρίς εγγραφή στο δίσκο, αντιγραφή ή αναμονή για συγχρονισμό.

Λύνει το πρόβλημα της διόγκωσης των συστημικών πινάκων σε περιβάλλοντα πολλαπλών οργανισμών: ένα εκατομμύριο πίνακες δεν παράγουν ένα εκατομμύριο γραμμές στον φυσικό κατάλογο, ενώ τα αντικείμενα που βλέπει ο πελάτης παραμένουν πάντοτε συνεπή με τον τρέχοντα κατάλογο.

## Σαρώσεις

`VirtualSysTableScan` εξάγει τις γραμμές σε ροή ανά μπλοκ. Η μνήμη παραμένει σταθερή κατά την απαρίθμηση· τα κατηγόρηματα `oid = X`, `attrelid = X` ή `(relnamespace, relname)` αναλύονται σε μία αναζήτηση σημείου `SYS_META_OID`, χωρίς διέλευση ολόκληρου του χώρου ονομάτων.

```rust
use anydb_base::{DatabaseId, RoleId, OrgId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    OrgId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "org_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

Το `RoleScope` του `SessionAuth` καθορίζει το φυσικό πεδίο ορατότητας: οι ρόλοι επιπέδου βάσης δεδομένων έχουν μόνο ανάγνωση στην τρέχουσα βάση, οι διαχειριστές οργανισμού διαβάζουν ολόκληρο τον οργανισμό, ενώ οι υπερχρήστες συστήματος έχουν πρόσβαση μεταξύ οργανισμών. Η απομόνωση μεταξύ οργανισμών δεν εξαρτάται από `WHERE` στο SQL.

Το στατικό λεξικό δημιουργείται κατά τη μεταγλώττιση: `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace` κ.ά. Οι αναζητήσεις δεν κατανέμουν μνήμη στον σωρό.

## Επικάλυψη καταλόγου

- Ο βασικός κατάλογος περιλαμβάνει την εξέλιξη των στηλών των PG 17/18/19: `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` που αντικατοπτρίζει τη ρύθμιση ασφάλειας γραμμών του πίνακα, `pg_attribute.attgenerated`, καθώς και τους έμμεσους `tableoid` και `xmin`.
- Τα OID των ακολουθιών, περιορισμών, προεπιλεγμένων τιμών, πολιτικών και ενεργοποιητών δημιουργούνται από τον ίδιο πίνακα κατανομής σε επίπεδο στιγμιότυπου, με σταθερή σειρά: σπόρος FNV-1a και γραμμική διερεύνηση, διατηρώντας πρώτα τα αποθηκευμένα OID, ώστε πολλαπλά αντικείμενα να μην επαναχρησιμοποιούν ποτέ τον ίδιο αριθμό.
- Τα `pg_roles`, `pg_user`, `pg_authid` και `pg_db_role_setting` συντίθενται από τον κατάλογο ρόλων οργανισμού: το όριο συνδέσεων, η περίοδος ισχύος και τα σημαία εξουσιοδότησης αντλούνται από τα μεταδεδομένα του ρόλου, ενώ τα όρια λήξης βάσης δεδομένων και ρόλου προβάλλονται αντίστοιχα ως γραμμές ρυθμίσεων· όταν η πηγή δεν παρέχει μεταδεδομένα ρόλου, γίνεται επαναφορά στον ίδιο τον ρόλο της συνεδρίας.
- `pg_database.datconnlimit` αντικατοπτρίζει το όριο συνδέσεων της βάσης· η τιμή `0` (κληρονομείται/χωρίς όριο) αντιστοιχίζεται στο `-1`.
- Οι προβολές παρακολούθησης καλύπτουν τον πίνακα ελέγχου και το δέντρο αντικειμένων του pgAdmin 4: `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats` κ.ά. Το `rolbypassrls` αντικατοπτρίζει την πραγματική ιδιότητα `BYPASSRLS` του ρόλου· για τους υπερχρήστες επαναφέρεται σε αληθές.
- Πλήρες σετ `information_schema`: `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences` κ.ά.
- `pg_trigger` δημιουργεί εσωτερικές γραμμές ενεργοποιητών από τα ξένα κλειδιά, ενώ τα `pg_policy`/`pg_policies` προβάλλουν τις εντολές πολιτικής, τη χαλαρή ή περιοριστική λειτουργία και τη λίστα ρόλων· το `pg_policies.schemaname` αναλύεται από το σχήμα στο οποίο ανήκει ο πίνακας. Τα `information_schema.triggers` και `information_schema.sequences` συντίθενται σε πραγματικό χρόνο από τους καταλόγους πινάκων και ακολουθιών.

## Προβολές χρέωσης

Το `pg_stat_org_usage` (9001) έως το `pg_billing_current` (9005) είναι εικονικές προβολές μόνο ανάγνωσης, με μηδενικό αποθηκευτικό χώρο ανά οργανισμό.

Το `storage_byte_sec` χρησιμοποιεί `u128` και καθυστερημένη μεταφορά: οι αδραניות βάσεις δεδομένων δεν γράφουν κενά δοχεία, ενώ κατά την ανάγνωση το τρέχον λογικό μέγεθος πολλαπλασιάζεται με τα παρελθόντα δευτερόλεπτα. Το `pg_stat_org_usage` συγκεντρώνει όλες τις ορατές βάσεις δεδομένων του ίδιου οργανισμού σε μία γραμμή· τα `storage_gb_month` και `storage_gib_month` του `pg_billing_current` υπολογίζονται επίσης βάσει των μεταφερμένων byte-δευτερολέπτων.

## Συστημικές συναρτήσεις

Το `SysFuncEval` αξιολογεί τις `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, καθώς και συναρτήσεις εξουσιοδότησης και περιγραφής. Οι περιγραφείς εκκινητών, κανόνων και διαμερισμάτων αναζητούνται μέσω προαιρετικών μεθόδων του `MetaSource` με βάση το OID· η αναζήτηση για δείκτες και περιορισμούς καλύπτει το ορατό πεδίο της συνεδρίας (οι διαχειριστές οργανισμού και οι υπερχρήστες συστήματος μπορούν να αναζητούν μεταξύ βάσεων δεδομένων), ενώ σε περίπτωση απουσίας επιστρέφεται σφάλμα «δεν βρέθηκε». Το `pg_get_viewdef` δέχεται επίσης το OID της προβολής· το `pg_database_size` αναζητά στην τρέχουσα ορατή βάση δεδομένων και περιλαμβάνει τα byte των δεικτών. Οι τροποποιήσεις του `set_config` είναι ορατές εντός της ίδιας συνεδρίας.
