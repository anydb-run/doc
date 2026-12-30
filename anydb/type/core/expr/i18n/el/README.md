# anydb_expr

Ο πυρήνας εκφράσεων σκαλαρίων καθαρού υπολογισμού του anydb.

Οι εκφράσεις μεταφράζονται σε ισοπέδωτους τομείς `ExprIr`· η ίδια ενδιάμεση παράσταση οδηγεί τόσο την εκτίμηση μονής γραμμής χωρίς αποδόμηση μνήμης, όσο και την εκτίμηση μικροπαρτιδίων στήλης βασισμένη στο `fearless_simd`. Οι ενσωματωμένες συναρτήσεις καλύπτουν συνηθισμένα σκαλαρ PostgreSQL 19, επεκτεθειμένους ακέραιους και JSONB.

Δεν εξαρτάται από αναλυτή, κατάλογο ή μηχανή αποθήκευσης και μπορεί να εκτελείται εκτός σύνδεσης χωρίς σύνδεση σε βάση δεδομένων.

## Χρήση

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Σταθερή έκφραση: 2 + 3, που διαμένει άμεσα σε τμήμα μόνο-για-ανάγνωση.
const SUM_NODE_LI: &[ExprNode] = &[
  ExprNode::Int4(2),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
const SUM: ExprIr<'static> = ExprIr::from_node_li(SUM_NODE_LI);

// Η απλοποίηση σταθερών ολοκληρώνεται κατά τη μεταγλώττιση.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Αξιολόγηση μίας γραμμής: οι τιμές των στηλών παρέχονται από το πλαίσιο αξιολόγησης.
const ROW_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(3),
  ExprNode::Binary {
    op: BinaryOp::Add,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let row = [Datum::Int4(7)];
let ctx = EvalCtx::new(&row, &[]);
let row_expr = ExprIr::from_node_li(ROW_NODE_LI);
assert_eq!(eval_row(&row_expr, ExprId(2), &ctx)?, Datum::Int4(10));

// Εκτίμηση στήλης: η ίδια ενδιάμεση παράσταση φιλτράρει μικροπαρτίδια και ενημερώνει το διάνυσμα επιλογής.
const FILTER_NODE_LI: &[ExprNode] = &[
  ExprNode::Column(0),
  ExprNode::Int4(5),
  ExprNode::Binary {
    op: BinaryOp::Gt,
    left: ExprId(0),
    right: ExprId(1),
  },
];
let mut batch = BatchChunk::new(&[SqlType::Int4])?;
batch.push_row(&[Datum::Int4(3)])?;
batch.push_row(&[Datum::Int4(9)])?;
batch.push_row(&[Datum::Null])?;

let filter = ExprIr::from_node_li(FILTER_NODE_LI);
eval_batch(&filter, ExprId(2), &mut batch, &[])?;
assert_eq!(batch.selected().collect::<Vec<_>>(), vec![1]);
# Ok::<(), anydb_expr::Error>(())
```

Για πλήρες παράδειγμα, δείτε το `examples/expr.rs`.

## Χαρακτηριστικά

Καμία διαλεκτική λειτουργικότητα δεν ενεργοποιείται από προεπιλογή· μεταγλωττίζονται μόνο σκαλαρ πυρήνες ανεξάρτητοι από διάλεκτο και σημασιολογία PostgreSQL.

- `pg`: Σημασιολογία PostgreSQL και κρίση pushdown.
- `mariadb`: Αριθμητική MariaDB, `ENUM`/`SET`, `YEAR`, μετατροπή διανυσμάτων σε κείμενο, JSON και `MATCH AGAINST` module.
- `oracle`: Συναρτήσεις αποκλειστικά της Oracle, συμπεριλαμβανομένων `NVL`, `DECODE`, `TO_CHAR`, κλάδων ημερομηνιών και κανονικών εκφράσεων.

Κάθε upstream crate ενεργοποιεί μόνο τη διάλεκτο που εκτιμά πραγματικά· συνεπώς οι build Valkey και control plane δεν μεταγλωττίζουν διαλεκτικές εκφράσεις SQL.

## Διεπαφές

- `ExprIr`, `ExprId`, `ExprNode`: ισοπέδωτο δέντρο εκφράσεων, όπου κόμβοι και παράμετροι αποθηκεύονται σε δύο ανεξάρτητους τομείς, με υποστήριξη `'static const` σταθερών και απλοποίησης σταθερών κατά τη μεταγλώττιση.
- `EvalCtx`, `eval_row`: εκτίμηση μονής γραμμής με επαναληπτική εκτέλεση σε σταθερό πλαίσιο stack· αριθμητικές και συγκριτικές πράξεις χωρίς αποδόμηση μνήμης.
- `eval_batch`, `eval_batch_project`: εκτίμηση μικροπαρτιδίων στήλης· η φίλτρανση και η αριθμητική προβολή `int4` χρησιμοποιούν SIMD, ενημερώνουν το `SelVec` και παράγουν αποτελέσματα συμβατά με την εκτίμηση μονής γραμμής.
- `can_cast`, `type_class`: μήτρα μετατροπών κατά τη μεταγλώττιση, που διακρίνει αυτόματες, μετατροπές ανάθεσης και ρητές μετατροπές.
- `FuncId`, `FUNC_BY_NAME`: μητρώο ενσωματωμένων συναρτήσεων με τέλειο hash της `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: κριτήρια σημασιολογίας pushdown του TiKV, με μνημονοποίηση κοινών υποεκφράσεων στο `ExprIr`, πολυπλοκότητας `O(V + E)`.
- `SchemaHint`, `ColumnHint`: στατικοί τύποι στήλων και παραμέτρων, ακρίβεια `numeric` και collation κειμένου.

## Ενσωματωμένες συναρτήσεις

- Κείμενο: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`· η αναζήτηση υποκείμενου υποστηρίζεται από το `memchr::memmem`.
- Κανονικές εκφράσεις: μόνο οι regex τελεστές που ορίζονται από τον χρήστη και οι συναρτήσεις `regexp_*` χρησιμοποιούν `regex` και `fancy-regex`.
- Χρόνος και UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, καθώς και `uuidv4` και `uuidv7`.
- JSONB: συναρτήσεις που αντιστοιχούν στα `->`, `->>`, `#>`, `#>>`, `@>` και `?`, υποστηριζόμενες από το `sonic-rs`.
- Αριθμητική και hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` κ.ά.
- Διάνυσμα: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`· τα μικρο-κernels είναι συμβατά με το `VectorFloat32` του TiKV.
- Οι έλεγχοι υπέρβασης και διαίρεσης διά μηδέν για επεκτεθειμένους ακέραιους (`i8` έως `u128`) ανατέλλονται στο `anydb_int`.

## Pushdown στο TiKV

- `ExactPushable`: τελεστές πλήρως ισοδύναμοι σε σημασία με το TiKV, συμπεριλαμβανομένης της τρι-τιμής λογικής, `IS NULL`, συγκρίσεων ακεραίων και σταθερού μήκους διμεινικών, `vec_l2_norm` και `vec_dims`.
- `GuardPushable`: pushdown μόνο όταν το στρώμα εκτέλεσης επιβεβαιώσει ότι πληρούνται τα απαιτούμενα κριτήρια. Οι floating-point τελεστές απαιτούν πεπερασμένες τιμές τόσο στους επιμέρους όσο και στο αποτέλεσμα· η ακεραία διαίρεση απαιτεί μη μηδενικό διαιρέτη και χωρίς υπέρβαση στο πηλίκο· οι διανυσματικοί τελεστές απόστασης απαιτούν μη υπέρβαση στο `f32` άθροισμα· η απόσταση συνημιτόνου απαιτεί επίσης μη μηδενικό διάνυσμα· το `numeric` απαιτεί ακρίβεια έως 38 ψηφία.
- `LocalOnly`: τελεστές που δεν μπορούν να διατηρήσουν σημασιολογική συμβατότητα με το TiKV, όπως μετατροπή floating-point σε ακέραιο, `numeric` χωρίς όριο ή άνω των 38 ψηφίων, κανονικές εκφράσεις `~`/`~*`, μη-C collation, `JSONB` και `INET`, καθώς και `Int128`/`Uint128`/`Uuid` literals και μη-αντικαταστημένες παράμετροι που ο μεταγλωττής TiPB δεν μπορεί να παραγάγει.

## Σημασιολογία

- Τρι-τιμή λογική: οι `AND` και `OR` υποστηρίζουν εκτίμηση βραχυκκλυσμού (short-circuit)· τα `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` και `NULLIF` ακολουθούν τη σημασιολογία PostgreSQL.
- Η υπέρβαση επιστρέφει `22003`· η διαίρεση διά μηδέν επιστρέφει `22012`.
- Η μαζική φίλτρανση διατηρεί μόνο γραμμές με αποτέλεσμα `TRUE`· το υπαρχον διάνυσμα επιλογής υποβάλλεται σε bit-wise AND.
