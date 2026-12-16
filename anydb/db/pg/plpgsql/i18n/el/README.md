# anydb_plpgsql

Ο компилер, ο ερμηνευτής και ο μηχανισμός υπο-συναλλαγών εξαιρέσεων του PL/pgSQL του PostgreSQL 19.

Μεταγράφει τα `CREATE FUNCTION`, `CREATE PROCEDURE` και τα ανώνυμα μπλοκ `DO` σε IR με δείκτη, η οποία εκτελείται στον αντίστοιχο αντιδραστήρα `hio`. Οι θέσεις μεταβλητών αριθμούνται κατά τη μεταγράφηση και διαβάζονται άμεσα με δείκτη μέσω `Vec<OwnedDatum>` κατά την εκτέλεση, χωρίς αναζήτηση ονόματος.

## Χρήση

```rust
use std::rc::Rc;

use anydb_base::OwnedDatum;
use anydb_plpgsql::{
  CallCfg, FnCache, PlSqlHost, Result, RetKind, SqlOutcome, compile_create, invoke, key_for_oid,
};

fn main() -> Result<()> {
  let src = r#"
    CREATE FUNCTION add(a int, b int) RETURNS int LANGUAGE plpgsql AS $$
    BEGIN
      RETURN a + b;
    END;
    $$;
  "#;
  let func = compile_create(src)?;
  assert_eq!(func.ret, RetKind::Scalar);

  // Ένα cache ανά πυρήνα· σε κάθε χτύπημα, το μεταγλωττισμένο IR επαναχρησιμοποιείται άμεσα.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Ο πραγματικός εκτελεστής συνδέει τα prepare/execute με συναλλαγές TiKV και τον κατάλογο.
struct MyHost;

impl PlSqlHost for MyHost {
  type Plan = u32;

  fn prepare(&mut self, _sql: &str) -> Result<u32> { Ok(0) }
  fn execute(&mut self, _plan: u32, _param_li: &[OwnedDatum]) -> Result<SqlOutcome> {
    Ok(SqlOutcome::tagged("OK"))
  }
  fn eval_expr(&mut self, _sql: &str, _param_li: &[OwnedDatum]) -> Result<OwnedDatum> {
    Ok(OwnedDatum::Null)
  }
  fn push_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn release_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn rollback_savepoint(&mut self) -> Result<()> { Ok(()) }
  fn savepoint_depth(&self) -> u32 { 0 }
  fn commit(&mut self) -> Result<()> { Ok(()) }
  fn rollback_txn(&mut self) -> Result<()> { Ok(()) }
}
```

## Ικανότητες

- Παράμετροι και επιστροφές: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, κλιμάκια, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Ροή ελέγχου: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, δυναμική `EXECUTE ... USING`.
- Εξαιρέσεις: η είσοδος σε ένα μπλοκ με `EXCEPTION` δημιουργεί ένα εμπεριστατωμένο σημείο αποθήκευσης; μετά τη συλλογή, μόνο οι εγγραφές και οι νέοι πεσιμιστικοί κλειδώσεις που εκτελέστηκαν σε αυτό το μπλοκ επαναφέρονται, οι τοπικές μεταβλητές διατηρούνται, η συναλλαγή παραμένει χρησιμοποιήσιμη (χωρίς να μεταβεί στην κατάσταση `25P02`) και το `GET STACKED DIAGNOSTICS` συμπληρώνεται.
- Έλεγχος συναλλαγών: μόνο η κορυφαία μη ατομική `CALL procedure()` επιτρέπει `COMMIT`/`ROLLBACK`; οι ρητές συναλλαγές, οι συνήθεις συναρτήσεις, οι πυροδότες και οι μπλοκ `EXCEPTION` επιστρέφουν `2D000`. Ένας δείκτης `FOR rec IN SELECT` που διασχίζει έναν `COMMIT` υλοποιείται κατά την έναρξη της επανάληψης.
- Ενσωματωμένη ανάλυση `LANGUAGE sql`: το `InlineEligibility` ελέγχει την αστοχία, την επαναλαμβανόμενη αξιολόγηση, τη συμμόρφωση `STRICT`, το `SECURITY DEFINER`, την `SET` σε επίπεδο συνάρτησης και τους κύκλους αναкурсικής κλήσης.

