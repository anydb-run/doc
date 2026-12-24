# anydb_expr

Kernelul de expresii scalare pentru calcul pur al anydb.

Expresia este compilată într-o secvență plană de `ExprIr`; aceeași reprezentare intermediară alimentează atât evaluarea pe o singură linie, fără alocări, cât și evaluarea pe micro-loturi în stil coloană, bazată pe `fearless_simd`. Funcțiile încorporate acoperă funcțiile scalare comune din PostgreSQL 19, numerele întregi extinse și JSONB.

Nu depinde de parser, de catalog sau de motorul de stocare; poate rula offline, fără o conexiune la baza de date.

## Utilizare

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expresie constantă: 2 + 3, stocată direct în secțiunea doar-citire.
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

// Reducerea constantelor are loc la compilare.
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

// Evaluare în stil coloană: aceeași reprezentare intermediară filtrează micro-loturile și actualizează vectorul de selecție.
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

Pentru un exemplu complet, consultați `examples/expr.rs`.

## Funcționalități

În mod implicit, nu este activată nicio trăsătură de dialect; se compilează doar nucleele scalare independente de dialect și semantica PostgreSQL.

- `pg`: Semantica PostgreSQL și determinarea pushdown.
- `mariadb`: Aritmetica MariaDB, `ENUM`/`SET`, `YEAR`, conversii de text vectorial, JSON și modulul `MATCH AGAINST`.
- `oracle`: Funcții specifice Oracle, inclusiv `NVL`, `DECODE`, `TO_CHAR`, ramificări pentru date și expresii regulate.

Fiecare crate din amonte activează doar dialectul pe care îl evaluează efectiv; prin urmare, build-urile Valkey și control plane nu compilează expresii SQL de dialect.

## Interfețe

- `ExprIr`, `ExprId`, `ExprNode`: Un arbore de expresii plan, în care nodurile și parametrii sunt stocați în două secvențe separate, permițând constante `'static const` și reducerea la compilare.
- `EvalCtx`, `eval_row`: Evaluare pe o singură linie, executată iterativ pe un cadru de stivă fix; operațiile aritmetice și de comparație nu alocă memorie.
- `eval_batch`, `eval_batch_project`: Evaluare pe micro-loturi în stil coloană; filtrarea și proiecția aritmetică `int4` folosesc SIMD, actualizează `SelVec` și generează rezultate consistente cu evaluarea pe o singură linie.
- `can_cast`, `type_class`: O matrice de conversie la compilare, folosită pentru a distinge între conversiile implicite, cele de atribuire și cele explicite.
- `FuncId`, `FUNC_BY_NAME`: Un registru de funcții încorporate care folosește hashing perfect `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Determineri pentru semantica de pushdown TiKV, care memorează subexpresiile comune din `ExprIr`, cu complexitate `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Tipuri statice pentru coloane și parametri, precizie `numeric` și reguli de sortare a textului.

## Funcții integrate

- Șiruri de caractere: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; căutarea de subșiruri este asigurată de `memchr::memmem`.
- Expresii regulate: Doar operatorii regex definiți de utilizator și funcțiile `regexp_*` folosesc `regex` și `fancy-regex`.
- Dată și UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, precum și `uuidv4` și `uuidv7`.
- JSONB: Funcții corespunzătoare `->`, `->>`, `#>`, `#>>`, `@>` și `?`, asigurate de `sonic-rs`.
- Matematică și hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` etc.
- Vectori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; micro-nucleul este compatibil cu `VectorFloat32` din TiKV.
- Verificările de depășire și de împărțire la zero pentru numerele întregi extinse (de la `i8` la `u128`) sunt delegate lui `anydb_int`.

## Pushdown TiKV

- `ExactPushable`: Operatori cu semantică complet echivalentă cu TiKV, inclusiv logica cu trei valori, `IS NULL`, comparații între numere întregi și binare de lungime fixă, `vec_l2_norm` și `vec_dims`.
- `GuardPushable`: Pot fi propuși în TiKV doar după ce stratul de execuție demonstrează că sunt îndeplinite condițiile necesare. Operatorii cu virgulă mobilă necesită ca operanzii și rezultatul să fie valori finite; împărțirea întreagă necesită ca divizorul să fie nenul și câtul să nu depășească; operatorii de distanță vectorială necesită ca acumularea `f32` să nu depășească; distanța cosinus necesită, de asemenea, ca vectorii să fie nenuli; `numeric` necesită precizie de cel mult 38 de cifre.
- `LocalOnly`: Operatori care nu pot menține o semantică consistentă cu TiKV, cum ar fi conversia de la virgulă mobilă la întreg, valori `numeric` nelimitate sau cu peste 38 de cifre, operatorii de expresii regulate `~`/`~*`, reguli de sortare care nu sunt C, `JSONB` și `INET`, precum și literele `Int128`/`Uint128`/`Uuid` și parametrii neramplațați pe care compilatorul TiPB nu îi poate genera.

## Semantica

- Logică cu trei valori: `AND` și `OR` suportă evaluarea scurtă (short-circuit); `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` și `NULLIF` respectă semantica PostgreSQL.
- Depășirea returnează `22003`; împărțirea la zero returnează `22012`.
- Filtrarea pe loturi păstrează doar rândurile al căror rezultat este `TRUE`; vectorul de selecție existent este supus unei operații AND pe biți.
