# anydb_parser

Εξέλιξη SQL για PostgreSQL 19: λεξιολόγος DFA μιας διέλευσης, επίπεδο `AstArena` και αναδρομικός κατεβαίνων αναλυτής.

Καλύπτει ερωτήματα, DML, DDL, δικαιώματα, συναλλαγές, διαγνωστικές εντολές, επεκτάσεις πολλαπλών οργανισμών και εντολές λογικής αντιγραφής, υποστηρίζοντας επεκταμένους ακέραιους τύπους από `i8` έως `u128` και παραμέτρους `$n` / `:name`.

Οι αναγνωριστικοί και τα literals δανείζονται απευθείας από τον πηγαίο κώδικα· οι λέξεις-κλειδιά ταξινομούνται μέσω πίνακα `phf` κατά τη μεταγλώττιση. Οι κόμβοι εντολών, εκφράσεων και προτάσεων διαμένουν σε μια συνεχή δεξαμενή κόμβων και προσπελαύνονται μέσω `StmtId`, `ExprAstId` και `NodeList`· κανένας μεμονωμένος κόμβος δεν κατανέμει `Box` ή εσωτερικά `Vec`.

## Χρήση

Ανάλυση ερωτήματος και έλεγχος CTE και συλλογικών πράξεων:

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

Ανάλυση DML και έλεγχος αντιμετώπισης συγκρούσεων και `RETURNING`:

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

Όταν αναλύεται μόνο έκφραση, χρησιμοποιείται το `parse_expression`:

```rust
use anydb_parser::{Expr, parse_expression};

fn main() -> anydb_parser::Result<()> {
  // Επεκταμένοι τύποι και ονομασμένες παράμετροι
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

- `SELECT`: `WITH [RECURSIVE]`, συλλογικές πράξεις, σύνολα ομαδοποίησης, παράθυρα, `ORDER BY`/`LIMIT`/`FETCH`, κλείδωμα γραμμών, συναρτήσεις `FROM`, `WITH ORDINALITY` και `ROWS FROM`.
- Οι τελεστές διανυσμάτων `<->`, `<=>`, `<#>`, `<+>` αναλύονται σύμφωνα με την προτεραιότητα των γενικών τελεστών και μπορούν να εμφανιστούν στη λίστα επιλογής, στο `WHERE` και στο `ORDER BY`.
- `INSERT`: πολλαπλών γραμμών `VALUES`, `INSERT ... SELECT`, `DEFAULT VALUES`, `OVERRIDING`, `ON CONFLICT ... DO UPDATE/NOTHING/SELECT`, `DO SELECT [FOR UPDATE|NO KEY UPDATE|SHARE|KEY SHARE] [WHERE ...]`, `RETURNING [WITH (OLD AS ..., NEW AS ...)]`.
- Πύλη σύνταξης `DO SELECT` του PG 19: η απουσία `RETURNING`, η απουσία στόχου διαιτησίας ή σύγκρουση συνωνυμίας στο `RETURNING WITH` επιστρέφουν `42601` κατά το στάδιο ανάλυσης· όταν αναγράφεται μόνο μία πλευρά, μια ρητή συνωνυμία που συγκρούεται με τις προεπιλεγμένες `old`/`new` της άλλης πλευράς προκαλεί επίσης σφάλμα.
- `UPDATE`: αναφορά `SET`, `FROM`, `WHERE CURRENT OF`, `RETURNING`.
- `DELETE`: `USING`, `WHERE CURRENT OF`, `RETURNING`.
- `MERGE`: `WHEN MATCHED`, `WHEN NOT MATCHED [BY SOURCE]`, πηγή συζεύξεως, `RETURNING`.
- `COPY`: `FROM`/`TO`, `STDIN`/`STDOUT`/διαδρομή/`PROGRAM`, πηγή δεδομένων ερωτήματος και όλες οι μορφές επιλογών.

DDL και δικαιώματα:

