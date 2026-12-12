# anydb_expr

Jezgra za izračunavanje skalarne izraze u anydb-u.

Izrazi se kompiliraju u ravan rezanj `ExprIr`, a isti IR upravlja i evaluacijom u jednom retku bez dodjele memorije i mikrobatch evaluacijom po stupcima na temelju `fearless_simd`. Ugrađene funkcije obuhvaćaju uobičajene skalarne funkcije PostgreSQLa 19, proširene cijele brojeve i JSONB.

Ne ovisi o parseru, katalogu ni mehanizmu pohrane, pa se može izvoditi izvan mreže bez veze s bazom podataka.

## Korištenje

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantni izraz: 2 + 3, izravno smješten u odjeljak samo za čitanje.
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

// Konstantno skraćivanje dovršava se tijekom kompilacije.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Evaluacija po retku: vrijednosti stupaca pruža kontekst evaluacije.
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

// Evaluacija po stupcima: isti IR filtrira mikrobatche i ažurira vektor selekcije.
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

Potpuni primjer nalazi se u `examples/expr.rs`.

## Značajke

Zadanice se ne uključuje nijedna značajka dijalekta; kompiliraju se samo skalarne jezgre neovisne o dijalektu i semantika PostgreSQLa.

- `pg`: semantika PostgreSQLa i odlučivanje o pushdownu.
- `mariadb`: aritmetika MariaDB-a, `ENUM`/`SET`, `YEAR`, pretvorbe vektorskih tekstualnih podataka, JSON i modul `MATCH AGAINST`.
- `oracle`: Oracleove posebne funkcije, uključujući `NVL`, `DECODE`, `TO_CHAR`, datume i grananje regularnih izraza.

Svaki viši crate uključuje samo dijalekt koji doista evaluira, pa Valkey i kontrolna ravnina stoga ne kompiliraju izraze SQL dijalekta.

## Sučelja

- `ExprIr`, `ExprId`, `ExprNode`: ravno stablo izraza, pri čemu su čvorovi i parametri pohranjeni u zasebna reznja; podržavaju se konstante `'static const` i skraćivanje tijekom kompilacije.
- `EvalCtx`, `eval_row`: evaluacija po retku, koja iterativno izvršava operacije uz fiksni stekni okvir; aritmetika i usporedbe ne zahtijevaju dodjelu memorije.
- `eval_batch`, `eval_batch_project`: mikrobatch evaluacija po stupcima; filtriranje i projekcija aritmetike `int4` koriste SIMD, ažuriraju `SelVec`, a rezultati su isti kao kod evaluacije po retku.
- `can_cast`, `type_class`: matrica pretvorbi tijekom kompilacije, koja razlikuje implicitne, dodjelne i eksplicitne pretvorbe.
- `FuncId`, `FUNC_BY_NAME`: registar ugrađenih funkcija s savršenom hash funkcijom `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: odlučivanje o semantici pushdowna za TiKV, memorizirano prema zajedničkim podizrazima u `ExprIr`, sa složenošću `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statički tipovi stupaca i parametara, preciznost `numeric` i pravila sortiranja teksta.

## Ugrađene funkcije

- Nizovi znakova: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; pretraživanje podnizova temelji se na `memchr::memmem`.
- Regularni izrazi: samo korisnički operatori regularnih izraza i funkcije `regexp_*` koriste `regex` i `fancy-regex`.
- Vrijeme i UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, kao i `uuidv4` i `uuidv7`.
- JSONB: funkcije koje odgovaraju operatorima `->`, `->>`, `#>`, `#>>`, `@>` i `?`, temeljene na `sonic-rs`.
- Matematika i heširanje: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` i druge.
- Vektori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`, usklađeni s `VectorFloat32` u TiKV-u.
- Prošireni cijeli brojevi od `i8` do `u128` prepuštaju `anydb_int` provjeru prelijevanja i dijeljenja nulom.

## TiKV pushdown

- `ExactPushable`: operatori čija je semantika potpuno ekvivalentna, uključujući trovrednosnu logiku, `IS NULL`, usporedbe cijelih brojeva i fiksnih binarnih podataka te `vec_l2_norm` i `vec_dims`.
- `GuardPushable`: mogu se pushdownati tek nakon što izvršna ravnina potvrdi uvjete. Operatori s pomičnim zarezom zahtijevaju da operandi i rezultat budu konačni; cijelobrojna dijeljenja zahtijevaju da divizor bude različit od nule i da količnik ne prelije; udaljenosti vektora zahtijevaju da zbrajanje `f32` ne prelije; kosinusna udaljenost zahtijeva i nenulte vektore; `numeric` zahtijeva da preciznost ne premašuje 38.
- `LocalOnly`: operatori koji se ne mogu uskladiti s TiKV-om, poput pretvorbe pomičnog zarezom u cijeli broj, `numeric` bez ograničenja ili s više od 38 znamenki, regularnih izraza `~`/`~*`, pravila sortiranja koja nisu C, `JSONB` i `INET`, kao i literalni `Int128`/`Uint128`/`Uuid` i nezamijenjeni parametri koje TiPB kompajler ne može implementirati.

## Semantika

- Trovrednosna logika: `AND` i `OR` koriste kratko spajanje; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` ponašaju se jednako kao u PostgreSQLu.
- Prelijevanje vraća `22003`, a dijeljenje nulom vraća `22012`.
- Batch filtriranje zadržava samo retke čiji je rezultat `TRUE`, a postojeći vektor selekcije presijeca se po bitovima.
