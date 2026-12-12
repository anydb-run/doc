# anydb_plpgsql

Μεταγλωττιστής, διερμηνέας και μηχανή υποσυναλλαγών εξαιρέσεων PL/pgSQL για PostgreSQL 19.

Μεταγλωττίζει τα `CREATE FUNCTION`, τα `CREATE PROCEDURE` και τα ανώνυμα μπλοκ `DO` σε IR με ευρετηρίαση, το οποίο εκτελείται στον αντίστοιχο σωρό `hio`· οι θέσεις μεταβλητών αριθμούνται κατά τη μεταγλώττιση και κατά την εκτέλεση ανακτώνται απευθείας με δείκτη από το `Vec<OwnedDatum>`, χωρίς αναζήτηση ονομάτων.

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

  // Μία προσωρινή μνήμη ανά πυρήνα· μετά από επιτυχημένη αναζήτηση, επαναχρησιμοποιείται απευθείας το ήδη μεταγλωττισμένο IR.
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

## Ικανότητες

- Παράμετροι και επιστροφές: `IN`, `OUT`, `INOUT`, `VARIADIC`, `DEFAULT`, αριθμητικές τιμές, `RETURNS TABLE`, `RETURNS SETOF`, `RETURN NEXT`, `RETURN QUERY`.
- Ροή ελέγχου: `DECLARE ... BEGIN ... END`, `IF/ELSIF/ELSE`, `CASE`, `LOOP`, `WHILE`, `FOR i IN ...`, `FOR rec IN SELECT ...`, `EXIT`/`CONTINUE`, `RAISE`, δυναμικό `EXECUTE ... USING`.
- Εξαιρέσεις: κατά την είσοδο σε μπλοκ με `EXCEPTION` καταχωρείται ένα μη ρητό σημείο αποθήκευσης· μετά την αντιμετώπιση, ανακαλούνται μόνο οι εγγραφές και τα νέα απαισιόδοξα κλειδώματα αυτού του μπλοκ, οι τοπικές μεταβλητές διατηρούνται και η συναλλαγή παραμένει διαθέσιμη (χωρίς είσοδο στην κατάσταση `25P02`), ενώ συμπληρώνεται το `GET STACKED DIAGNOSTICS`.
- Έλεγχος συναλλαγών: μόνο η μη ατομική `CALL procedure()` στο ανώτατο επίπεδο επιτρέπει `COMMIT`/`ROLLBACK`· σε εμφανείς συναλλαγές, συνηθισμένες συναρτήσεις, triggers και εντός μπλοκ `EXCEPTION` επιστρέφεται η κατάσταση `2D000`. Τα cursors `FOR rec IN SELECT` που εκτείνονται πέρα από ένα `COMMIT` έχουν ήδη υλοποιηθεί κατά την είσοδο στον βρόχο.
- Ανάλυση ενσωμάτωσης για `LANGUAGE sql`: το `InlineEligibility` ελέγχει τη μεταβλητότητα, την επαναλαμβανόμενη αξιολόγηση, τη συμβατότητα με `STRICT`, το `SECURITY DEFINER`, τις ρυθμίσεις σε επίπεδο συνάρτησης και τους κύκλους αναδρομικών κλήσεων.

## Σημασιολογία

- Το `DECLARE ... CONSTANT` πρέπει να συνοδεύεται από αρχική τιμή· η ανάθεση τιμής σε σταθερά απορρίπτεται κατά τη μεταγλώττιση· η εγγραφή `NULL` σε μεταβλητή `NOT NULL` προκαλεί το σφάλμα `22004`.
- Το `GET CURRENT DIAGNOSTICS` δέχεται μόνο το `ROW_COUNT`· το `GET STACKED DIAGNOSTICS` δέχεται πεδία εξαιρέσεων και, όταν δεν υπάρχει ενεργός επεξεργαστής, προκαλεί το σφάλμα `0Z002`.
- Τα `AND` / `OR` εφαρμόζουν βραχεία αξιολόγηση σύμφωνα με τη λογική τριών τιμών του SQL· επομένως, το `false AND expr` δεν αξιολογεί το `expr`.
- Κατά την είσοδο σε ένα μπλοκ, οι θέσεις που δηλώθηκαν σε αυτό επαναρυθμίζονται· ένα μπλοκ `DECLARE` εντός βρόχου ξεκινά κάθε επανάληψη με κενές μεταβλητές.
- Η ετικέτα `END` πρέπει να συμφωνεί με την ετικέτα του μπλοκ ή του βρόχου, ενώ τα εσωτερικά μπλοκ πρέπει να καταλήγουν με επισήμωμα.
- Μια συνάρτηση `RETURNS SETOF record` με παραμέτρους `OUT` επιστρέφει γραμμές με `RETURN NEXT;`· μια αριθμητική συνάρτηση με παραμέτρους `OUT` επιστρέφει τις γραμμές εξόδου όταν φτάνει στο τέλος της εκτέλεσης.

## Σχεδιασμός

Το `PlSqlHost` είναι ένα μηδενικού κόστους trait `!Send`, το οποίο ο καλών εισάγει μέσω στατικής διανομής εντός του ίδιου πυρήνα. Ο διερμηνέας παραδίδει στον οικοδεσπότη μόνο το κείμενο SQL και τις παραμέτρους· οι κλήσεις συναρτήσεων και οι μετατροπές τύπων στις εκφράσεις περνούν επίσης από τον οικοδεσπότη, επομένως εδώ δεν υπάρχει εξάρτηση από τον κατάλογο ή από την εισαγωγή/εξαγωγή τύπων.

Το `LoweredRoutine` είναι η παγωμένη είσοδος στην οποία αναγάγεται το αποτέλεσμα της μεταγλώττισης για το `anydb_sql_vm`: αποθηκεύει το όνομα της ρουτίνας και το μπλοκ εισόδου του κοινόχρηστου εικονικού μηχανήματος, ενώ το `run` εκτελείται στον καλούντα πυρήνα με τη σημασιολογία εκφράσεων της PostgreSQL. Η αναπαράσταση μεταγλώττισης μπορεί να εξελίσσεται περαιτέρω, ενώ ο καλών εξαρτάται μόνο από αυτή την υπογραφή.

Το βάθος των σημείων αποθήκευσης του `EXCEPTION` εκτίθεται μέσω του `PlSqlHost::savepoint_depth`· όταν το βάθος είναι μεγαλύτερο από μηδέν, το `TableStore` αναβάλλει την αισιόδοξη `kv_flush`, ώστε να αποφεύγονται περιπτώσεις όπου ήδη αποθηκευμένα στο δίσκο κλειδιά δεν μπορούν να αφαιρεθούν τοπικά.

Η προσωρινή μνήμη των συναρτήσεων ευρετηριάζεται με βάση το OID ή το hash του κώδικα πηγής και διατηρεί μια διεισδυτική συνδεδεμένη λίστα LRU· η αναζήτηση, η αναβάθμιση και η αποβολή πραγματοποιούνται όλες σε `O(1)`.