- `CREATE/ALTER/DROP ORG`, `USE ORG` και παράμετροι συνεδρίας που ρυθμίζονται μέσω `SET`/`SHOW`/`RESET` (όπως `org`).
- `CREATE/ALTER/DROP DATABASE`, `SCHEMA`, `TABLE`, `INDEX`, `VIEW`, `MATERIALIZED VIEW`, `SEQUENCE`, `TYPE`, `DOMAIN`, `ROLE`, `USER`.
- Περιορισμοί στηλών, περιορισμοί πινάκων, πρωτεύοντα/ξένα κλειδιά, `CHECK`, `DEFAULT`, `GENERATED ... AS (...)` με `STORED`/`VIRTUAL`, `UNIQUE NULLS [NOT] DISTINCT` και αναγνωριστικές στήλες.
- `INDEX` με `UNIQUE`, `CONCURRENTLY`, `INCLUDE`, μερικοί δείκτες και μέθοδοι πρόσβασης (συμπεριλαμβανομένων των κλάσεων τελεστών `vector_l2_ops`, `vector_cosine_ops` και `vector_ip_ops` για τα `hnsw`/`ivfflat`).
- `CREATE/ALTER/DROP PUBLICATION`: `FOR ALL TABLES`, `FOR TABLE` (με λίστα στηλών και `WHERE`), `FOR TABLES IN SCHEMA`.
- `CREATE/ALTER/DROP SUBSCRIPTION`: συμβολοσειρά σύνδεσης, λίστα δημοσιεύσεων, `REFRESH`, `ENABLE`/`DISABLE` και επιλογές.
- `GRANT`/`REVOKE`, `TRUNCATE`, `COMMENT ON`, `LISTEN`/`NOTIFY`.
- Ασφάλεια στο επίπεδο γραμμής: `ALTER TABLE ... ENABLE/FORCE/DISABLE ROW LEVEL SECURITY`, `CREATE/ALTER/DROP POLICY`.
- `CREATE/DROP TRIGGER`, `CREATE FUNCTION/PROCEDURE ... LANGUAGE sql`.

Έλεγχος και διαγνωστικά:

- `BEGIN`/`START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE`, `ROLLBACK TO`.
- `PREPARE`/`EXECUTE`/`DEALLOCATE`, `SET`/`SHOW`/`RESET`.
- `EXPLAIN` με επιλογές `ANALYZE`, `BUFFERS`, `VERBOSE`, `COSTS`, `SETTINGS`, `WAL`, `TIMING`, `SUMMARY`, `MEMORY`, `SERIALIZE [TEXT|BINARY]`, `TIKV` και `FORMAT`, καθώς και `DO $$ ... $$`.
- Βοηθητικές εντολές: `VACUUM`, `ANALYZE`/`ANALYSE`, `CALL`, `REFRESH MATERIALIZED VIEW [CONCURRENTLY]`, `UNLISTEN`, `DISCARD`.

Οι εντολές PostgreSQL που δεν μοντελοποιούνται χωριστά (όπως η `REINDEX`) διατηρούνται ως `Stmt::Generic` μαζί με τη λέξη-κλειδί και το πεδίο τους, αφού επαληθευτεί η αντιστοίχιση παρενθέσεων· οι άκυρες εντολές που ξεκινούν με άγνωστη λέξη ή αριθμό απορρίπτονται ως σφάλμα.

Το πρωτόκολλο αναπαραγωγής κειμένου walsender αναλύεται μέσω ειδικού σημείου εισόδου που παρακάμπτει τον λεξιολόγο SQL και καλύπτει τα `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT` και `START_REPLICATION`.

## Διεπαφές

### Σημεία εισόδου

