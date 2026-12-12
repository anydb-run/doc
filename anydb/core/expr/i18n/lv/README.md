# anydb_expr

anydb tīri skaitļošanas skalāro izteiksmju kodols.

Izteiksmes tiek kompilētas plakanā šķēlumā `ExprIr`; tas pats IR vienlaikus nodrošina gan bez atmiņas atvēlēšanas vienrindas vērtēšanu, gan kolonnu mikropartiju vērtēšanu, pamatojoties uz `fearless_simd`. Iebūvētās funkcijas aptver PostgreSQL 19 izmantotās skalārās funkcijas, paplašinātos veselos skaitļus un JSONB.

Nav atkarīgs no parsētāja, kataloga vai glabāšanas dzinēja; var darboties bezsaistē bez datubāzes savienojuma.

## Izmantošana

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Konstantu izteiksme: 2 + 3; tieši ievietota tikai lasāmā segmentā.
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

// Konstantu reducēšana tiek pabeigta kompilācijas laikā.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Vienrindas vērtēšana: kolonnu vērtības nodrošina vērtēšanas konteksts.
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

// Kolonnu vērtēšana: tas pats IR filtrē mikropartijas un atjaunina izvēles vektoru.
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

Pilnīgs piemērs atrodams failā `examples/expr.rs`.

## Funkcionalitātes

Noklusējuma kārtā nav iespējota neviena dialekta funkcionalitāte; tiek kompilēti tikai ar dialektu nesaistīti skalārie kodoli un PostgreSQL semantika.

- `pg`: PostgreSQL semantika un nosūtīšanas nosacījumu noteikšana.
- `mariadb`: MariaDB aritmētika, `ENUM`/`SET`, `YEAR`, vektoru teksta konvertēšana, JSON un `MATCH AGAINST` modulis.
- `oracle`: Oracle īpašās funkcijas, tostarp `NVL`, `DECODE`, `TO_CHAR`, datuma funkcijas un regulāro izteiksmju atzari.

Katrs augstākā līmeņa crate iespējo tikai to dialektu, kura izteiksmes tas faktiski vērtē; tāpēc Valkey un vadības slāņa kompilācijā SQL dialektu izteiksmes netiek kompilētas.

## Interfeisi

- `ExprIr`, `ExprId`, `ExprNode`: plakana izteiksmju koka struktūra, kurā mezgli un parametri tiek glabāti divos atsevišķos šķēlumos; tiek atbalstīti `'static const` konstanti un reducēšana kompilācijas laikā.
- `EvalCtx`, `eval_row`: vienrindas vērtēšana ar fiksētu steka kadru iteratīvu izpildi; aritmētika un salīdzinājumi neatvēl atmiņu.
- `eval_batch`, `eval_batch_project`: kolonnu mikropartiju vērtēšana, kurā filtrēšana un `int4` aritmētiskās projekcijas izmanto SIMD, atjauninot `SelVec`; rezultāts atbilst vienrindas vērtēšanai.
- `can_cast`, `type_class`: kompilācijas laika konvertēšanas matrica, kas nošķir implicitās, piešķiršanas un eksplicitās konvertēšanas.
- `FuncId`, `FUNC_BY_NAME`: iebūvēto funkciju reģistrs ar `phf` perfektu hašēšanu.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: TiKV nosūtīšanas semantikas noteikšana, kas atcer `ExprIr` kopīgos apakšizteiksmes, izmantojot memoizāciju; sarežģītība `O(V + E)`.
- `SchemaHint`, `ColumnHint`: kolonnu un parametru statiskie tipi, `numeric` precizitāte un teksta kārtošanas noteikumi.

## Iebūvētās funkcijas

- Virknes: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; subvirknes meklēšana balstās uz `memchr::memmem`.
- Regulārās izteiksmes: tikai lietotāja regulāro operatoru un `regexp_*` funkciju izmantošana ar `regex` un `fancy-regex`.
- Laiks un UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, kā arī `uuidv4` un `uuidv7`.
- JSONB: funkcijas, kas atbilst operatoriem `->`, `->>`, `#>`, `#>>`, `@>` un `?`; pamatota uz `sonic-rs`.
- Matemātika un hašēšana: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` u. c.
- Vektori: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mikrokodols atbilst TiKV `VectorFloat32`.
- Paplašināto veselo skaitļu `i8` līdz `u128` pārplūšanas un dalīšanas ar nulli pārbaudes tiek deleģētas moduļam `anydb_int`.

## TiKV nosūtīšana

- `ExactPushable`: operatori, kuru semantika ir pilnīgi ekvivalenta TiKV, tostarp trīsvērtu loģika, `IS NULL`, veselo skaitļu un fiksēta garuma bināro datu salīdzinājumi, `vec_l2_norm` un `vec_dims`.
- `GuardPushable`: nosūtāmi tikai pēc tam, kad izpildes slānis ir apstiprinājis nosacījumus. Peldošā komata operatoriem operandu un rezultāta vērtībām jābūt galīgām; veselo skaitļu dalīšanā dalītājam jābūt nullei atšķirīgajam un dalīšanas rezultātam jābūt bez pārplūšanas; vektoru attālumiem `f32` summai nedrīkst būt pārplūšanas; kosinusa attālumam vektoram jābūt nenulles vektoram; `numeric` precizitātei nedrīkst pārsniegt 38.
- `LocalOnly`: operatori, kurus nav iespējams saskaņot ar TiKV, piemēram, peldošā komata konvertēšana veselos skaitļos, neierobežoti vai vairāk nekā 38 ciparu `numeric`, regulārās izteiksmes `~`/`~*`, C ārpus kārtas kārtošanas noteikumi, `JSONB` un `INET`, kā arī TiPB kompilatoram neīstenojami `Int128`/`Uint128`/`Uuid` literāli un neaizstāti parametri.

## Semantika

- Trīsvērtu loģika: `AND` un `OR` īsā slēguma izpilde; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` semantika atbilst PostgreSQL.
- Pārplūšana atgriež kļūdu `22003`; dalīšana ar nulli — kļūdu `22012`.
- Partiju filtrēšana saglabā tikai rindas, kuru rezultāts ir `TRUE`; jau esošais izvēles vektors tiek apvienots, veicot bitu pa bitu šķēlumu.