## Σημασιολογία

- Το `DECLARE ... CONSTANT` πρέπει να διαθέτει αρχική τιμή; η ανάθεση σε σταθερά απορρίπτεται κατά τη μεταγλώττιση; η εγγραφή `NULL` σε μεταβλητή `NOT NULL` εγείρει το σφάλμα `22004`.
- Το `GET CURRENT DIAGNOSTICS` δέχεται μόνο το `ROW_COUNT`; το `GET STACKED DIAGNOSTICS` δέχεται πεδία εξαίρεσης και εγείρει `0Z002` όταν δεν υπάρχει ενεργός χειριστής.
- Οι `AND` / `OR` εκτελούν ακόρα σύμφωνα με τη λογική των τριών τιμών του SQL, οπότε το `false AND expr` δεν αξιολογεί το `expr`.
- Η είσοδος σε ένα μπλοκ επαναφέρει τα slots που δήλωσε; ένα μπλοκ `DECLARE` μέσα σε επανάληψη ξεκινάει με κενές μεταβλητές σε κάθε επανάληψη.
- Ένα ετικέτα `END` πρέπει να ταιριάζει με την ετικέτα του μπλοκ ή της επανάληψης; τα ενσωματωμένα μπλοκ πρέπει να τερματίζονται με ερωτηματικό.
- Μια συνάρτηση `RETURNS SETOF record` με παραμέτρους `OUT` επιστρέφει γραμμές μέσω `RETURN NEXT;`; μια σκαλαρική συνάρτηση με παραμέτρους `OUT` επιστρέφει τη γραμμή εξόδου όταν η εκτέλεση φθάσει στο τέλος.

## Σχεδίαση

Το `PlSqlHost` είναι ένα trait `!Send` με μηδενική επιβάρυνση; οι κλητήρες το περνούν μέσω στατικής διεύθυνσης εντός ενός πυρήνα. Ο ερμηνευτής παρέχει μόνο κείμενο SQL και παραμέτρους στον ξενιστή, και οι κλήσεις συναρτήσεων και οι μετατροπές τύπων στις εκφράσεις περνούν επίσης από τον ξενιστή, οπότε αυτό το επίπεδο δεν εξαρτάται από καταλόγους ή είσοδο-έξοδο τύπων.

Το `LoweredRoutine` είναι το παγωμένο σημείο εισόδου μετά την κατωτεροποίηση των μεταγλωτισμένων αποτελεσμάτων στο `anydb_sql_vm`: αποθηκεύει το όνομα της ρουτίνας και το μπλοκ εισόδου της κοινής εικονικής μηχανής, και το `run` εκτελείται στον πυρήνα κλήσης με τη σημασιολογία εκφράσεων του PostgreSQL. Η αναπαράσταση μεταγλώττισης μπορεί να συνεχίσει να εξελίσσεται, ενώ οι κλητήρες εξαρτώνται μόνο από αυτή την υπογραφή.

Το βάθος savepoint για `EXCEPTION` εκτίθεται μέσω `PlSqlHost::savepoint_depth`; όταν το βάθος είναι μεγαλύτερο του μηδέν, το `TableStore` αναβάλλει το βελτιωτικό `kv_flush` για να αποφευχθεί η τοπική αφαίρεση ήδη διατηρημένων κλειδιών.

Η κρυφή μνήμη συναρτήσεων ανατρέπεται με βάση OID ή hash κειμένου πηγαίου και διατηρεί λίστα LRU μέσω εισχωρούσας συνδεδεμένης λίστας; οι αναζητήσεις, οι προωθήσεις και οι απορρίψεις είναι όλες `O(1)`.