- `parse`: αναλύει πολλαπλές εντολές διαχωρισμένες με `;` και επιστρέφει ένα `Parsed` (που περιλαμβάνει ένα `AstArena` και μια λίστα `StmtId` ανώτατου επιπέδου).
- `parse_with`: αναλύει πολλαπλές εντολές σύμφωνα με το `ParseOpt`· μπορεί να μειώσει το όριο αναδρομικού βάθους.
- `parse_expression`: αναλύει μία έκφραση και επιστρέφει ένα arena και ένα `ExprAstId`.
- `parse_expression_with`: αναλύει μία έκφραση σύμφωνα με το `ParseOpt`.
- `parse_replication_cmd`: αναλύει εντολές αναπαραγωγής walsender και επιστρέφει ένα `ReplicationCmd`.
- `Lexer`: εξάγει `Token` ένα προς ένα.
- `lookup`: Αναζητά στον πίνακα λεξιλογίων κατά τη στιγμή της μεταγλώττισης.

### Δεξαμενές κόμβων

- `AstArena`: ενιαία δεξαμενή κόμβων και δεξαμενή συνδέσμων υποκόμβων· παρέχει τις μεθόδους `push`, `push_expr`, `push_stmt` και `push_list`.
- `StmtId`, `ExprAstId`, `NodeId`: διαχειριστές με δείκτες `u32`· το `Span` καταγράφει ένα εύρος byte.
- `NodeList`: συνεχές εύρος υποκόμβων· τα `list_slice` και `list_iter` δεν απαιτούν κατανομή μνήμης.
- `Stmt`: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Copy`, `Create`, `Alter`, `Drop`, `Grant`, `Truncate`, `Comment`, `Transaction`, `Prepare`, `Execute`, `Deallocate`, `Set`, `Show`, `Reset`, `Explain`, `Do`, `UseOrg`, `Vacuum`, `Analyze`, `Call`, `RefreshMaterializedView`, `Unlisten`, `Discard`, `Listen`, `Notify` και `Generic`.

### Εκφράσεις

- `Expr`: αναφορές στηλών, σταθερές, παράμετροι, μοναδιαίοι/δυαδικοί τελεστές, κατηγορήματα της οικογένειας `IS`, `BETWEEN`, `IN`, `LIKE`, `SIMILAR TO`, `OVERLAPS`, μετατροπές τύπου, δείκτες, επιλογή πεδίων, κλήσεις συναρτήσεων, `CASE`, πίνακες, κατασκευαστές γραμμών, υποερωτήματα, `EXISTS`, `COLLATE`, `AT TIME ZONE` και `DEFAULT`.
- `TypeName`: περιορισμένα ονόματα, τροποποιητές τύπου, διαστάσεις πινάκων και ο αναλυμένος `SqlType`.

### Διαγνωστικά

- `Error`: κατηγορία, μήνυμα, αριθμός γραμμής, αριθμός στήλης και μετατόπιση byte; το `sqlstate` επιστρέφει `42601`, `54001` ή `22025`; το `to_pg_diag` περιλαμβάνει πληροφορίες θέσης.
- Εάν η βαθύτητα εσοχής υπερβεί το `ParseOpt::max_depth` (προεπιλεγμένη τιμή 192; η μηδενική τιμή επαναφέρει την προεπιλεγμένη), επιστρέφεται το `stack depth limit exceeded`.

## Πύλη παλινδρόμησης

Οι δοκιμές ενοποίησης φορτώνουν όλα τα δοκιμαστικά σύνολα πρώτου επιπέδου από το `tool/pg_manifest.json` και αναλύουν διαδοχικά κάθε εντολή στο `pg/src/test/regress/sql`.

Παραλείπονται μόνο τα αρνητικά παραδείγματα που επισημαίνονται ως σφάλματα στο `expected`, καθώς και τα αποσπάσματα fixture που δεν αποστέλλονται ποτέ στον διακομιστή (όπως η διεύρυνση μεταβλητών του psql (`:name`) και οι εντολές διαχείρισης του buffer ερωτημάτων `\p`/`\r`); όλες οι υπόλοιπες εντολές πρώτου επιπέδου πρέπει να περνούν την ανάλυση, με μηδενικές αποτυχίες.
