# anydb_expr

Hrein rökfræðileg skalarformúlukjarni anydb.

Formúlur eru þýddar í flata sneið `ExprIr`; sama IR-ið rekur bæði einfaldan línumútreikning án minnisútskiptingar og dálavaldan smálotaaðgerð sem byggist á `fearless_simd`. Innbyggð föll ná yfir algengar skalar, útvíkaðar heiltölur og JSONB í PostgreSQL 19.

Kerfið er óháð greinara, gagnagrunnsbókara og geymsluvél og getur keyrt án gagnagrunnstengingar.

## Notkun

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Fastformúla: 2 + 3, víst í aðeins-lestri hluta.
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

// Fastföldun fer fram á þýðingartíma.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Línulegur útreikningur: gildi dálka eru veitt af útreikningssamhengi.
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

// Dálavaldan útreikningur: sama IR-ið sía smáloturnar og uppfærir valvigrann.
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

Fyrir fullt dæmi, sjá `examples/expr.rs`.

## Eiginleikar

Sem staðstillt er virkjað enginn dialektareiginleiki; aðeins eru þýddir skalar kjarnar óháðir dialektum og merking PostgreSQL.

- `pg`: merking PostgreSQL og ákvörðun niðurbeitingar.
- `mariadb`: reikniaðgerðir MariaDB, `ENUM`/`SET`, `YEAR`, umbreyting vektara í texta, JSON og `MATCH AGAINST`-einingin.
- `oracle`: sértæk föll Oracle, þar á meðal `NVL`, `DECODE`, `TO_CHAR`, dagatal og reglulegir greinarar.

Hvert yfirbyggingarcrate virkjar aðeins þá dialektu sem það nýtir í raun til útreikninga; Valkey og smíðun stjórnflatarins þýða því ekki SQL-dialektformúlur.

## Viðmót

- `ExprIr`, `ExprId`, `ExprNode`: flötu formúlutré, hnútar og rök geymd í tveimur sneiðum, styður `'static const`-fasta og földun á þýðingartíma.
- `EvalCtx`, `eval_row`: línulegur útreikningur, keyrir í ítrekun með föstu stakföllum; reikniaðgerðir og samanburðir úthluta ekki minni.
- `eval_batch`, `eval_batch_project`: dálavaldan smálotaútreikningur; sía og `int4`-reikniaðgerðir ganga í gegnum SIMD, uppfærir `SelVec`, niðurstöður samsvara línulegum útreikningi.
- `can_cast`, `type_class`: umbreytingartafla á þýðingartíma, greinir á milli óbeinnar, úthlutunar- og beinnar umbreytinga.
- `FuncId`, `FUNC_BY_NAME`: skrár innbyggðra falla með fullkominni `phf`-hnykkun.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: ákvörðun niðurbeitingarmerkinga TiKV, minnir sameiginlegar undirformúlur `ExprIr`, flækjustig `O(V + E)`.
- `SchemaHint`, `ColumnHint`: stöðug tegundargögn fyrir dálka og rök, nákvæmni `numeric` og röðunarreglur texta.

## Innbyggð föll

- Strengir: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; undirstrengjaleit byggist á `memchr::memmem`.
- Reglulegir greinarar: aðeins reglulegir aðgerðir notenda og `regexp_*`-föllin nota `regex` og `fancy-regex`.
- Tími og UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, auk `uuidv4` og `uuidv7`.
- JSONB: föll sem samsvara `->`, `->>`, `#>`, `#>>`, `@>` og `?`, byggð á `sonic-rs`.
- Stærðfræði og hnykkun: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` m.fl.
- Vektorar: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; smákjarnarnir samsvara `VectorFloat32` í TiKV.
- Yfirflæðis- og deiling-með-núll-könnun fyrir útvíkaðar heiltölur frá `i8` til `u128` er falin `anydb_int`.

## Niðurbeiting í TiKV

- `ExactPushable`: aðgerðir sem eru merkingarlega fullkomlega jafngildar, þar á meðal þriggja gilda rökfræði, `IS NULL`, samanburður heiltalna og fasta tvíundar, `vec_l2_norm` og `vec_dims`.
- `GuardPushable`: má aðeins beita niður þegar útfærslulagið sannar skilyrði. Flotatöluaðgerðir þarfnast endanlegra raka og niðurstöðna; heiltöludeiling þarfnast að deilinn sé ónúll og hluturinn óyfirborinn; vektarafjarlægðir þarfnast að `f32`-söfnun sé óyfirborin; kósínusfjarlægð þarfnast auk þess ónúllegra vektara; `numeric` þarfnast nákvæmni sem er ekki meiri en 38.
- `LocalOnly`: aðgerðir sem ekki er hægt að halda samkvæmni við TiKV, svo og umbreyting flotatölur í heiltölur, `numeric` án takmarkana eða með fleiri en 38 tölustöfum, reglulegir greinarar `~`/`~*`, röðunarreglur sem eru ekki C, `JSONB` og `INET`, auk `Int128`/`Uint128`/`Uuid`-gilda og óskiptra raka sem TiPB-þýðirinn getur ekki útfært.

## Merking

- Þriggja gilda rökfræði: `AND` og `OR` nota skammtengingu; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` eru í samræmi við PostgreSQL.
- Yfirflæði skilar `22003` og deiling með núlli skilar `22012`.
- Lota sía heldur aðeins eftir röðum þar sem niðurstaða er `TRUE`; ef valvigrar eru fyrir hendi er tekið bitasamkvæmni þeirra.
