# anydb_expr

Jadro čisto výpočtových skalárnych výrazov pre anydb.

Výrazy sa kompilujú do plochého rezu `ExprIr`, pričom rovnaké IR súčasne riadi vyhodkovanie jednej riadky bez alokácie aj stĺpcové mikrodávkové vyhodkovanie založené na `fearless_simd`. Vstavané funkcie pokrývajú bežné skalárne funkcie PostgreSQL 19, rozšírené celočíselné typy a JSONB.

Nezávisí od analyzátora, adresára ani ukladacieho motora, takže ho možno spúšťať offline bez pripojenia k databáze.

## Použitie

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konštantný výraz: 2 + 3, priamo v čitateľnej oblasti.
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

// Konštantné zloženie sa dokončí počas kompilácie.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Vyhodkovanie jednej riadky: hodnoty stĺpcov poskytuje kontext vyhodkovania.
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

// Stĺpcové vyhodkovanie: rovnaké IR filtruje mikrodávky a aktualizuje vektor výberu.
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

Úplný príklad nájdete v `examples/expr.rs`.

## Funkcionality

Predvolene nie je povolená žiadna dialektová funkcionalita; kompilujú sa iba skalárne jadrá nezávislé od dialektu a sémantika PostgreSQL.

- `pg`: sémantika PostgreSQL a rozhodovanie o spustení na strane databázy.
- `mariadb`: aritmetika MariaDB, `ENUM`/`SET`, `YEAR`, konverzie vektorového textu, JSON a modul `MATCH AGAINST`.
- `oracle`: Špecifické funkcie pre Oracle vrátane `NVL`, `DECODE`, `TO_CHAR` a dátumových a regulárnych výrazových vetiev.

Každý nadradený crate aktivuje iba dialekty, ktoré skutočne vyhodnocuje; Valkey a riadiaca vrstva preto nebudú kompilovať výrazy SQL dialektov.

## Rozhranie

- `ExprIr`, `ExprId`, `ExprNode`: Plochý strom výrazov; uzly a parametre sú uložené v dvoch samostatných rezych; podporuje konštanty `'static const` a kompilačné zlozenie.
- `EvalCtx`, `eval_row`: Vyhodnotenie jedného riadka; iteratívne vykonávanie pomocou pevnej zásobníkovej rámiky; aritmetické a porovnávacie operácie nealokujú pamäť.
- `eval_batch`, `eval_batch_project`: Stĺpcové vyhodnotenie mikrodávkových častí; filtrovanie a aritmetická projekcia s `int4` využívajú SIMD, aktualizujú `SelVec`; výsledok je zhodný s vyhodnotením jedného riadka.
- `can_cast`, `type_class`: Kompilačná matica konverzií rozlišujúca implicitné, priraďovacie a explicitné premeny.
- `FuncId`, `FUNC_BY_NAME`: Registrár vstavaných funkcií založený na dokonalom hashovaní `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Určovanie semantiky posúvania nadol do TiKV; memoizácia podľa spoločných podvýrazov `ExprIr`; zložitosť `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Statické typy stĺpcov a parametrov, presnosť `numeric` a pravidlá textového zoradenia.

## Vstavané funkcie

- Reťazce: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; vyhľadávanie podreťazcov je založené na `memchr::memmem`.
- Regulárne výrazy: Iba používateľské regulárne operátory a funkcie `regexp_*` využívajú `regex` a `fancy-regex`.
- Čas a UUID: `now`, `date_trunc`, `extract`, `age`, `timezone` a tiež `uuidv4`, `uuidv7`.
- JSONB: Funkcie zodpovedajúce `->`, `->>`, `#>`, `#>>`, `@>`, `?`; založené na `sonic-rs`.
- Matematika a hashovanie: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` a pod.
- Vektory: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojadro a TiKV `VectorFloat32` sú v súlade.
- Kontrola pretečenia a delenia nulou pre rozšírené celočíselné typy od `i8` po `u128` sa deleguje na `anydb_int`.

## Pushdown do TiKV

- `ExactPushable`: operátory s úplne ekvivalentnou sémantikou – trojhodnotová logika, `IS NULL`, porovnávanie celočíselných a fixnej dĺžky binárnych hodnôt, `vec_l2_norm` aj `vec_dims`.
- `GuardPushable`: pushdown je možný až po preukázaní podmienok na úrovni vykonávania. Operátory s plávajúcou bodkou vyžadujú konečné operandy aj výsledok; celočíselné delenie vyžaduje nenulový delič a výsledok, ktorý neprekročí rozsah; vektorové vzdialenosti vyžadujú, aby sčítanie `f32` neprekročilo rozsah; kosínusová vzdialenosť navyše vyžaduje nenulový vektor; `numeric` vyžaduje presnosť do 38 číslic.
- `LocalOnly`: operátory, ktoré nemožno udržať v súlade s TiKV – prevod plávajúcich čísel na celé čísla, neobmedzené alebo viac ako 38-miestne `numeric`, regulárne výrazy `~`/`~*`, iné ako C kolácie, `JSONB` aj `INET` – a ďalej literály `Int128`/`Uint128`/`Uuid` a nenahradené parametre, ktoré kompilátor TiPB nedokáže spracovať.

## Sémantika

- Trojhodnotová logika: skratkové vyhodnotenie `AND` a `OR`; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` sú v súlade s PostgreSQL.
- Pretečenie vráti `22003`, delenie nulou vráti `22012`.
- Dávkové filtrovanie ponechá iba riadky s výsledkom `TRUE`; už existujúce výberové vektory sa pretínajú bit po bite.
