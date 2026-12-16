# anydb_expr

Hreintæknirreikningskjarni skaláraformúlum í anydb.

Formúlur eru þýddar í flata skeið af `ExprIr`; sami millilisti stýrir bæði núllútgjafar röð-úr-reikningi og `fearless_simd`-grunnuð dálkaútreikningi í smáhlutum. Innbyggð föll ná yfir algengar skalárformúlur PostgreSQL 19, víkkaðar heiltölur og JSONB.

Það hefur enga háðsþörf á greinara, gagnagrunnsbókara eða geymsluvél og getur keyrt án gagnagrunnstengingar.

## Notkun

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Fastgilt formúla: 2 + 3, sem er beint í aðeins-lestri hlutanum.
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

// Fastgilda samantekt er lokið þegar á kompilertíma.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Röð-úr-reikningur: dálkagildi eru veitt af útreikningsumhverfinu.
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

// Dálkaútreikningur: sami millilisti sía smáhlut og uppfærir valvigurinn.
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

Sjá `examples/expr.rs` fyrir heildardæmi.

## Eiginleikar

Sjálfgefið eru engir eiginleikar fyrir tiltekna málgerð virkjaðir; aðeins skalárkjarninn sem er óháður málgerð og PostgreSQL-málskilningur eru þýddir.

- `pg`: PostgreSQL-málskilningur og ákvörðun á ýtingu niður í gagnagrunn.
- `mariadb`: Stöðulreikningur MariaDB, `ENUM`/`SET`, `YEAR`, vörpun á rita, JSON og `MATCH AGAINST`-einingin.
- `oracle`: Oracle-sértæk föll, þar á meðal `NVL`, `DECODE`, `TO_CHAR`, dagsetningar- og reglulega-úttaks- greinar.

Hver upphleðslukassi virkjar aðeins þau mál sem hann metur í reynd; Valkey- og stjórnflatauppbyggingar þýða því ekki útsetningar fyrir SQL-mál.

## Viðmót

- `ExprIr`, `ExprId`, `ExprNode`: flatur útsetningatrjákerfi þar sem hnútar og rök eru geymd í tveimur aðskildum fylkjum, með stuðningi fyrir `'static const`-fastagildi og þýðitímafellingu.
- `EvalCtx`, `eval_row`: meting á einni röð sem framkvæmd er ítrekað á föstu stakaramma; reikniaðgerðir og samanburðir framkalla engar minnisúthlutanir.
- `eval_batch`, `eval_batch_project`: dálamótun á örsmáum gagnasöfnum; sía og `int4`-reikniaðgerðir nota SIMD, uppfæra `SelVec` og framleiða niðurstöður sem samsvara metingu á einni röð.
- `can_cast`, `type_class`: þýðitímaumskiptitöflu sem greinir á milli óbeinna, úthlutunar- og beinna umskipta.
- `FuncId`, `FUNC_BY_NAME`: innbyggð skrá yfir föll sem notar `phf`-fullkomna hásun.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: ákvörðun á TiKV-útrýmingarhegðun, minnisgeymd yfir algengar hlutútsetningar í `ExprIr` með `O(V + E)`-tímaflækju.
- `SchemaHint`, `ColumnHint`: stöðug gerð, `numeric`-nákvæmni og textasamræming fyrir dálka og stika.

## Innbyggð föll

- Strengir: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; leiting í undirstrengjum styðst við `memchr::memmem`.
- Reglulegar segðir: aðeins notendahönnuðar reglulegu segðirarðgerðir og `regexp_*`-föll nota `regex` og `fancy-regex`.
- Tími og UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, auk `uuidv4` og `uuidv7`.
- JSONB: föll sem samsvara `->`, `->>`, `#>`, `#>>`, `@>` og `?`, með stuðningi frá `sonic-rs`.
- Stærðfræði og hásun: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` og fleira.
- Fylki: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; örkjarninn samræmist `VectorFloat32` í TiKV.
- Yfirflæðis- og deiling-með-núll-kannanir fyrir víðkaðar heiltölur (`i8` til `u128`) eru faldaðar til `anydb_int`.

## TiKV-útrýming

- `ExactPushable`: aðgerðir sem hegðun þeirra er alveg sambærileg við TiKV, þar á meðal þriggja gilda rökfræði, `IS NULL`, samanburðir á heiltölum og föstum binærstrengjum, `vec_l2_norm` og `vec_dims`.
- `GuardPushable`: hægt að ýta aðeins þegar útfærslulagið hefur sanngengið skilyrðin. Fljótatöluaðgerðir krefjast þess að inntak og úttak séu endanleg; heiltöludeiling krefst þess að deili sé ekki núll og að deildarverður yfirflæði ekki; fjarlægðaraðgerðir vigra krefjast þess að `f32`-upphæfing yfirflæði ekki; kósínusfjarlægð krefst auk þess þess að vigrarnir séu ekki núllvigrar; `numeric` krefst nákvæmnar sem ekki er meiri en 38 tölustafir.
- `LocalOnly`: aðgerðir sem ekki er hægt að halda í samræmi við TiKV, svo sem umreikningur frá fljótatölum í heiltölur, ótakmarkuð eða >38-tölustafa `numeric`-gildi, regluleg mynstur `~`/`~*`, ó-C samræmingar, `JSONB` og `INET`, auk `Int128`/`Uint128`/`Uuid`-fastgilda og óskiptra stika sem TiPB-samþættirinn getur ekki gefið út.

## Merkingarfræði

- Þriggja gilda rökfræði: `AND` og `OR` stytta reikning; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` og `NULLIF` fylgja merkingarfræði PostgreSQL.
- Yfirflæði skilar `22003`; deiling með núlli skilar `22012`.
- Þróttasía heldur aðeins þeim röðum sem útkoman er `TRUE`; til staðar vænti valvigrunni er skorið saman bita-fyrir-bita.
