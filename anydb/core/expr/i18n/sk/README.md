# anydb_expr

Jadro čistého výpočtu skalárnych výrazov systému anydb.

Výrazy sa kompilujú do plochého rezu `ExprIr`; rovnaká IR riadi ako vyhodnocovanie jedného riadka bez alokácie pamäte, tak aj stĺpcové vyhodnocovanie mikrodávkov založené na `fearless_simd`. Vstavané funkcie pokrývajú bežné skaláry PostgreSQL 19, rozšírené celé čísla a JSONB.

Nemá žiadnu závislosť od parsera, katalógu ani ukladacieho enginu a môže fungovať offline bez pripojenia k databáze.

## Použitie

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konštantný výraz: 2 + 3, uložený priamo v segmente iba na čítanie.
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

// Vyhodnotenie jedného riadka: hodnoty stĺpcov poskytuje kontext vyhodnocovania.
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

// Stĺpcové vyhodnotenie: rovnaká IR odfiltruje mikrodávkovú sadu a aktualizuje výberový vektor.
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

Pozri `examples/expr.rs` pre kompletný príklad.

## Funkcie

Predvolene nie je povolená žiadna funkcia dialektu; kompiluje sa iba jadro skalárnych výrazov nezávislé od dialektu a sémantika PostgreSQL.

- `pg`: Sémantika PostgreSQL a určovanie posúvania výrazov.
- `mariadb`: Aritmetika MariaDB, `ENUM`/`SET`, `YEAR`, konverzia textových vektorov, JSON a modul `MATCH AGAINST`.
- `oracle`: Funkcie špecifické pre Oracle, vrátane `NVL`, `DECODE`, `TO_CHAR`, dátumových a regulárnych výrazov.

Každý nadradený modul umožňuje iba dialekty, ktoré skutočne vyhodnocuje; zostavenia Valkey a riadiacej roviny preto nekomponujú výrazy SQL dialektov.

## Rozhrania

- `ExprIr`, `ExprId`, `ExprNode`: plochý strom výrazov, v ktorom sú uzly a argumenty uložené v dvoch samostatných poliach a ktorý podporuje konštanty `'static const` a skladanie v čase kompilácie.
- `EvalCtx`, `eval_row`: vyhodľacovanie jedného riadka realizované iteratívne na pevnom zásobníkovom rámci; aritmetické operácie a porovnania nevykonávajú žiadne alokácie.
- `eval_batch`, `eval_batch_project`: stĺpcové vyhodľacovanie v mikrodávkach; filtrovanie a projekcie aritmetiky `int4` využívajú SIMD, aktualizujú `SelVec` a poskytujú výsledky konzistentné s vyhodľacovaním jedného riadka.
- `can_cast`, `type_class`: matica prenosov v čase kompilácie, ktorá rozlišuje implicitné, priradené a explicitné prenosy.
- `FuncId`, `FUNC_BY_NAME`: zabudovaný register funkcií využívajúci dokonalé hasovanie `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: určovanie sémantiky presunu do TiKV, memoizované pre bežné podvýrazy v `ExprIr` so zložitosťou `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statický typ, presnosť `numeric` a textová kolácia pre stĺpce a parametre.

## Zabudované funkcie

- Reťazce: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; vyhľadávanie podreťazcov využíva `memchr::memmem`.
- Regulárne výrazy: iba používateľsky definované operátory regulárnych výrazov a funkcie `regexp_*` používajú `regex` a `fancy-regex`.
- Čas a UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ako aj `uuidv4` a `uuidv7`.
- JSONB: funkcie zodpovedajúce operátorom `->`, `->>`, `#>`, `#>>`, `@>` a `?`, založené na `sonic-rs`.
- Matematika a hasovanie: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` a ďalšie.
- Vektory: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojadro je konzistentné s `VectorFloat32` v TiKV.
- Kontroly pretečenia a delenia nulou pre rozšírené celé čísla (`i8` až `u128`) sú delegované na `anydb_int`.

## Presun do TiKV

- `ExactPushable`: operátory, ktorých sémantika je úplne ekvivalentná s TiKV, vrátane trojhodnotovej logiky, `IS NULL`, porovnaní celých čísel a binárnych údajov pevnej dĺžky, `vec_l2_norm` a `vec_dims`.
- `GuardPushable`: posuniteľné až po tom, čo vrstva vykonávania preukáže splnenie požadovaných podmienok. Operátory s pohyblivou rádovou čiarkou vyžadujú konečné operandy aj výsledky; celočíselné delenie vyžaduje nenulový deliteľ a kvocient, ktorý neprekročí rozsah; operátory vektorovej vzdialenosti vyžadujú, aby akumulácia typu `f32` neprekročila rozsah; kosínusová vzdialenosť navyše vyžaduje nenulové vektory; typ `numeric` vyžaduje presnosť neprevyšujúcu 38 číslic.
- `LocalOnly`: operátory, ktoré nemožno udržať v konzistencii s TiKV, napríklad prevod z čísla s pohyblivou rádovou čiarkou na celé číslo, neobmedzené hodnoty typu `numeric` alebo hodnoty s viac než 38 číslicami, regulárne výrazy `~`/`~*`, kolácie iné než C, `JSONB` a `INET`, ako aj literály `Int128`/`Uint128`/`Uuid` a nenahradené parametre, ktoré kompilátor TiPB nedokáže vygenerovať.

## Sémantika

- Trojhodnotová logika: operátory `AND` a `OR` využívajú skrátené vyhodnocovanie; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` a `NULLIF` dodržiavajú sémantiku PostgreSQL.
- Prekročenie rozsahu vráta kód `22003`; delenie nulou vráta kód `22012`.
- Dávkové filtrovanie zachováva iba riadky, ktorých výsledok je `TRUE`; existujúci výberový vektor sa pretne bitovo.
