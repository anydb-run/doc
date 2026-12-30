# anydb_expr

Der rein rechnerische Skalarexpressionskern von anydb.

Die Ausdrücke werden als flacher Slice von `ExprIr` kompiliert; dieselbe Zwischendarstellung steuert sowohl die nullallokierende Einzelzeilen-Auswertung als auch die auf `fearless_simd` basierende spaltenweise Mikrobatch-Auswertung. Die eingebauten Funktionen decken gängige skalare PostgreSQL-19-Operationen, erweiterte Ganzzahlen und JSONB ab.

Es ist weder vom Parser noch vom Katalog oder der Storage-Engine abhängig und kann ohne Datenbankverbindung offline ausgeführt werden.

## Verwendung

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstanter Ausdruck: 2 + 3, wird direkt im schreibgeschützten Segment abgelegt.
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

// Die Konstantenfaltung erfolgt zur Kompilierzeit.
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

// Spaltenweise Auswertung: Dieselbe Zwischendarstellung filtert die MikroBatches und aktualisiert den Selektionsvektor.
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

Ein vollständiges Beispiel finden Sie unter `examples/expr.rs`.

## Features

Standardmäßig sind keine Dialekt-Features aktiviert; es werden lediglich dialektunabhängige skalare Kerne und die PostgreSQL-Semantik kompiliert.

- `pg`: PostgreSQL-Semantik und Pushdown-Bestimmung.
- `mariadb`: MariaDB-Arithmetik, `ENUM`/`SET`, `YEAR`, Vektor-Textkonvertierung, JSON sowie das `MATCH AGAINST`-Modul.
- `oracle`: Oracle-spezifische Funktionen, darunter `NVL`, `DECODE`, `TO_CHAR`, Datums- und reguläre-Ausdruck-Verzweigungen.

Jedes Upstream-Crate aktiviert nur den Dialekt, den es tatsächlich auswertet; Valkey- und Control-Plane-Builds kompilieren daher keine SQL-Dialekt-Ausdrücke.

## Schnittstellen

- `ExprIr`, `ExprId`, `ExprNode`: Ein flacher Expressionsbaum, in dem Knoten und Parameter in zwei separaten Slices gespeichert werden; unterstützt `'static const`-Konstanten und Kompilierzeit-Faltung.
- `EvalCtx`, `eval_row`: Einzelzeilen-Auswertung durch iterative Ausführung auf einem festen Stack-Frame; arithmetische und Vergleichsoperationen allozieren keinen Speicher.
- `eval_batch`, `eval_batch_project`: Spaltenweise Mikrobatch-Auswertung; Filterung und `int4`-Arithmetikprojektion nutzen SIMD, aktualisieren `SelVec` und erzeugen mit der Einzelzeilen-Auswertung konsistente Ergebnisse.
- `can_cast`, `type_class`: Eine zur Kompilierzeit erzeugte Konvertierungsmatrix zur Unterscheidung von impliziten, Zuweisungs- und expliziten Konvertierungen.
- `FuncId`, `FUNC_BY_NAME`: Registry eingebauter Funktionen mittels `phf`-Perfect-Hashing.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Bestimmung der TiKV-Pushdown-Semantik; Memoisierung gemeinsamer Teilausdrücke in `ExprIr` mit einer Komplexität von `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statische Typen von Spalten und Parametern, die Genauigkeit von `numeric` sowie Textkollationsregeln.

## Eingebaute Funktionen

- Zeichenketten: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; die Teilzeichenkettsuche wird durch `memchr::memmem` bereitgestellt.
- Reguläre Ausdrücke: Nur benutzerdefinierte Regex-Operatoren und `regexp_*`-Funktionen verwenden `regex` und `fancy-regex`.
- Zeit und UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` sowie `uuidv4` und `uuidv7`.
- JSONB: Funktionen für `->`, `->>`, `#>`, `#>>`, `@>` und `?`, bereitgestellt durch `sonic-rs`.
- Mathematik und Hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` usw.
- Vektoren: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; das Mikrokern-Modell entspricht dem `VectorFloat32` von TiKV.
- Überlauf- und Division-durch-Null-Prüfungen für erweiterte Ganzzahlen (`i8` bis `u128`) werden an `anydb_int` delegiert.

## TiKV-Pushdown

- `ExactPushable`: Operatoren mit einer Semantik, die vollständig mit TiKV äquivalent ist, einschließlich Dreiwertlogik, `IS NULL`, Ganzzahl- und Festlängen-Binärvergleiche, `vec_l2_norm` sowie `vec_dims`.
- `GuardPushable`: Ein Pushdown ist erst nachweisbar, wenn die Ausführungsebene bestätigt, dass die erforderlichen Bedingungen erfüllt sind. Gleitkommaoperatoren erfordern, dass Operanden und Ergebnis endlich sind; bei der Ganzzahldivision muss der Divisor ungleich null sein und der Quotient darf nicht überlaufen; bei Vektordistanzoperatoren darf die `f32`-Akkumulation nicht überlaufen; bei der Kosinusdistanz müssen die Vektoren zusätzlich ungleich null sein; bei `numeric` darf die Genauigkeit 38 Stellen nicht überschreiten.
- `LocalOnly`: Operatoren, die keine semantische Konsistenz mit TiKV gewährleisten können, wie z. B. die Umwandlung von Gleitkomma- in Ganzzahlen, unbeschränkte oder mehr als 38 Stellen umfassende `numeric`-Werte, die regulären Ausdrücke `~`/`~*`, Kollationen abweichend von der C-Kollation, `JSONB` und `INET` sowie `Int128`/`Uint128`/`Uuid`-Literals und nicht ersetzte Parameter, die der TiPB-Compiler nicht generieren kann.

## Semantik

- Dreiwertlogik: `AND` und `OR` unterstützen Short-Circuit-Evaluation; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` und `NULLIF` folgen der PostgreSQL-Semantik.
- Überlauf liefert `22003`; Division durch null liefert `22012`.
- Die Stapelfilterung behält nur Zeilen bei, deren Ergebnis `TRUE` ist; vorhandene Auswahlvektoren werden per bitweiser UND-Verknüpfung kombiniert.
