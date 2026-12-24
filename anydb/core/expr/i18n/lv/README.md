# anydb_expr

anydb tīra aprēķina skalārās izteiksmes kodols.

Izteiksmes tiek kompilētas plakanā `ExprIr` šķēlumā; viena un tā pati starpformāta reprezentācija nodrošina gan bez atmiņas piesaistes vienas rindas vērtēšanu, gan kolonnu mikrodepu vērtēšanu, izmantojot `fearless_simd`. Iebūvētās funkcijas aptver izplatītās PostgreSQL 19 skalāro operatoru, paplašināto veselo skaitļu un JSONB kategorijas.

Tas nav atkarīgs no parsētāja, kataloga vai datu glabāšanas dzinēja un var darboties bezsaistē, neizveidojot savienojumu ar datubāzi.

## Lietošana

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstanta izteiksme: 2 + 3; tā tiek tieši ievietota tikai lasāmā segmentā.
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

// Konstantu reducēšana tiek veikta kompilācijas laikā.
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

// Kolonnu vērtēšana: viena un tā pati starpformāta reprezentācija filtrē mikrodepus un atjaunina izvēles vektorus.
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

Pilnu piemēru skatiet failā `examples/expr.rs`.

## Funkcijas

Pēc noklusējuma nav iespējota neviena dialekta funkcionalitāte; tiek kompilēti tikai ar dialektu nesaistīti skalārie kodoli un PostgreSQL semantika.

- `pg`: PostgreSQL semantika un pushdown noteikumu noteikšana.
- `mariadb`: MariaDB aritmētika, `ENUM`/`SET`, `YEAR`, vektoru teksta pārvēršana, JSON un modulis `MATCH AGAINST`.
- `oracle`: Oracle īpašās funkcijas, tostarp `NVL`, `DECODE`, `TO_CHAR`, datuma un regulāro izteiksmju atzari.

Katrs augšupējo krātuves crate iespējo tikai to dialektu, ko faktiski izmanto vērtēšanā; tādēļ Valkey un vadības plāna būvējumos SQL dialektu izteiksmes netiek kompilētas.

## Saskarnes

- `ExprIr`, `ExprId`, `ExprNode`: plakans izteiksmju koks, kurā mezgli un parametri tiek glabāti divos atsevišķos šķēlumos; atbalsta `'static const` konstantes un kompilācijas laikā veicamu reducēšanu.
- `EvalCtx`, `eval_row`: vienas rindas vērtēšana, kas iteratīvi tiek izpildīta fiksētā steka kadrā; aritmētiskās un salīdzināšanas darbības neatvēl atmiņu.
- `eval_batch`, `eval_batch_project`: kolonnu mikrodepu vērtēšana; filtrēšana un `int4` aritmētiskā projekcija izmanto SIMD, atjaunina `SelVec` un dod rezultātus, kas sader ar vienas rindas vērtēšanu.
- `can_cast`, `type_class`: kompilācijas laikā veidota pārvēršanas matrica, kas atšķir implicitās, piešķiršanas un eksplicītās pārvēršanas.
- `FuncId`, `FUNC_BY_NAME`: iebūvēto funkciju reģistrs, kurā izmantots `phf` perfektais hašējums.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV pushdown semantikas noteicēji, kas atceras kopīgās apakšizteiksmes `ExprIr`; sarežģītība ir `O(V + E)`.
- `SchemaHint`, `ColumnHint`: kolonnu un parametru statiskie tipi, `numeric` precizitāte un teksta kārtošanas noteikumi.

## Iebūvētās funkcijas

- Virknes: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; apaksvirņu meklēšanu nodrošina `memchr::memmem`.
- Regulārās izteiksmes: tikai lietotāja definētie regex operatori un `regexp_*` funkcijas izmanto `regex` un `fancy-regex`.
- Laiks un UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, kā arī `uuidv4` un `uuidv7`.
- JSONB: funkcijas, kas atbilst operatoriem `->`, `->>`, `#>`, `#>>`, `@>` un `?`; tās nodrošina `sonic-rs`.
- Matemātika un hašēšana: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` u.c.
- Vektori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokodols ir saderīgs ar TiKV `VectorFloat32`.
- Pārplūšanas un dalīšanas ar nulli pārbaudes paplašinātajiem veselajiem skaitļiem (no `i8` līdz `u128`) tiek nodotas `anydb_int`.

## TiKV atspiešana

- `ExactPushable`: operatori, kuru semantika ir pilnībā ekvivalenta TiKV semantikai, tostarp trīsvērtību loģika, `IS NULL`, veselo skaitļu un fiksēta garuma bināro datu salīdzināšana, `vec_l2_norm` un `vec_dims`.
- `GuardPushable`: nosūtāmi lejup tikai tad, ja izpildes slānis ir pierādījis, ka izpildīti nepieciešamie nosacījumi. Peldošā komata operatori prasa, lai gan operandi, gan rezultāts būtu galīgās vērtības; veselo skaitļu dalīšana prasa, lai dalītājs nebūtu nulle un kvocients nepārplūtu; vektoru attāluma operatori prasa, lai `f32` summēšana nepārplūtu; kosinusa attālums turklāt prasa, lai vektori nebūtu nulles; `numeric` prasa, lai precizitāte nepārsniegtu 38 ciparus.
- `LocalOnly`: operatori, kuru semantiku nav iespējams saskaņot ar TiKV, piemēram, peldošā komata skaitļu pārvēršana veselos skaitļos, neierobežotas vai vairāk nekā 38 ciparu plašas `numeric` vērtības, regulāro izteiksmju operatori `~`/`~*`, kārtošanas noteikumi, kas nav C, `JSONB` un `INET`, kā arī TiPB kompilatora neģenerējami `Int128`/`Uint128`/`Uuid` literāli un aizstājami parametri.

## Semantika

- Trīsvērtību loģika: `AND` un `OR` atbalsta saīsināto vērtēšanu; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` un `NULLIF` ievēro PostgreSQL semantiku.
- Pārplūšanas gadījumā tiek atgriezta kļūda `22003`; dalīšanas ar nulli gadījumā — `22012`.
- Masveida filtrēšana saglabā tikai tās rindas, kuru rezultāts ir `TRUE`; esošajam izvēles vektoram tiek veikta bitu AND operācija.
