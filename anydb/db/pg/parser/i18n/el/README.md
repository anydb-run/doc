# anydb_parser

Πρόγραμμα-πελάτη SQL για PostgreSQL 19: λεξιολογικός αναλυτής DFA μονής σάρωσης, επίπεδος `AstArena` και αναλυτής καθόδου αναδρομής.

Καλύπτει ερωτήματα, DML, DDL, δικαιώματα, συναλλαγές, διαγνωστικές εντολές, επεκτάσεις πολυενοικίασης και εντολές λογικής αντιγραφής, παρέχοντας τους επεκτατικούς ακέραιους τύπους `i8`..`u128` και τις παραμέτρους `$n` και `:name`.

Οι αναγνωριστικοί και τα literals δανείζονται απευθείας από τον πηγαίο κώδικα, ενώ οι λέξεις-κλειδιά ταξινομούνται μέσω πίνακα `phf` κατά τη μεταγλώττιση. Οι κόμβοι εντολών, εκφράσεων και προτάσεων αποθηκεύονται σε συνεχή δεξαμενή κόμβων και διευθυνσιοδοτούνται με `StmtId`, `ExprAstId` και `NodeList`, χωρίς μεμονωμένοι κόμβοι να παράγουν `Box` ή ενσωματωμένα `Vec`.

## Χρήση

Ανάλυση ερωτήματος και έλεγχος CTE και πράξεων συλλογών:

```rust
use anydb_parser::{Node, SetExpr, parse};

fn main() -> anydb_parser::Result<()> {
  // Ανάλυση αναδρομικού CTE
  let parsed = parse(
    "WITH RECURSIVE t(n) AS \
     (SELECT 1 UNION ALL SELECT n + 1 FROM t WHERE n < 5) \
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

Ανάλυση DML και έλεγχος διαχείρισης συγκρούσεων και `RETURNING`:

```rust
use anydb_parser::{Stmt, parse};

