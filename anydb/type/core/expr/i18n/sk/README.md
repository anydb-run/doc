# anydb_expr

Jadro čistého výpočtu skalárnych výrazov systému anydb.

Výrazy sa kompilujú do plochých rezie `ExprIr`; ten istý stredný formát poháňa jednozmienkové hodnotenie s nulovou alokáciou aj stĺpcové mikrodávkové hodnotenie založené na `fearless_simd`. Vstavané funkcie pokrývajú bežné PostgreSQL 19 skalárne operácie, rozšírené celočíselné typy aj JSONB.

Nezaviseje od analyzátora, katalógu ani úložného enginu a beží offline bez pripojenia k databáze.

## Použitie

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konštantný výraz: 2 + 3, priamo rezidentný v len na čítanie segmente.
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

// Prehliadanie konštánt sa vykonáva v čase kompilácie.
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

// Stĺpcové hodnotenie: ten istý stredný formát filteruje mikrodávkové dáta a aktualizuje selekčný vektor.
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

Kompletný príklad pozrite v `examples/expr.rs`.

## Funkcie

Predvolene sa neaktivuje žiadna dialektová vlastnosť; kompiluje sa iba s dialektom nezávislé skalárne jadro aj PostgreSQL sémantika.

- `pg`: PostgreSQL sémantika a rozhodovanie o pushdowne.
- `mariadb`: MariaDB aritmetika, `ENUM`/`SET`, `YEAR`, vektorové textové transformácie, JSON aj modul `MATCH AGAINST`.
- `oracle`: špecifické funkcie Oracle vrátane `NVL`, `DECODE`, `TO_CHAR`, dátumových aj regulačných výrazových konštrukcií.

Každý nadradený crate povoľuje iba dialekt, ktorý skutočne hodnotí; preto build Valkey a control-plane nekompilujú SQL dialektové výrazy.

## Rozhrania

- `ExprIr`, `ExprId`, `ExprNode`: plochý strom výrazov, v ktorom sú uzly a parametre uložené v dvoch nezávislých rezoch, s podporou konštánt `'static const` a prehliadaním konštánt v čase kompilácie.
- `EvalCtx`, `eval_row`: jednozmienkové hodnotenie iteratívne vykonávané na pevnom stackovom rámci; aritmetické a porovnávacie operácie nealokujú pamäť.
- `eval_batch`, `eval_batch_project`: stĺpcové mikrodávkové hodnotenie; filtrovanie a aritmetická projekcia `int4` využívajú SIMD, aktualizujú `SelVec` a generujú výsledky konzistentné s hodnotením jednotlivého riadku.
- `can_cast`, `type_class`: matica konverzií v čase kompilácie na rozlíšenie implicitných, priraďovacích a explícitných konverzií.
- `FuncId`, `FUNC_BY_NAME`: registr vstavaných funkcií s dokonalým hasovaním pomocou `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: rozhodovače sémantiky pushdownu TiKV s memoizáciou na spoločné podvýrazy v `ExprIr`, s komplexitou `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statické typy stĺpcov a parametrov, presnosť `numeric` a textové kolácie.

## Zabudované funkcie

- Reťazce: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; vyhľadávanie podreťazcov je podporované `memchr::memmem`.
- Regulačné výrazy: iba užívateľom definovaní operátori regex aj funkcie `regexp_*` používajú `regex` a `fancy-regex`.
- Čas a UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ako aj `uuidv4` a `uuidv7`.
- JSONB: funkcie zodpovedajúce `->`, `->>`, `#>`, `#>>`, `@>` a `?`, podporované `sonic-rs`.
- Matematika a hasovanie: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` atď.
- Vektory: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrojadrá sú v súlade s `VectorFloat32` v TiKV.
- Kontrola prekráčania rozsahu a delenia nulou pre rozšírené celočíselné typy (`i8` až `u128`) je delegovaná na `anydb_int`.

## Presun do TiKV

- `ExactPushable`: operátory s úplne ekvivalentnou sémantikou v TiKV, vrátane trojhodnotovej logiky, `IS NULL`, porovnávania celých čísel a binárnych hodnôt pevného rozmeru, `vec_l2_norm` aj `vec_dims`.
- `GuardPushable`: podkladanie je povolené len po dokázani splnenia požadovaných podmienok na úrovni vykonávania. Počiarkové operátory vyžadujú konečné hodnoty operandov aj výsledku; celočíselné delenie vyžaduje nenulového deliteľa a výsledok bez prekráčania rozsahu; operátory vektorovej vzdialenosti vyžadujú, aby súčet `f32` neprekročil rozsah; kosinová vzdialenosť navyše vyžaduje nenulový vektor; `numeric` vyžaduje presnosť do 38 cífér.
- `LocalOnly`: operátory, ktorých sémantiku nie je možné zachovať v súlade s TiKV, napr. konverzia počiarkových čísel na celé čísla, neobmedzené alebo s presnosťou nad 38 cífér hodnoty `numeric`, regulačné výrazy `~`/`~*`, ne-C kolácie, `JSONB` a `INET`, ako aj doslovy `Int128`/`Uint128`/`Uuid` a nenahradené parametre, ktoré TiPB kompilátor nevie vygenerovať.

## Sémantika

- Trojhodnotová logika: `AND` a `OR` podporujú skrátené hodnotenie; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` a `NULLIF` dodržiavajú PostgreSQL sémantiku.
- Prekráčanie rozsahu vráti `22003`; delenie nulou vráti `22012`.
- Dávkové filtrovanie zachováva iba riadky s výsledkom `TRUE`; existujúci selekčný vektor sa vykoná bitovým AND.
