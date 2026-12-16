# anydb_parser

Πρόγραμμα-πελάτης SQL για PostgreSQL 19: λεξικός αναλυτής DFA μονής διέλευσης, επίπεδο `AstArena` και αναλυτής αναδρομικής καθόδου.

Καλύπτει ερωτήματα, DML, DDL, δικαιώματα, συναλλαγές, διαγνωστικές εντολές, επεκτάσεις πολλαπλών οργανισμών και εντολές λογικής αναπαραγωγής, με επεκταμένους ακέραιους τύπους από `i8`..`u128` και παραμέτρους `$n` / `:name`.

Οι αναγνωριστικοί και τα literals δανείζονται απευθείας από την πηγή· τα λέξεις-κλειδιά ταξινομούνται μέσω πίνακα `phf` κατά τη μεταγλώττιση. Οι κόμβοι εντολών, εκφράσεων και προτάσεων βρίσκονται σε μια συνεχή δεξαμενή κόμβων, που διεύθύνεται μέσω `StmtId`, `ExprAstId` και `NodeList`· κανένας μεμονωμένος κόμβος δεν εκχωρεί `Box` ή εσωτερικό `Vec`.

## Χρήση

Ανάλυση ερωτήματος και επιθεώρηση CTE και λειτουργιών συνόλου:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Ανάλυση αναδρομικού CTE
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     "(SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
     SELECT * FROM t",
  )?;
  let stmt = parsed.stmt(parsed.stmt_li[0]).as_select().unwrap();
  assert!(stmt.with.as_ref().unwrap().recursive);

  let Node::SetExpr(SetExpr::SetOp { all, .. }) = parsed.arena.node(stmt.body) else {
    unreachable!();
  };
  assert!(all);
  Ok(())
}
```

Ανάλυση DML και επιθεώρηση χειρισμού συγκρούσεων και `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // VALUES πολλαπλών γραμμών, ON CONFLICT και RETURNING
  let parsed = parse(
    "INSERT INTO t (a, b) VALUES (1, 2), (3, 4) \
     ON CONFLICT (a) DO UPDATE SET b = excluded.b RETURNING *",
  )?;
  let Stmt::Insert(insert) = parsed.stmt(parsed.stmt_li[0]) else {
    unreachable!();
  };
  assert!(insert.on_conflict.is_some());
  assert!(!parsed.arena.list_slice(insert.returning_li).is_empty());
  Ok(())
}
```

Χρησιμοποιήστε το `parse_expression` μόνο κατά την ανάλυση εκφράσεων:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Εκτεταμένοι τύποι και ονομαστές παράμετροι
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Καλύψη δηλώσεων

Ερωτήματα και χειρισμός δεδομένων:

- `SELECT`: `WITH [RECURSIVE]`, πράξεις συνόλων, σύνολοι ομαδοποίησης, παράθυρα, `ORDER BY`/`LIMIT`/`FETCH`, κλείδωμα γραμμών, συναρτήσεις `FROM`, `WITH ORDINALITY` και `ROWS FROM`.
- Οι τελεστές διανυσμάτων `<->`, `<=>`, `<#>`, `<+>` αναλύονται με γενική προτεραιότητα τελεστών και μπορούν να εμφανιστούν σε στήλες στόχου, `WHERE` και `ORDER BY`.
- `INSERT`: πολλαπλών γραμμών `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Περιορισμός σύνταξης `DO SELECT` στο PG 19: η έλλειψη `RETURNING`, η έλλειψη στόχου διαμεσολάβησης, ή η σύγκρουση ψευδωνύμου `RETURNING WITH` επιστρέφουν όλα `42601` κατά τον χρόνο ανάλυσης· όταν αναδημιουργείται μόνο μία πλευρά, ένα ρητό ψευδώνυμο που συγκρούει με το προεπιλεγμένο `old`/`new` στην αντίθετη πλευρά προκαλεί επίσης σφάλμα.
- `UPDATE`: αναφορά `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, πηγή συζεύξεως, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/διαδρομή/`PROGRAM`, πηγή ερωτήματος, και όλες οι μορφές επιλογών.

DDL και δικαιώματα:

