# anydb_expr

Kernelul de expresii scalare pentru calcul pur al anydb.

Expresiile sunt compilate într-o secțiune plată de `ExprIr`; același IR alimentează atât evaluarea pe un singur rând fără alocare de memorie, cât și evaluarea coloanară pe micro-loturi bazată pe `fearless_simd`. Funcțiile încorporate acoperă funcții scalare comune din PostgreSQL 19, numere întregi extinse și JSONB.

Nu depinde de un parser, catalog sau motor de stocare și poate rula offline, fără o conexiune la o bază de date.

## Utilizare

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expresie constantă: 2 + 3, stocată direct în segmentul de tip read-only.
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

// Împăturirea constantelor este finalizată la momentul compilării.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Evaluare pe un singur rând: valorile coloanelor sunt furnizate de contextul de evaluare.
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

// Evaluare coloanară: același IR filtrează un micro-lot și actualizează vectorul de selecție.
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

Consultați `examples/expr.rs` pentru un exemplu complet.

## Funcționalități

În mod implicit, nu sunt activate funcționalități specifice niciunui dialect; sunt compilate doar kernelul scalar agnostic față de dialect și semantica PostgreSQL.

- `pg`: Semantica PostgreSQL și determinarea pushdown-ului.
- `mariadb`: Aritmetica MariaDB, `ENUM`/`SET`, `YEAR`, conversia textului vectorial, JSON și modulul `MATCH AGAINST`.
- `oracle`: Funcții specifice Oracle, inclusiv `NVL`, `DECODE`, `TO_CHAR`, ramuri pentru date și expresii regulate.

Fiecare crate din amonte activează doar dialectele pe care le evaluează efectiv; prin urmare, build-urile Valkey și control-plane nu compilează expresii de dialect SQL.

## Interfețe

- `ExprIr`, `ExprId`, `ExprNode`: un arbore de expresii plat, în care nodurile și argumentele sunt stocate în două felii separate, suportând constante `'static const` și pliere la compilare.
- `EvalCtx`, `eval_row`: evaluare pe un singur rând, executată iterativ pe un cadru de stivă fix; operațiile aritmetice și comparațiile nu efectuează alocări de memorie.
- `eval_batch`, `eval_batch_project`: evaluare pe micro-loturi coloanare; filtrarea și proiecțiile aritmetice `int4` utilizează SIMD, actualizează `SelVec` și produc rezultate consistente cu evaluarea pe un singur rând.
- `can_cast`, `type_class`: o matrice de conversie la compilare care distinge între conversii implicite, de atribuire și explicite.
- `FuncId`, `FUNC_BY_NAME`: un registru de funcții integrate care utilizează hashing perfect `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinare a semanticii de pushdown TiKV, memoizată pentru subexpresiile comune din `ExprIr`, cu complexitate `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tip static, precizie `numeric` și intercalare text pentru coloane și parametri.

## Funcții integrate

- Șiruri de caractere: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; căutarea de subșiruri se bazează pe `memchr::memmem`.
- Expresii regulate: doar operatorii regex definiți de utilizator și funcțiile `regexp_*` utilizează `regex` și `fancy-regex`.
- Dată și UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, precum și `uuidv4` și `uuidv7`.
- JSONB: funcții corespunzătoare operatorilor `->`, `->>`, `#>`, `#>>`, `@>` și `?`, bazate pe `sonic-rs`.
- Matematică și hashing: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` și altele.
- Vectori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; micro-nucleul este consistent cu `VectorFloat32` din TiKV.
- Verificările de overflow și de împărțire la zero pentru întregi extinse (`i8` până la `u128`) sunt delegate către `anydb_int`.

## Pushdown TiKV

- `ExactPushable`: operatori a căror semantică este pe deplin echivalentă cu cea din TiKV, inclusiv logica cu trei valori, `IS NULL`, comparații între întregi și binari de lungime fixă, `vec_l2_norm` și `vec_dims`.
- `GuardPushable`: poate fi împins doar după ce stratul de execuție demonstrează condițiile necesare. Operatorii în virgulă mobilă necesită ca operanzii și rezultatele să fie finite; împărțirea întreagă necesită un divizor nenul și un cât care nu depășește limita; operatorii de distanță vectorială necesită ca acumularea în `f32` să nu depășească limita; distanța cosinus necesită, în plus, vectori nenuli; `numeric` necesită o precizie care nu depășește 38 de cifre.
- `LocalOnly`: operatori care nu pot fi menținuți în concordanță cu TiKV, cum ar fi conversia din virgulă mobilă în întreg, valori `numeric` nelimitate sau cu peste 38 de cifre, regulile `~`/`~*`, interogările non-C, `JSONB` și `INET`, precum și literele `Int128`/`Uint128`/`Uuid` și parametrii neînlocuiți pe care compilatorul TiPB nu îi poate emite.

## Semantica

- Logica cu trei valori: `AND` și `OR` se opresc prematur; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` și `NULLIF` urmează semantica PostgreSQL.
- Depășirea limitei returnează `22003`; împărțirea la zero returnează `22012`.
- Filtrarea în lot păstrează doar rândurile al căror rezultat este `TRUE`; un vector de selecție existent este intersectat pe biți.
