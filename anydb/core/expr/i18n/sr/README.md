# anydb_expr

Језгро скаларних израза за чисто израчунавање у anydb-у.

Изрази се компајлирају у равну секвенцу `ExprIr`; исти IR покреће и евалуацију једног реда без алокације меморије и евалуацију колонарних микро-пакета засновану на `fearless_simd`. Уграђене функције обухватају уобичајене скаларе из PostgreSQL 19, проширене целе бројеве и JSONB.

Не зависи од парсера, каталога нити механизма за складиштење и може да се покреће ван мреже, без везе са базом података.

## Употреба

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Константни израз: 2 + 3, налази се директно у сегменту само за читање.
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

// Фолдовање константи завршава се при компајлирању.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Евалуација једног реда: вредности колона обезбеђује контекст евалуације.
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

// Колонарна евалуација: исти IR филтрира микро-пакет и ажурира вектор избора.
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

Погледајте `examples/expr.rs` за потпун пример.

## Карактеристике

Подразумевано нису омогућене карактеристике ниједног дијалекта; компајлирају се само скаларно језгро независно од дијалекта и семантика PostgreSQL-а.

- `pg`: Семантика PostgreSQL-а и одређивање могућности спуштања услова.
- `mariadb`: Аритметика у MariaDB-у, `ENUM`/`SET`, `YEAR`, конверзија векторског текста, JSON и модул `MATCH AGAINST`.
- `oracle`: Oracle-ове специфичне функције, укључујући `NVL`, `DECODE`, `TO_CHAR`, као и гране за датуме и регуларне изразе.

Svaki nadređeni crate omogućava samo one dijalekte koje zaista procenjuje; stoga se prilikom izgradnje Valkeyja i kontrolne ravni SQL dijalektski izrazi ne kompajliraju.

## Interfejsi

- `ExprIr`, `ExprId`, `ExprNode`: ravno stablo izraza u kojem su čvorovi i argumenti smešteni u dve odvojene sekcije, uz podršku za `'static const` konstante i skraćenje izraza na nivou kompajliranja.
- `EvalCtx`, `eval_row`: evaluacija jednog reda koja se iterativno izvršava na fiksnom stek okviru; aritmetičke operacije i poređenja ne vršaju alokacije.
- `eval_batch`, `eval_batch_project`: kolonska evaluacija u mikro-paketima; filtriranje i aritmetičke projekcije tipa `int4` koriste SIMD, ažuriraju `SelVec` i daju rezultate usklađene sa evaluacijom jednog reda.
- `can_cast`, `type_class`: matrica konverzija na nivou kompajliranja koja razlikuje implicitne, dodelne i eksplicitne konverzije.
- `FuncId`, `FUNC_BY_NAME`: ugrađeni registar funkcija koji koristi `phf` savršeno heširanje.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: određivanje semantike TiKV pushdown-a, memorisano za zajedničke podizraze u `ExprIr` sa složenošću `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statički tip, preciznost `numeric` i kolacija teksta za kolone i parametre.

## Ugrađene funkcije

- Nizovi znakova: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; pretraga podnizova zasniva se na `memchr::memmem`.
- Regularni izrazi: samo korisnički definisani regex operatori i funkcije `regexp_*` koriste `regex` i `fancy-regex`.
- Vreme i UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, kao i `uuidv4` i `uuidv7`.
- JSONB: funkcije koje odgovaraju operatorima `->`, `->>`, `#>`, `#>>`, `@>` i `?`, zasnovane na `sonic-rs`.
- Matematika i heširanje: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` i još mnogo toga.
- Vektori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikro-jedro je usklađeno sa TiKV-ovim `VectorFloat32`.
- Provere prelijevanja i deljenja nulom za proširene celobrojne tipove (`i8` do `u128`) delegirane su na `anydb_int`.

## TiKV pushdown

- `ExactPushable`: operatori čija je semantika potpuno ekvivalentna TiKV-ovoj, uključujući trovrednosnu logiku, `IS NULL`, poređenja celih brojeva i binarnih podataka fiksne dužine, `vec_l2_norm` i `vec_dims`.
- `GuardPushable`: može se potisnuti tek nakon što sloj za izvršavanje dokaže da su ispunjeni potrebni uslovi. Operatori sa pokretnim zarezom zahtevaju da operandi i rezultati budu konačni; deljenje celih brojeva zahteva delilac različit od nule i količnik koji ne dovede do preplavljivanja; operatori vektorskog rastojanja zahtevaju da akumulacija tipa `f32` ne dovede do preplavljivanja; kosinusno rastojanje dodatno zahteva vektore različite od nule; tip `numeric` zahteva da preciznost ne prelazi 38 cifara.
- `LocalOnly`: operatori koji se ne mogu održati u skladu sa TiKV-om, kao što su konverzija iz pokretnog u ceo broj, neograničene ili vrednosti tipa `numeric` sa više od 38 cifara, regularni izrazi `~`/`~*`, kolacije koje nisu C, `JSONB` i `INET`, kao i literali `Int128`/`Uint128`/`Uuid` i nezamenjeni parametri koje TiPB kompajler ne može da emituje.

## Semantika

- Trovaždna logika: `AND` i `OR` skraćuju izvršavanje; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` i `NULLIF` prate semantiku PostgreSQL-a.
- Preplavljivanje vraća `22003`; deljenje nulom vraća `22012`.
- Grupno filtriranje zadržava samo redove čiji je rezultat `TRUE`; postojeći vektor selekcije presekava se po bitovima.