- `CREATE/ALTER/DROP ORG`, `USE ORG`, και παράμετροι συνεδρίας όπως `org` μέσω `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Περιορισμοί στηλών, περιορισμοί πινάκων, πρωτεύοντα/εξωτερικά κλειδιά, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` με `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, και στήλες ταυτότητας.
- `INDEX` με `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, μερικοί δείκτες, και μέθοδοι πρόσβασης, περιλαμβανομένων των κλάσεων τελεστών `vector_l2_ops`, `vector_cosine_ops`, και `vector_ip_ops` για `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (λίστα στηλών και `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: εκφράση σύνδεσης, λίστα δημοσιευμάτων, `REFRESH`, `ENABLE`/`DISABLE`, και επιλογές.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Ασφάλεια στο επίπεδο γραμμής: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Έλεγχος και διαγνωστικά:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` με `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV`, και επιλογές `FORMAT`, καθώς και `DO $$ ... $$`.
- Δηλώσεις χρησιμότητας: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Δηλώσεις PostgreSQL που δεν μοντελοποιούνται ατομικά (π.χ. `REINDEX`) διατηρούν τις λέξεις-κλειδιά και την περιοχή τους ως `Stmt::Generic` μετά από επιτυχημένο έλεγχο ταίριασης αγκλιστών· άκυρες δηλώσεις που ξεκινούν με άγνωστη λέξη ή αριθμό απορρίπτονται ως σφάλματα.

Το πρωτόκολλο αναπαραγωγής κειμένου walsender αναλύεται μέσω ειδικού σημείου εισόδου που παρακάμπτει τον SQL lexer, καλύπτοντας τα `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` και `START_REPLICATION`.

## Διεπαφές

### Σημεία εισόδου

- `parse`: Αναλύει πολλαπλές δηλώσεις χωρισμένες με `;` και επιστρέφει ένα `Parsed` (ένα `AstArena` μαζί με μια λίστα `StmtId`s επιπέδου κορυφής).
- `parse_with`: Αναλύει πολλαπλές δηλώσεις σύμφωνα με `ParseOpt`· το όριο βάθους αναδρομής μπορεί να μειωθεί.
- `parse_expression`: Αναλύει μια έκφραση και επιστρέφει το arena και ένα `ExprAstId`.
- `parse_expression_with`: Αναλύει μια έκφραση σύμφωνα με `ParseOpt`.
- `parse_replication_cmd`: Αναλύει εντολή αναπαραγωγής walsender και επιστρέφει ένα `ReplicationCmd`.
- `Lexer`: Εκδίδει `Token`s ένα-ένα.
- `lookup`: Αναζητά στον πίνακα λεξιλογίων κατά τη στιγμή της μεταγλώττισης.

### Δεξαμενές κόμβων

- `AstArena`: Μία δεξαμενή κόμβων και μία δεξαμενή συνδέσεων υπο-κόμβων· `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: χείρες δείκτη `u32`· το `Span` καταγράφει μια περιοχή bytes.
- `NodeList`: Συνεχής περιοχή υπο-κόμβων· το `list_slice` και το `list_iter` δεν απαιτούν διάθεση μνήμης.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` και `Generic`.

### Εκφράσεις

- `Expr`: Αναφορές στηλών, φθόροι, παράμετροι, μονοπράκτορες/διπράκτορες, προβλέματα οικογένειας `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, μετατροπές τύπου, υπόθετα, επιλογή πεδίου, κλήσεις συναρτήσεων, `CASE`, πίνακες, κατασκευαστές γραμμών, υποερωτήματα, `EXISTS`, `COLLATE`, `AT TIME ZONE` και `DEFAULT`.
- `TypeName`: Καταξιωμένα ονόματα, τροποποιητές τύπου, διαστάσεις πινάκων και το αναλεχθέν `SqlType`.

### Διαγνωστικά

- `Error`: Κατηγορία, μήνυμα, γραμμή, στήλη και μετατόπιση byte· το `sqlstate` επιστρέφει `42601`, `54001` ή `22025`· το `to_pg_diag` περιλαμβάνει τη θέση στο stream.
- Εάν το βάθος φωλιασμού υπερβαίνει το `ParseOpt::max_depth` (προεπιλογή 192· τιμή μηδενός επαναφέρει την προεπιλογή), επιστρέφεται το `stack depth limit exceeded`.

## Πύλη regression

Οι δοκιμές ολοκληρωμένου ελέγχου φορτώνουν όλα τα σετ Tier-1 από το `tool/pg_manifest.json` και αναλύουν ατομικά κάθε εντολή στο `pg/src/test/regress/sql`.

Μόνο τα αρνητικά παραδείγματα που σημειώνονται ως σφάλματα στο `expected`, και τα αποσπάσματα fixture που δεν αποστέλλονται ποτέ στον διακομιστή—όπως οι αναπτύξεις μεταβλητών psql (`:name`) και οι εντολές μνήμης đệm ερωτημάτων `\p`/`\r`—αποκλείονται; όλες οι υπόλοιπες εντολές Tier-1 πρέπει να αναλύονται χωρίς αποτυχίες.
