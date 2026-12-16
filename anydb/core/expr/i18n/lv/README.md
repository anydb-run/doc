# anydb_expr

anydb tīra aprēķina skalārās izteiksmes kodols.

Izteiksmes tiek kompilētas par plakanu `ExprIr` šķēlumu; tas pats IR nodrošina gan nulles atvielojuma vienas rindas izvērtēšanu, gan `fearless_simd` balstītu kolonnu mikro-partiju izvērtēšanu. Iebūvētās funkcijas aptver izplatītus PostgreSQL 19 skalārus, paplašinātos veselos skaitļus un JSONB.

Tam nav atkarību no parsētāja, kataloga vai glabāšanas dzinēja, un tas var darboties bezsaistē bez datubāzes savienojuma.

## Izmantošana

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstanta izteiksme: 2 + 3, atrodas tieši lasāmie-razītojamā segmentā.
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

// Konstantu salikšana tiek pabeigta kompilācijas laikā.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Viena rinda izvērtēšana: kolonnu vērtības nodrošina izvērtēšanas konteksts.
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

// Kolonnu izvērtēšana: tas pats IR filtrē mikro-partiju un atjaunina izvēles vektoru.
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

Pilnīgu piemēru skatiet `examples/expr.rs`.

## Funkcijas

Pēc noklusējuma nav iespējotas neviena dialekta funkcijas; tiek kompilēts tikai dialektam neatkarīgais skalārais kodols un PostgreSQL semantika.

- `pg`: PostgreSQL semantika un nolaides noteikšana.
- `mariadb`: MariaDB aritmētika, `ENUM`/`SET`, `YEAR`, vektoru teksta pārvēršana, JSON un `MATCH AGAINST` modulis.
- `oracle`: Oracle specifiskās funkcijas, tostarp `NVL`, `DECODE`, `TO_CHAR`, datuma un regulāro izteiksmju zari.

Kats augšupējā līmeņa krāts iespējo tikai tos dialektus, kurus tas faktiski izvērtē; tādēļ Valkey un vadības slāņa kompilācijas SQL dialektu izteiksmes nekompilē.

## Saskarnes

- `ExprIr`, `ExprId`, `ExprNode`: plakans izteiksmju koks, kurā mezgli un argumenti tiek glabāti divos atsevišķos šķēlumos, atbalstot `'static const` konstantes un kompilācijas laikā veicamo locīšanu.
- `EvalCtx`, `eval_row`: vienas rindas izvērtēšana, kas iteratīvi tiek izpildīta, izmantojot fiksētu steka kadru; aritmētiskās darbības un salīdzinājumi tiek veiktas bez allokācijām.
- `eval_batch`, `eval_batch_project`: kolonnu mikro-partiju izvērtēšana; filtrēšana un `int4` aritmētiskās projekcijas izmanto SIMD, atjaunina `SelVec` un rada rezultātus, kas atbilst vienas rindas izvērtēšanai.
- `can_cast`, `type_class`: kompilācijas laikā definēta pārvēršu matrica, kas nošķir neizteiktos, piešķiršanas un izteiktos pārveidojumus.
- `FuncId`, `FUNC_BY_NAME`: iebūvēto funkciju reģistrs, kurā izmantota `phf` perfekta haša funkcija.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV atspiešanas semantikas noteikšana, kas tiek atmiņota kopīgām apakšizteiksmēm `ExprIr` ar sarežģītību `O(V + E)`.
- `SchemaHint`, `ColumnHint`: statiski norādījumi par kolonnu un parametru tipiem, `numeric` precizitāti un teksta kolāciju.

## Iebūvētās funkcijas

- Virknes: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; apakšvirknes meklēšanu nodrošina `memchr::memmem`.
- Regulārās izteiksmes: tikai lietotāja definētie regex operatori un `regexp_*` funkcijas izmanto `regex` un `fancy-regex`.
- Laiks un UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, kā arī `uuidv4` un `uuidv7`.
- JSONB: funkcijas, kas atbilst `->`, `->>`, `#>`, `#>>`, `@>` un `?`, kuru pamatā ir `sonic-rs`.
- Matemātika un hašošana: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` un citas.
- Vektori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokodols atbilst TiKV `VectorFloat32`.
- Pārplūšanas un dalīšanas ar nulli pārbaudes paplašinātajiem veseliem skaitļiem (`i8` līdz `u128`) tiek deleģētas `anydb_int`.

## TiKV atspiešana

- `ExactPushable`: operatori, kuru semantika ir pilnībā ekvivalenta TiKV, tostarp trīsvērtu loģika, `IS NULL`, veselo skaitļu un fiksēta garuma binārie salīdzinājumi, `vec_l2_norm` un `vec_dims`.
- `GuardPushable`: iespējams noritināt tikai pēc tam, kad izpildes slānis ir pierādījis nepieciešamos nosacījumus. Peldošā komata operatori prasa, lai operandi un rezultāti būtu galīgi; veselu skaitļu dalīšanai dēlis nedrīkst būt nulle un kvocients nedrīkst pārsniegt pārstāvjamās vērtības diapazonu; vektoru attāluma operatori prasa, lai `f32` summēšana nepārsniegtu pārstāvjamās vērtības diapazonu; kosinusa attālumam papildus nepieciešami nenulles vektori; `numeric` prasa precizitāti, kas nepārsniedz 38 ciparus.
- `LocalOnly`: operatori, kurus nav iespējams uzturēt saskaņotus ar TiKV, piemēram, peldošā skaitļa pārveidošana veselajā skaitlī, neierobežotas vai >38 ciparu `numeric` vērtības, regulāro izteiksmju `~`/`~*`, ne-C kolācijas, `JSONB` un `INET`, kā arī `Int128`/`Uint128`/`Uuid` literāļi un neaizstāti parametri, kurus TiPB kompilators nevar ģenerēt.

## Semantika

- Trīsvērtu loģika: `AND` un `OR` īsā ceļā pārtrauc izpildi; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` un `NULLIF` ievēro PostgreSQL semantiku.
- Pārsniegšana atgriež `22003`; dalīšana ar nulli atgriež `22012`.
- Partiju filtrēšana saglabā tikai tās rindas, kuru rezultāts ir `TRUE`; esošais atlases vektors tiek bitveidiski šķēlots.
