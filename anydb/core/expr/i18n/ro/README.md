# anydb_expr

Nucleul de expresii scalare pur computaționale al anydb.

Expresiile sunt compilate într-o secvență plată `ExprIr`; același IR alimentează simultan evaluarea pe o singură linie fără alocări și evaluarea pe micro-loturi pe coloane, bazată pe `fearless_simd`. Funcțiile integrate acoperă funcțiile scalare frecvent utilizate în PostgreSQL 19, tipurile întregi extinse și JSONB.

Nu depinde de parser, de catalog sau de motorul de stocare; poate rula offline, fără o conexiune la baza de date.

## Utilizare

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expresie constantă: 2 + 3, rezidă direct în secțiunea read-only.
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

// Reducerea la constantă se finalizează în timpul compilării.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Evaluare pe o singură linie: valorile coloanelor sunt furnizate de contextul de evaluare.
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

// Evaluare pe coloane: același IR filtrează micro-loturile și actualizează vectorul de selecție.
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

Exemplul complet se află în `examples/expr.rs`.

## Caracteristici

În mod implicit, nu este activată nicio caracteristică specifică dialectului; se compilează doar nucleul scalar independent de dialect și semantica PostgreSQL.

- `pg`: Semantica PostgreSQL și determinarea deducerii.
- `mariadb`: Aritmetica MariaDB, `ENUM`/`SET`, `YEAR`, conversia text-vector, JSON și modulul `MATCH AGAINST`.
- `oracle`: Funcții specifice Oracle, inclusiv `NVL`, `DECODE`, `TO_CHAR`, date și ramificări regulate.

Fiecare crate de nivel superior activează doar dialectul pe care îl evaluează efectiv; prin urmare, build-urile Valkey și ale planului de control nu compilează expresii de dialect SQL.

## Interfețe

- `ExprIr`, `ExprId`, `ExprNode`: Arbore de expresii plat, cu nodurile și parametrii stocați separat în două secvențe; suportă constante `'static const` și reducere la compilare.
- `EvalCtx`, `eval_row`: Evaluare pe o singură linie, executată iterativ cu un cadru de stivă fix; operațiile aritmetice și de comparație nu alocă memorie.
- `eval_batch`, `eval_batch_project`: Evaluare pe micro-loturi pe coloane; filtrarea și proiecția aritmetică `int4` folosesc SIMD, actualizând `SelVec`; rezultatul este identic cu cel al evaluării pe o singură linie.
- `can_cast`, `type_class`: Matrice de conversie la compilare, care distinge între conversii implicite, de atribuire și explicite.
- `FuncId`, `FUNC_BY_NAME`: Registrul de funcții integrate bazat pe hash perfect `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Determinarea semanticii de deducere TiKV, cu memorare pe subexpresii comune din `ExprIr`; complexitate `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Tipuri statice pentru coloane și parametri, precizia `numeric` și regulile de sortare a textului.

## Funcții integrate

- Șiruri de caractere: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; căutarea de subșiruri se bazează pe `memchr::memmem`.
- Expresii regulate: Doar operatorul regulat definit de utilizator și funcțiile `regexp_*` folosesc `regex` și `fancy-regex`.
- Timp și UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, precum și `uuidv4`, `uuidv7`.
- JSONB: Funcțiile corespunzătoare `->`, `->>`, `#>`, `#>>`, `@>`, `?`, bazate pe `sonic-rs`.
- Matematică și hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` etc.
- Vectori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; micro-nucleul este compatibil cu `VectorFloat32` din TiKV.
- Verificările de depășire și de împărțire la zero pentru tipurile întregi extinse de la `i8` la `u128` sunt delegate lui `anydb_int`.

## Deducere TiKV

- `ExactPushable`: Operatori cu semantică complet echivalentă: logică ternară, `IS NULL`, comparații între întregi și binare de lungime fixă, `vec_l2_norm` și `vec_dims`.
- `GuardPushable`: Pot fi deduse doar după ce stratul de execuție demonstrează condițiile necesare. Operatorii în virgulă mobilă necesită ca operanzii și rezultatul să fie finiti; împărțirea între întregi necesită ca divizorul să fie nenul și câtul să nu depășească; distanțele vectoriale necesită ca acumularea `f32` să nu depășească; distanța cosinus necesită, de asemenea, vectori nenuli; `numeric` necesită ca precizia să nu depășească 38.
- `LocalOnly`: Operatori care nu pot menține coerența cu TiKV: conversia din virgulă mobilă în întreg, `numeric` nelimitat sau cu peste 38 de biți, `~`/`~*` pentru expresii regulate, reguli de sortare non-C, `JSONB` și `INET`, precum și literele `Int128`/`Uint128`/`Uuid` și parametrii neremplațați pe care compilatorul TiPB nu îi poate implementa.

## Semantică

- Logică ternară: `AND` și `OR` scurtează evaluarea; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` sunt consistente cu PostgreSQL.
- Depășirea returnează `22003`, iar împărțirea la zero returnează `22012`.
- Filtrarea în lot păstrează doar rândurile al căror rezultat este `TRUE`; vectorul de selecție existent este intersectat pe biți.