fn main() -> anydb_parser::Result<()> {
  // Πολλαπλές γραμμές VALUES, ON CONFLICT και RETURNING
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

Για ανάλυση μόνο εκφράσεων, χρησιμοποιήστε το `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Επεκτατικοί τύποι και ονομασμένες παράμετροι
  let (arena, id) = parse_expression("a::u64 + :delta")?;
  let Expr::Binary { op, .. } = arena.expr(id) else {
    unreachable!();
  };
  assert_eq!(op.as_str(), "+");
  Ok(())
}
```

## Καλύψεις εντολών

Ερωτήματα και χειρισμός δεδομένων:

- `SELECT`: `WITH [RECURSIVE]`, πράξεις συλλογών, σύνολα ομαδοποιήσεων, παράθυρα, `ORDER BY`/`LIMIT`/`FETCH`, κλειδώματα γραμμών, συναρτήσεις στο `FROM`, `WITH ORDINALITY` και `ROWS FROM`.
- Οι διανυσματικοί τελεστές `<->`, `<=>`, `<#>` και `<+>` αναλύονται σύμφωνα με τη γενική προτεραιότητα τελεστών και μπορούν να χρησιμοποιηθούν στη λίστα επιλογής, στο `WHERE` και στο `ORDER BY`.
- `INSERT`: πολλαπλές γραμμές `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Έλεγχος σύνταξης `DO SELECT` του PG 19: η απουσία `RETURNING`, η απουσία στόχου διαιτησίας ή σύγκρουση ψευδωνύμων στο `RETURNING WITH` επιστρέφουν `42601` κατά την ανάλυση. Όταν τροποποιείται μόνο μία πλευρά, η σύγκρουση μεταξύ ρητού ψευδωνύμου και του προεπιλεγμένου `old`/`new` της άλλης πλευράς προκαλεί επίσης σφάλμα.
- `UPDATE`: εκχωρήσεις `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, σύνδεση πηγής, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/διαδρομή/`PROGRAM`, πηγή ερωτήματος και όλες οι μορφές επιλογών.

DDL και δικαιώματα:

- `CREATE/ALTER/DROP TENANT`, `USE TENANT`, καθώς και παραμέτρους συνεδρίας όπως `tenant` μέσω `SET`/`SHOW`/`RESET`.
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Περιορισμοί στηλών, περιορισμοί πινάκων, πρωτεύοντα και ξένα κλειδιά, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` με `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT`, αναγνωριστικές στήλες.
- Για τους `INDEX`: `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, μερικοί δείκτες και μέθοδοι πρόσβασης, συμπεριλαμβανομένων των υποκατηγοριών τελεστών `vector_l2_ops`, `vector_cosine_ops`, `vector_ip_ops` για `hnsw`/`ivfflat`.
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (με λίστα στηλών και `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: συμβολοσειρά σύνδεσης, λίστα δημοσιεύσεων, `REFRESH`, `ENABLE`/`DISABLE` και επιλογές.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Ασφάλεια σε επίπεδο γραμμής: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Έλεγχος και διάγνωση:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- Για το `EXPLAIN`: επιλογές `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` και `FORMAT`, καθώς και `DO $$ ... $$`.
- Εντολές δομημένων εργαλείων: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Οι εντολές PostgreSQL που δεν μοντελοποιούνται μία προς μία (όπως η `REINDEX`) διατηρούν τη λέξη-κλειδί και το εύρος ως `Stmt::Generic` αφού περάσουν τον έλεγχο αντιστοίχισης παρενθέσεων· οι μη έγκυρες εντολές που αρχίζουν με άγνωστη λέξη ή αριθμό αναφέρουν σφάλμα άμεσα.

Το κειμενικό πρωτόκολλο αντιγραφής walsender αναλύεται από ξεχωριστό σημείο εισόδου, χωρίς να διέρχεται από τον λεξικογράφο SQL, και καλύπτει τα `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` και `START_REPLICATION`.

## Διεπαφές

### Σημεία εισόδου

- `parse`: Αναλύει πολλαπλές εντολές διαχωρισμένες με `;`, επιστρέφει `Parsed` (περιοχή `AstArena` και λίστα `StmtId` ανώταρου επιπέδου).
- `parse_with`: Αναλύει πολλαπλές εντολές σύμφωνα με το `ParseOpt`, επιτρέπει τη μείωση του ανώτατου ορίου αναδρομικής βάθους.
- `parse_expression`: Αναλύει μία έκφραση, επιστρέφει την περιοχή και το `ExprAstId`.
- `parse_expression_with`: Αναλύει μία έκφραση σύμφωνα με το `ParseOpt`.
- `parse_replication_cmd`: Αναλύει μία εντολή αντιγραφής walsender, επιστρέφει `ReplicationCmd`.
- `Lexer`: Παράγει διαδοχικά `Token`.
- `lookup`: Αναζητά στον πίνακα λέξεων-κλειδιών του χρόνου μεταγλώττισης.

### Δεξαμενές κόμβων

- `AstArena`: Ενιαία δεξαμενή κόμβων και δεξαμενή συνδέσμων υποκόμβων· `push`, `push_expr`, `push_stmt`, `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: Χειρολαβές δεικτών `u32`· το `Span` καταγράφει διάστημα byte.
- `NodeList`: Συνεχές διάστημα υποκόμβων, τα `list_slice` και `list_iter` δεν απαιτούν κατανομή.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseTenant`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` και `Generic`.

### Εκφράσεις

- `Expr`: Αναφορές στηλών, literals, παράμετροι, μοναδιαίες/δυαδικές πράξεις, πρόταση `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, δυναμικός μετασχηματισμός, δείκτες, επιλογή πεδίου, κλήσεις συναρτήσεων, `CASE`, πίνακες, κατασκευή γραμμής, υποερωτήματα, `EXISTS`, `COLLATE`, `AT TIME ZONE`, `DEFAULT`.
- `TypeName`: Πλήρες όνομα, τροποποιητές τύπου, διαστάσεις πίνακα και το αναλυμένο `SqlType`.

### Διάγνωση

- `Error`: Κατηγορία, μήνυμα, γραμμή, στήλη και μετατόπιση byte· το `sqlstate` επιστρέφει `42601`, `54001` ή `22025`, το `to_pg_diag` περιλαμβάνει τη θέση στη γραμμή.
- Αν το βάθος φωλιάσματος υπερβεί το `ParseOpt::max_depth` (προεπιλογή 192, τιμή μηδέν επαναφέρει την προεπιλογή), επιστρέφεται `stack depth limit exceeded`.

## Πύλη παλινδρόμησης

Οι ενσωματωμένες δοκιμές διαβάζουν όλα τα σύνολα Tier-1 από το `tool/pg_manifest.json` και αναλύουν μία προς μία τις εντολές στο `pg/src/test/regress/sql`.

Παραλείπονται μόνο τα αρνητικά παραδείγματα όπου το `expected` είναι ετικεταρισμένο ως σφάλμα, καθώς και τμήματα δοκιμής (fixtures) που δεν αποστέλλονται στον διακομιστή, όπως η διεύρυνση μεταβλητών psql (`:name`) και τα buffers αναζήτησης `\p`/`\r`· όλες οι υπόλοιπες εντολές Tier-1 έχουν μηδενική αποτυχία ανάλυσης.
