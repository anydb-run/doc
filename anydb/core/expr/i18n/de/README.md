# anydb_expr

Der rein rechnerische Skalarexpressionskern von anydb.

Ausdrücke werden in einen flachen Slice von `ExprIr` kompiliert; dieselbe IR steuert sowohl die Single-Row-Auswertung ohne Allokation als auch die auf `fearless_simd` basierende spaltenorientierte Micro-Batch-Auswertung. Eingebaute Funktionen decken gängige PostgreSQL-19- Skalare, erweiterte Ganzzahltypen und JSONB ab.

Er hat keine Abhängigkeit von einem Parser, Katalog oder Speicherengine und kann offline ohne Datenbankverbindung ausgeführt werden.

## Verwendung

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantexpression: 2 + 3, liegt direkt im schreibgeschützten Segment.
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

// Die Konstantenfaltung wird zur Kompilierzeit abgeschlossen.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Single-Row-Auswertung: Die Spaltenwerte werden vom Auswertungskontext bereitgestellt.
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

// Spaltenorientierte Auswertung: Dieselbe IR filtert einen Micro-Batch und aktualisiert den Selektionsvektor.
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

Ein vollständiges Beispiel finden Sie in `examples/expr.rs`.

## Features

Standardmäßig sind keine Dialektfeatures aktiviert; nur der dialektunabhängige Skalarkern und die PostgreSQL-Semantik werden kompiliert.

- `pg`: PostgreSQL-Semantik und Pushdown-Bestimmung.
- `mariadb`: MariaDB-Arithmetik, `ENUM`/`SET`, `YEAR`, Vektortextkonvertierung, JSON und das `MATCH AGAINST`-Modul.
- `oracle`: Oracle-spezifische Funktionen, darunter `NVL`, `DECODE`, `TO_CHAR`, Datums- und reguläre-Ausdrucks-Verzweigungen.

Jedes Upstream-Crate aktiviert nur die Dialekte, die es tatsächlich auswertet; Valkey- und Control-Plane-Builds kompilieren daher keine SQL-Dialekt-Ausdrücke.

## Schnittstellen

- `ExprIr`, `ExprId`, `ExprNode`: ein flacher Ausdrucksbaum, in dem Knoten und Argumente in zwei separaten Slices gespeichert werden; unterstützt `'static const`-Konstanten und Kompilierzeit-Faltung.
- `EvalCtx`, `eval_row`: Einzelzeilen-Auswertung, die iterativ auf einem festen Stack-Frame ausgeführt wird; arithmetische Operationen und Vergleiche verursachen keine Allokationen.
- `eval_batch`, `eval_batch_project`: spaltenbasierte Mikro-Batch-Auswertung; Filterung und `int4`-Arithmetik-Projektionen nutzen SIMD, aktualisieren `SelVec` und liefern Ergebnisse, die mit der Einzelzeilen-Auswertung konsistent sind.
- `can_cast`, `type_class`: eine Kompilierzeit-Kastmatrix, die implizite, Zuweisungs- und explizite Kasts unterscheidet.
- `FuncId`, `FUNC_BY_NAME`: ein eingebautes Funktionsregister, das `phf`-Perfect-Hashing verwendet.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Bestimmung der TiKV-Pushdown-Semantik, memoisiert über gemeinsame Teilausdrücke in `ExprIr` mit einer Komplexität von `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statischer Typ, `numeric`-Präzision und Text-Kollationierung für Spalten und Parameter.

## Eingebaute Funktionen

- Zeichenketten: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; die Teilzeichenketten-Suche wird durch `memchr::memmem` unterstützt.
- Reguläre Ausdrücke: Nur benutzerdefinierte Regex-Operatoren und `regexp_*`-Funktionen verwenden `regex` und `fancy-regex`.
- Zeit und UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` sowie `uuidv4` und `uuidv7`.
- JSONB: Funktionen entsprechend `->`, `->>`, `#>`, `#>>`, `@>` und `?`, unterstützt durch `sonic-rs`.
- Mathematik und Hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` und weitere.
- Vektoren: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; der Mikro-Kernel ist mit dem TiKV-`VectorFloat32` konsistent.
- Überlauf- und Division-durch-Null-Prüfungen für erweiterte Ganzzahlen (`i8` bis `u128`) werden an `anydb_int` delegiert.

## TiKV-Pushdown

- `ExactPushable`: Operatoren, deren Semantik vollständig mit TiKV äquivalent ist, einschließlich dreiwertiger Logik, `IS NULL`, Ganzzahl- und Binärvergleiche fester Länge, `vec_l2_norm` und `vec_dims`.
- `GuardPushable`: nur nachweisbar, nachdem die Ausführungsebene die erforderlichen Bedingungen belegt hat. Gleitkommaoperatoren erfordern, dass Operanden und Ergebnisse endlich sind; ganzzahlige Division erfordert einen von Null verschiedenen Divisor und einen Quotienten, der nicht überläuft; Vektordistanzoperatoren erfordern, dass die `f32`-Akkumulation nicht überläuft; die Kosinusdistanz erfordert zusätzlich von Null verschiedene Vektoren; `numeric` erfordert eine Präzision, die 38 Ziffern nicht überschreitet.
- `LocalOnly`: Operatoren, die nicht mit TiKV konsistent gehalten werden können, wie z. B. die Umwandlung von Gleitkommazahlen in ganze Zahlen, unbegrenzte oder mehr als 38-stellige `numeric`-Werte, die Regex-Operatoren `~`/`~*`, Nicht-C-Kollationen, `JSONB` und `INET` sowie `Int128`/`Uint128`/`Uuid`-Literale und nicht ersetzte Parameter, die der TiPB-Compiler nicht ausgeben kann.

## Semantik

- Dreiwertige Logik: `AND` und `OR` werden per Kurzschlussauswertung ausgewertet; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` und `NULLIF` folgen der PostgreSQL-Semantik.
- Überlauf führt zu `22003`; Division durch Null führt zu `22012`.
- Die Batch-Filterung behält nur Zeilen bei, deren Ergebnis `TRUE` ist; ein vorhandener Selektionsvektor wird bitweise durchschnitten.
