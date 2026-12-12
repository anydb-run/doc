# anydb_expr

Jezgro čistog izračunavanja skalarne ekspresije za anydb.

Ekspresije se kompaju u ravni isecak `ExprIr`, ista IR istovremeno pokreće evaluaciju jednog reda bez alokacije i kolonarnu mikro-batch evaluaciju na osnovu `fearless_simd`. Ugrađene funkcije pokrivaju uobičajene skalare, proširene cele brojeve i JSONB u PostgreSQL 19.

Ne zavisi od parsera, kataloga ni storage engine-a, može da radi offline bez veze sa bazom podataka.

## Korišćenje

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantna ekspresija: 2 + 3, direktno reziduje u read-only segmentu.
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

// Supto konstanti vrši se u fazi kompilacije.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Evaluacija jednog reda: vrednosti koluna obezbeđuje kontekst evaluacije.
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

// Kolonarna evaluacija: ista IR filtrira mikro-batch i ažurira vektor selekcije.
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

Potpuni primer pogledajte u `examples/expr.rs`.

## Funkcionalnosti

Podrazumevano nijedna dijalekt funkcija nije uključena, kompajlira se samo skalarno jezgro nezavisno od dijalekta i PostgreSQL semantika.

- `pg`: PostgreSQL semantika i odluka o pushdown-u.
- `mariadb`: MariaDB aritmetika, `ENUM`/`SET`, `YEAR`, vektorska tekstna konverzija, JSON i `MATCH AGAINST` modul.
- `oracle`: Oracle specifične funkcije, uključujući `NVL`, `DECODE`, `TO_CHAR`, datumske i regex granke.

Svaki gornji nivo crate-a aktivira samo dijalekt koju zaista evaluira, zbog čega Valkey i control-plane buildovi ne kompajliraju SQL dijalekt ekspresije.

## Interfejs

- `ExprIr`, `ExprId`, `ExprNode`: ravno drvo ekspresija, čvorovi i parametri podeljeni u dva isecaka, podržava `'static const` konstante i kompajliranje konstanti.
- `EvalCtx`, `eval_row`: evaluacija jednog reda, koristi fiksni stack frame za iterativno izvršavanje, aritmetika i poređenje ne alociraju.
- `eval_batch`, `eval_batch_project`: kolonarna mikro-batch evaluacija, filtriranje i `int4` aritmetička projekcija idu preko SIMD-a, ažurira `SelVec`, rezultat je konzistentan sa evaluacijom jednog reda.
- `can_cast`, `type_class`: matrica konverzije u fazi kompilacije, razlikuje implicitnu, asignment i eksplicitnu.
- `FuncId`, `FUNC_BY_NAME`: registar ugrađenih funkcija sa `phf` perfektom haršovanjem.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV pushdown semantička odluka, memoizovana po zajedničkim pod-ekspresijama `ExprIr`, složenost `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statični tipovi koluna i parametara, preciznost `numeric` i pravila poređenja teksta.

## Ugrađene funkcije

- String: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`, pretraga podstringa bazirana na `memchr::memmem`.
- Redovni izrazi: samo korisnički regex operatori i `regexp_*` funkcije koriste `regex` i `fancy-regex`.
- Vreme i UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, kao i `uuidv4`, `uuidv7`.
- JSONB: funkcije za `->`, `->>`, `#>`, `#>>`, `@>`, `?`, bazirane na `sonic-rs`.
- Matematika i hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` itd.
- Vektori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`, mikro-jezgro konzistentno sa TiKV `VectorFloat32`.
- Prošireni celobrojni `i8` do `u128` proveru overflow-a i deljenja sa nulom delegiraju `anydb_int`.

## TiKV pushdown

- `ExactPushable`: semantički ekvivalentni operatori: trovalna logika, `IS NULL`, poređenje celih brojeva i fiksnog dužine binarnih vrednosti, `vec_l2_norm` i `vec_dims`.
- `GuardPushable`: zahteva dokaz uslova na eksekucionom nivou pre pushdown-a. Floting-point operatori zahtevaju da operandi i rezultat budu konačni; celo-brojno deljenje zahteva da delilac ne bude nula i da količnik ne pretera; vektorska distanca zahteva da `f32` akumulator ne pretera; kosinusna distanca dodatno zahteva nenult vektor; `numeric` zahteva preciznost do 38.
- `LocalOnly`: floting-point u celo-brojno, neograničeni ili preko 38-digit `numeric`, regex `~`/`~*`, ne-C kolokacije, `JSONB` i `INET` – operatori koji se ne mogu održati konzistentno sa TiKV, kao i `Int128`/`Uint128`/`Uuid` literali i nezamenjeni parametri koje TiPB kompajler ne može da realizuje.

## Semantika

- Trovalna logika: `AND`, `OR` short-circuit; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` konzistentno sa PostgreSQL.
- Overflow vraća `22003`, deljenje sa nulom vraća `22012`.
- Batch filtriranje zadržava samo redove sa rezultatom `TRUE`, postojeći vektor selekcije kombinuje se bit-po-bit presekom.
