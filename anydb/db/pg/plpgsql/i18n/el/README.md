# anydb_plpgsql

Ο μεταγλωττιστής, ο ερμηνευτής και ο κινητήρας υποσυναλλαγών εξαιρέσεων του PL/pgSQL στην PostgreSQL 19.

Μεταγλωττίζει τις εντολές `CREATE FUNCTION`, `CREATE PROCEDURE` και τα ανώνυμα μπλοκ `DO` σε μια ευρετηριασμένη ενδιάμεση αναπαράσταση (IR), η οποία εκτελείται στον αντίστοιχο αντίδραστή `hio`· οι θέσεις μεταβλητών αριθμούνται κατά τη μεταγλώττιση και, κατά την εκτέλεση, διαβάζονται απευθείας μέσω δείκτη από το `Vec<OwnedDatum>`, χωρίς αναζήτηση βάσει ονόματος.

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

  // Ένας αποθηκευτικός χώρος ανά πυρήνα· σε περίπτωση ευρείας χρήσης, επαναχρησιμοποιείται απευθείας η ήδη μεταγλωττισμένη IR.
  let mut cache = FnCache::new(64);
  cache.insert(key_for_oid(42), Rc::new(func));
  let func = cache.get(key_for_oid(42)).expect("cached");

  let mut host = MyHost;
  let args = [OwnedDatum::Int4(1), OwnedDatum::Int4(2)];
  let result = invoke(&func, &mut host, &args, CallCfg::nested())?;
  assert_eq!(result.scalar, Some(OwnedDatum::Int4(3)));
  Ok(())
}

// Ο πραγματικός εκτελεστής συνδέει το prepare/execute με τις συναλλαγές και τον κατάλογο του TiKV.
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

## Χαρακτηριστικά

- Παράμετροι και τιμές επιστροφής: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, σκαληνοί τύποι, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Ροή ελέγχου: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, δυναμική `EXECUTE ... USING`.
- Επεξεργασία εξαιρέσεων: κατά την είσοδο σε μπλοκ που περιέχει `EXCEPTION`, καταχωρείται ένα implicit savepoint· μετά τη σύλληψη, αναιρούνται μόνο οι εγγραφές και τα νέα απαισιόδοξα κλειδώματα που εκτελέστηκαν εντός του μπλοκ, ενώ οι τοπικές μεταβλητές διατηρούνται και η συναλλαγή παραμένει διαθέσιμη (χωρίς να εισέλθει στην κατάσταση `25P02`), συμπληρώνοντας παράλληλα το `GET STACKED DIAGNOSTICS`.
- Έλεγχος συναλλαγών: μόνο η μη ατομική `CALL procedure()` στο ανώτατο επίπεδο επιτρέπει τα `COMMIT`/`ROLLBACK`· οι ρητές συναλλαγές, οι συνήθεις συναρτήσεις, οι ενεργοποιητές και τα μπλοκ `EXCEPTION` επιστρέφουν όλα `2D000`. Τα cursors `FOR rec IN SELECT` που εκτείνονται πέρα από ένα `COMMIT` υλοποιούνται κατά την έναρξη κάθε επανάληψης.
- Ανάλυση ενσωμάτωσης για `LANGUAGE sql`: το `InlineEligibility` ελέγχει τη μεταβλητότητα, την επαναλαμβανόμενη αξιολόγηση, τη συμβατότητα με το `STRICT`, το `SECURITY DEFINER`, τις ρυθμίσεις σε επίπεδο συνάρτησης και τους κύκλους αναδρομικών κλήσεων.

## Σημασιολογία

- Το `DECLARE ... CONSTANT` πρέπει να έχει αρχική τιμή· η ανάθεση τιμής σε σταθερά απορρίπτεται κατά τη μεταγλώττιση· η εγγραφή `NULL` σε μεταβλητή `NOT NULL` προκαλεί το σφάλμα `22004`.
- Το `GET CURRENT DIAGNOSTICS` δέχεται μόνο το `ROW_COUNT`· το `GET STACKED DIAGNOSTICS` δέχεται πεδία εξαιρέσεων και, όταν δεν υπάρχει ενεργός επεξεργαστής, προκαλεί το σφάλμα `0Z002`.
- Τα `AND` / `OR` ακολουθούν την τριτιμολογική λογική του SQL για σύντομη αξιολόγηση· συνεπώς, το `false AND expr` δεν αξιολογεί το `expr`.
- Κατά την είσοδο σε ένα μπλοκ, επαναφέρεται η θέση της μεταβλητής που δηλώνεται σε αυτό· σε μπλοκ `DECLARE` εντός βρόχου, οι μεταβλητές είναι κενές στην αρχή κάθε επανάληψης.
- Η ετικέτα `END` πρέπει να αντιστοιχεί στην ετικέτα του μπλοκ ή του βρόχου στον οποίο ανήκει· τα εσωτερικά μπλοκ πρέπει να καταλήγουν με ερωτηματικό.
- Μια συνάρτηση `RETURNS SETOF record` με παραμέτρους `OUT` επιστρέφει γραμμές μέσω του `RETURN NEXT;`· μια σκαληνή συνάρτηση με παραμέτρους `OUT` επιστρέφει τις γραμμές εξόδου όταν η εκτέλεση φτάσει στο τέλος της.

## Σχεδίαση

Το `PlSqlHost` είναι ένα μηδενικού κόστους trait `!Send`· ο καλών φορέας το μεταβιβάζει μέσω στατικής κατανομής εντός του ίδιου πυρήνα. Ο ερμηνευτής μεταβιβάζει στον οικοδεσπότη μόνο το κείμενο SQL και τις παραμέτρους· οι κλήσεις συναρτήσεων και οι μετατροπές τύπων στα εκφράσματα εκτελούνται επίσης μέσω του οικοδεσπότη, επομένως αυτό το επίπεδο δεν εξαρτάται από τον κατάλογο ούτε από την εισαγωγή/εξαγωγή τύπων.

Το `LoweredRoutine` είναι ένα παγωμένο σημείο εισόδου που προκύπτει μετά τη μετατροπή της μεταγλωττισμένης εξόδου σε `anydb_sql_vm`: αποθηκεύει το όνομα της ρουτίνας και το μπλοκ εισόδου του κοινόχρηστου εικονικού μηχανήματος, ενώ το `run` εκτελείται στον καλούντα πυρήνα με τη σημασιολογία εκφράσεων της PostgreSQL. Η μεταγλωττισμένη αναπαράσταση μπορεί να εξελίσσεται περαιτέρω, ενώ ο καλών φορέας εξαρτάται μόνο από αυτή την ενιαία υπογραφή.

Το βάθος των σημείων αποθήκευσης του `EXCEPTION` εκτίθεται μέσω του `PlSqlHost::savepoint_depth`· όταν το βάθος είναι μεγαλύτερο του μηδενός, το `TableStore` καθυστερεί την αισιόδοξη `kv_flush`, ώστε να αποφεύγονται περιπτώσεις όπου ήδη αποθηκευμένα κλειδιά δεν μπορούν να αφαιρεθούν τοπικά.

Ο φάκελος των συναρτήσεων ευρετηριάζεται ανά OID ή ανά αθροίσματος ελέγχου του πηγαίου κειμένου και διατηρεί μια λίστα LRU μέσω διεισδυτικής συνδεδεμένης λίστας· η αναζήτηση, η προώθηση και η απομάκρυνση εκτελούνται όλα σε `O(1)`.
