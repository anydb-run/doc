# anydb_expr

Navenda derbirînên skaler ên paqij a hesabkirinê ji bo anydb.

Derbirîn tên kompîlekirin bo parçeyên rastxet `ExprIr`; heman IR hem nirxandina yek-rêzî ya bê veqetandin û hem jî nirxandina mîkro-batçî ya stûnî ya li ser `fearless_simd` dimeşîne. Fonksiyonên hundirîn skalerên gelemperî yên PostgreSQL 19, hejmarên berfirehkirî û JSONB vedihewînin.

Bêyî girêdayîbûna bi analîzkerekî, pirtûkxaneyekê an motora depokirinê re, dikare ji derveyî girêdana daneyan jî li derve bixebite.

## Bikaranîn

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Derbirîna sabît: 2 + 3, rasterast di beşa tenê-xwendinê de tê bicihkirin.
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

// Kêmkirina sabîtan di dema kompîlasyonê de tê temamkirin.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Nirxandina yek-rêzî: nirxên stûnan ji konteksta nirxandinê tên peydakirin.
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

// Nirxandina stûnî: heman IR mîkro-batçan filtre dike û vektora hilbijartinê nû dike.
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

Mînaka temam di `examples/expr.rs` de ye.

## Taybetmendî

Di rewşa standard de tu taybetmendiya dialektê nayê çalak kirin; tenê navenda skaler a bêalîgir a dialektê û semantîka PostgreSQL tên kompîlekirin.

- `pg`: Semantîka PostgreSQL û nirxandina daxistina şertan.
- `mariadb`: Hesabkirina MariaDB, `ENUM`/`SET`, `YEAR`, veguhertina metnê ya vektorî, JSON û modûla `MATCH AGAINST`.
- `oracle`: Fonksiyonên taybet ên Oracle, di nav de `NVL`, `DECODE`, `TO_CHAR`, dîrok û şaxên rêgezî.

Her crate-a jorîn tenê dialektê ku bi rastî bi nirxandina xwe re tê bikaranîn çalak dike; ji ber vê yekê Valkey û avakirina rûyê kontrolê derbirînên dialektê yên SQL kompîle nakin.

## Navgîn

- `ExprIr`, `ExprId`, `ExprNode`: Darê derbirînê yê rastxet; girêk û parametre di du parçeyan de tên hilanîn, û sabîtên `'static const` û kêmkirina di dema kompîlasyonê de piştgirî dikin.
- `EvalCtx`, `eval_row`: Nirxandina yek-rêzî; bi çarçoveya stakê ya sabît bi awayê dubarekirinê tê meşandin, û hesabkirin û berawirdkirin tu veqetandinê nake.
- `eval_batch`, `eval_batch_project`: Nirxandina mîkro-batçî ya stûnî; filtrekirin û projeksiyona hesabkirina `int4` bi SIMD tê meşandin, `SelVec` tê nûkirin, û encam bi nirxandina yek-rêzî re yek e.
- `can_cast`, `type_class`: Matrisa veguhertinê ya di dema kompîlasyonê de, ku veguhertinên veşartî, tayînkirinê û eşkere ji hev cuda dike.
- `FuncId`, `FUNC_BY_NAME`: Tomara fonksiyonên hundirîn bi heşkirina bêkêmasî ya `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: Nirxandina semantîka daxistina TiKV; li gorî bin-derbirînên hevpar ên `ExprIr` bi bîranîna encaman tê kirin, û aloziya wê `O(V + E)` e.
- `SchemaHint`, `ColumnHint`: Tîpa statîk a stûn û parametran, hûrbîna `numeric` û rêgezên rêzkirina metnê.

## Fonksiyonên hundirîn

- Metn: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; lêgerîna binmetnê li ser `memchr::memmem` bingeh e.
- Rêgez: Tenê operatorên rêgezî yên bikarhêner û fonksiyonên `regexp_*` `regex` û `fancy-regex` bi kar tînin.
- Dem û UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, herwiha `uuidv4` û `uuidv7`.
- JSONB: Fonksiyonên têkildarî `->`, `->>`, `#>`, `#>>`, `@>`, `?`, li ser `sonic-rs` bingehkirî.
- Hesabkirin û heşkirin: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` û hwd.
- Vektor: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; mîkro-navend bi `VectorFloat32` ya TiKV re yek e.
- Kontrola zêdebûna kapasîteyê û dabeşkirina bi sifirê ji bo hejmarên berfirehkirî yên `i8` heta `u128` bi `anydb_int` re tê spartin.

## Daxistina TiKV

- `ExactPushable`: Operatorên ku semantîka wan bi tevahî hevaheng e, di nav de mantiqa sê-nirxî, `IS NULL`, berawirdkirina hejmarên tam û bînarî ya bi dirêjahiya sabît, `vec_l2_norm` û `vec_dims`.
- `GuardPushable`: Tenê piştî ku qata pêkanînê şertan piştrast dike dikare were daxistin. Operatorên xal-veqetandî daxwaz dikin ku arguman û encam sînordar bin; dabeşkirina hejmarên tam daxwaz dike ku parvekar ne-sifir be û encam zêde nebe; dûrahiyên vektorî daxwaz dikin ku berhevkirina `f32` zêde nebe; dûrahiya kosînusê herwiha daxwaz dike ku vektor ne-sifir be; `numeric` jî daxwaz dike ku hûrbîn ji 38 zêdetir nebe.
- `LocalOnly`: Operatorên ku nikarin bi TiKV re hevaheng bimînin, wek veguhertina xal-veqetandî bo hejmarên tam, `numeric`-ên bê-sînor an yên ji 38 hûrbîn zêdetir, `~`/`~*` yên rêgezî, rêgezên rêzkirinê yên ne-C, `JSONB` û `INET`; herwiha literalên `Int128`/`Uint128`/`Uuid` û parametreyên neguhertî ku kompîlera TiPB nikare pêk bîne.

## Semantîk

- Mantiqa sê-nirxî: `AND` û `OR` bi şertan kurt dibin; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` bi PostgreSQL re yek in.
- Zêdebûna kapasîteyê `22003` vedigere, dabeşkirina bi sifirê jî `22012` vedigere.
- Filtrekirina batçî tenê rêzên ku encama wan `TRUE` e dihêle; vektorên hilbijartinê yên heyî bi awayê bitî têne hevberdan.
