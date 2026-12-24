# anydb_expr

Hreintæknirreikningskjarni skaláraformúlum í anydb.

Segðir eru kóðaðar í flétta skurður af `ExprIr`; sama millilíkan knýr bæði gerdulausa einra línustiga vörun og dálkamótlaða smáhópsvörun byggða á `fearless_simd`. Innbyggð fall umfanga algengar PostgreSQL 19 skalarnar, stækkaðar heiltölur og JSONB.

Það er ekki háð skýringavél, skrá eða geymsluvél og getur virkað án nettengingar að gagnagrunni.

## Notkun

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Fasti segð: 2 + 3, liggur beint í skrifaðlausu málinu.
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

// Fastafelling er gerð við kóðun.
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

// Dálkamótluð vörun: sama millilíkan sítar smáhópa og uppfærir valvektor.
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

Fullkomið dæmi er að finna í `examples/expr.rs`.

## Eiginleikar

Engin talmöguleikar eru virkjuð sjálfkrafa; einungis skalakjarnar sem eru óháðir tölum og merking PostgreSQL eru kóðaðar.

- `pg`: Merking PostgreSQL og niðrunarákvörðun.
- `mariadb`: MariaDB stærðfræði, `ENUM`/`SET`, `YEAR`, vigur-og texta-umbreytingar, JSON og `MATCH AGAINST` einingar.
- `oracle`: Sérstök Oracle fall, þ.m.t. `NVL`, `DECODE`, `TO_CHAR`, tími og regluleg segð greinir.

Hver uppstraums crate virkjar einungis töluna sem hon raunverulega útreiknar; því kóða hvorki Valkey né stýriplan uppbygging SQL-tölum segðir.

## Viðmót

- `ExprIr`, `ExprId`, `ExprNode`: Flétta segjatré þar sem hnútar og parámetrar eru geymdir í tveimur óháðum skurðum, styður `'static const` fasta og fellingu við kóðun.
- `EvalCtx`, `eval_row`: Einra línustiga vörun sem keyrir ítt á stakurrammi; stærðfræðiaðgerðir og samanburðarátök gera ekki minnisgerð.
- `eval_batch`, `eval_batch_project`: Dálkamótluð smáhópsvörun; sítrun og `int4` stærðfræðiprjósun notar SIMD, uppfærir `SelVec` og gefur fram niðurstöður í samræmi við einra línustiga vörun.
- `can_cast`, `type_class`: Kóðatíma umbreytingarmatrís sem greinir á milli skjólbundinna umbreytinga, tilskurðarumbreytinga og beinna umbreytinga.
- `FuncId`, `FUNC_BY_NAME`: Skrá yfir innbyggð fall sem notar fullkomið hasun frá `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Niðrunarákvörðari TiKV merkings með minningu fyrir sameiginlegar undirsegðir í `ExprIr`, flókið `O(V + E)`.
- `SchemaHint`, `ColumnHint`: Staðbundnar gerðir dálka og parámetera, `numeric` nákvæmni og textasortun.

## Innbyggð föll

- Strengir: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; undirstrengsleit er stytt af `memchr::memmem`.
- Reglulegar segðir: Einungis notendasmíðuð reglu-átök og `regexp_*` fall nota `regex` og `fancy-regex`.
- Tími og UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, ásamt `uuidv4` og `uuidv7`.
- JSONB: Fall sem samsvara `->`, `->>`, `#>`, `#>>`, `@>` og `?`, stytt af `sonic-rs`.
- Stærðfræði og hasar: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` o.fl.
- Vigrar: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; smákjarni er í samræmi við `VectorFloat32` TiKV.
- Yfirburða- og núlldeilingarskipanir fyrir stækkaðar heiltölur (frá `i8` til `u128`) eru fjárlagðar í `anydb_int`.

## TiKV-útrýming

- `ExactPushable`: Átök sem eru í fullu samræmi við TiKV merking, þ.m.t. þriggja gilda logika, `IS NULL`, heiltala- og fast lengd bita samanburður, `vec_l2_norm` og `vec_dims`.
- `GuardPushable`: Einungis niðrun eftir að keyrsluþegið hefur sýnt fram á að nauðsynleg skilyrði eru uppfyllt. Fleytitala-átök krefjast þess að bæði inngangsgildi og niðurstaða séu takmörkuð; heiltaludeiling krefst þess að nefnari sé ekki núll og að afdalning sé ekki yfirburður; vigursfjarlægðarátök krefjast þess að `f32` samþætting sé ekki yfirburður; kosiinusfjarlægð krefst einnig þess að vigur sé ekki núll; `numeric` krefst nákvæmni ekki yfir 38 stafi.
- `LocalOnly`: Átök sem ekki er hægt að halda í merkingunni í samræmi við TiKV, svo sem fleytitala í heiltölu, ótakað eða yfir 38 stafa `numeric` gildi, reglulegar segðir `~`/`~*`, ó-C sortun, `JSONB` og `INET`, ásamt `Int128`/`Uint128`/`Uuid` fastum og óskiptum parámetrum sem TiPB kóðari getur ekki myndað.

## Merkingarfræði

- Þriggja gilda logika: `AND` og `OR` styðja styttingu; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` og `NULLIF` fylgja merkingu PostgreSQL.
- Yfirburður skilar `22003`; deiling með núlli skilar `22012`.
- Hópsítrun skilar einungis röð þar sem niðurstaða er `TRUE`; tilverandi valvektor er bita-AND-gerður.
