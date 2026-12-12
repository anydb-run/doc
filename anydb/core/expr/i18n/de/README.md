# anydb_expr

Der rein rechnerische Kern für skalare Ausdrücke von anydb.

Ausdrücke werden in einen flachen Slice `ExprIr` kompiliert; dasselbe IR steuert sowohl die nullallokierende Zeilenauswertung als auch die auf `fearless_simd` basierende spaltenweise Mikrochargen-Auswertung. Die mitgelieferten Funktionen decken die gängigen skalaren Funktionen von PostgreSQL 19 sowie erweiterte Ganzzahltypen und JSONB ab.

Ohne Abhängigkeit von Parser, Katalog und Speicher-Engine lässt sich der Kern ohne Datenbankverbindung offline ausführen.

## Verwendung

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstanter Ausdruck: 2 + 3, wird direkt im nur-lesbaren Segment abgelegt.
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

// Konstantenfaltung erfolgt zur Kompilierzeit.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Zeilenauswertung: Die Spaltenwerte werden vom Auswertungskontext bereitgestellt.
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

// Spaltenweise Auswertung: Dasselbe IR filtert Mikrochargen und aktualisiert den Selektionsvektor.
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

## Merkmale

Standardmäßig sind keine Dialektmerkmale aktiviert; es werden lediglich der dialektunabhängige skalare Kern und die PostgreSQL-Semantik kompiliert.

- `pg`: PostgreSQL-Semantik und Pushdown-Entscheidung.
- `mariadb`: MariaDB-Arithmetik, `ENUM`/`SET`, `YEAR`, Vektor-zu-Text-Konvertierung, JSON sowie das `MATCH AGAINST`-Modul.
- `oracle`: Oracle-spezifische Funktionen, darunter `NVL`, `DECODE`, `TO_CHAR`, Datums- und reguläre-Ausdruck-Verzweigungen.

Jedes übergeordnete Crate aktiviert nur die Dialekte, die es tatsächlich auswertet; Valkey und Control-Plane-Builds kompilieren daher keine SQL-Dialekt-Ausdrücke.

## Schnittstellen

- `ExprIr`, `ExprId`, `ExprNode`: Flacher Ausdrucksbaum, bei dem Knoten und Parameter in zwei separaten Slices gespeichert werden. Unterstützt `'static const`-Konstanten und Kompilierzeit-Faltung.
- `EvalCtx`, `eval_row`: Zeilenauswertung mit iterativer Ausführung über einen festen Stackrahmen; Arithmetik und Vergleiche veranlassen keine Allokation.
- `eval_batch`, `eval_batch_project`: Spaltenweise Mikrochargen-Auswertung; Filterung und `int4`-Arithmetikprojektion laufen über SIMD, `SelVec` wird aktualisiert, das Ergebnis entspricht der Zeilenauswertung.
- `can_cast`, `type_class`: Kompilierzeit-Konversionsmatrix, die zwischen impliziten, Zuweisungs- und expliziten Konvertierungen unterscheidet.
- `FuncId`, `FUNC_BY_NAME`: Mit `phf` perfekt gehashte Register für integrierte Funktionen.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Bestimmung der TiKV-Pushdown-Semantik durch Memoisierung gemeinsamer Teilausdrücke in `ExprIr`; Komplexität `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Statische Typen von Spalten und Parametern, `numeric`-Präzision und Textsortierregeln.

## Eingebaute Funktionen

- Zeichenketten: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; die Teilstringsuche basiert auf `memchr::memmem`.
- Regulaire Ausdrücke: Nur Benutzeregularausdruck-Operatoren und `regexp_*`-Funktionen verwenden `regex` und `fancy-regex`.
- Zeit und UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` sowie `uuidv4`, `uuidv7`.
- JSONB: Funktionen für `->`, `->>`, `#>`, `#>>`, `@>`, `?`; basiert auf `sonic-rs`.
- Mathematik und Hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` usw.
- Vektoren: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; der Mikrokernel entspricht TiKV `VectorFloat32`.
- Überlauf- und Division-durch-Null-Prüfungen für die erweiterten Ganzzahltypen `i8` bis `u128` werden an `anydb_int` delegiert.

## TiKV-Pushdown

- `ExactPushable`: Operatoren mit vollständiger semantischer Äquivalenz, z. B. Dreiwertlogik, `IS NULL`, Ganzzahl- und Festlängen-Binärvergleiche, `vec_l2_norm` und `vec_dims`.
- `GuardPushable`: Darf erst nach Nachweis der Bedingungen durch die Ausführungsebene heruntergeschoben werden. Gleitkommaoperatoren erfordern endliche Operanden und Ergebnisse; Ganzzahldivision verlangt einen von null verschiedenen Divisor und keinen Überlauf des Quotienten; Vektorabstände erfordern, dass die `f32`-Summation nicht überläuft; Kosinusabstand verlangt zusätzlich einen von null verschiedenen Vektor; `numeric` erfordert eine Präzision von maximal 38.
- `LocalOnly`: Operatoren, die nicht mit TiKV konsistent gehalten werden können, z. B. Umrundung von Gleitkomma zu Ganzzahl, unbeschränkte oder über 38-stellige `numeric`-Werte, reguläre Ausdrücke `~`/`~*`, nicht-C-Kollationen, `JSONB` und `INET`; außerdem `Int128`/`Uint128`/`Uuid`-Literalwerte und nicht ersetzte Parameter, die der TiPB-Compiler nicht abbilden kann.

## Semantik

- Dreiwertlogik: `AND` und `OR` mit Kurzschlussauswertung; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` entsprechen dem Verhalten von PostgreSQL.
- Überlauf liefert `22003`, Division durch null liefert `22012`.
- Batchfilterung behält nur Zeilen mit dem Ergebnis `TRUE` bei; bestehende Selektionsvektoren werden bitweise durch UND verknüpft.
