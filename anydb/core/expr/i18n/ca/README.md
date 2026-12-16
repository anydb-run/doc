# anydb_expr

El nucli d'expressions escalars de càlcul pur d'anydb.

Les expressions es compilen en una seqüència plana d'`ExprIr`; el mateix IR gestiona tant l'avaluació d'una sola fila sense allocació com l'avaluació de microlots columnars basada en `fearless_simd`. Les funcions integrades cobreixen els escalars habituals de PostgreSQL 19, els enters estesos i JSONB.

No depèn de cap analitzador sintàctic, catàleg ni motor d'emmagatzematge, i es pot executar fora de línia sense cap connexió a la base de dades.

## Ús

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expressió constant: 2 + 3, resideix directament al segment de només lectura.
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

// El plegament de constants es completa en temps de compilació.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Avaluació d'una sola fila: els valors de les columnes els proporciona el context d'avaluació.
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

// Avaluació columnar: el mateix IR filtra un microlot i actualitza el vector de selecció.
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

Consulteu `examples/expr.rs` per veure un exemple complet.

## Funcionalitats

Per defecte, no s'habilita cap funcionalitat específica de dialecte; només es compilen el nucli escalar independent del dialecte i la semàntica de PostgreSQL.

- `pg`: Semàntica de PostgreSQL i determinació de l'enviament cap avall.
- `mariadb`: Aritmètica de MariaDB, `ENUM`/`SET`, `YEAR`, conversió de text vectorial, JSON i el mòdul `MATCH AGAINST`.
- `oracle`: Funcions específiques d'Oracle, incloses `NVL`, `DECODE`, `TO_CHAR` i les variants de dates i expressions regulars.

Cada crate amont només habilita els dialectes que realment avalua; per tant, les compilacions de Valkey i del pla de control no compilen expressions de dialectes SQL.

## Interfícies

- `ExprIr`, `ExprId`, `ExprNode`: un arbre d'expressions pla on els nodes i els arguments s'emmagatzemen en dos talls separats, compatible amb constants `'static const` i amb la reducció en temps de compilació.
- `EvalCtx`, `eval_row`: avaluació d'una sola fila executada iterativament sobre un marc d'apilament fix; les operacions aritmètiques i les comparacions no realitzen cap assignació.
- `eval_batch`, `eval_batch_project`: avaluació per microlots columnars; el filtratge i les projeccions aritmètiques amb `int4` utilitzen SIMD, actualitzen `SelVec` i produeixen resultats coherents amb l'avaluació d'una sola fila.
- `can_cast`, `type_class`: una matriu de conversió en temps de compilació que distingeix entre conversió implícita, per assignació i explícita.
- `FuncId`, `FUNC_BY_NAME`: un registre de funcions integrades que utilitza el funcionament perfecte de `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinació de la semàntica d'enviament a TiKV, emmagatzemada en memòria per subexpressions comunes dins de `ExprIr` amb una complexitat d'`O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipus estàtic, precisió `numeric` i col·lació de text per a columnes i paràmetres.

## Funcions integrades

- Cadenes: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; la cerca de subcadenes es basa en `memchr::memmem`.
- Expressions regulars: només els operadors regex definits per l'usuari i les funcions `regexp_*` utilitzen `regex` i `fancy-regex`.
- Hora i UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, així com `uuidv4` i `uuidv7`.
- JSONB: funcions equivalents a `->`, `->>`, `#>`, `#>>`, `@>` i `?`, basades en `sonic-rs`.
- Matemàtiques i funcions de hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32` i més.
- Vectors: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; el microkernel és compatible amb `VectorFloat32` de TiKV.
- Les comprovacions de desbordament i de divisió per zero per a enteros ampliats (`i8` fins a `u128`) es deleguen a `anydb_int`.

## Enviament a TiKV

- `ExactPushable`: operadors la semàntica dels quals és totalment equivalent a la de TiKV, inclosa la lògica de tres valors, `IS NULL`, les comparacions d'enters i de binaris de longitud fixa, `vec_l2_norm` i `vec_dims`.
- `GuardPushable`: només es pot empenyer després que la capa d'execució comprovi les condicions requerides. Els operadors de coma flotant exigeixen que els operadors i els resultats siguin finits; la divisió d'enters exigeix un divisor diferent de zero i un quocient que no desbordi; els operadors de distància vectorial exigeixen que l'acumulació `f32` no desbordi; la distància del cosinus exigeix, a més, vectors diferents de zero; `numeric` exigeix una precisió que no superi els 38 dígits.
- `LocalOnly`: operadors que no es poden mantenir coherents amb TiKV, com ara la conversió de coma flotant a enter, valors `numeric` il·limitats o de més de 38 dígits, les expressions regulars `~`/`~*`, les col·locacions que no siguin C, `JSONB` i `INET`, així com els literals `Int128`/`Uint128`/`Uuid` i els paràmetres no substituïts que el compilador TiPB no pugui emetre.

## Semàntica

- Lògica de tres valors: `AND` i `OR` fan circuit curt; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` i `NULLIF` segueixen la semàntica de PostgreSQL.
- El desbordament retorna `22003`; la divisió per zero retorna `22012`.
- El filtratge per lots conserva únicament les files el resultat de les quals sigui `TRUE`; un vector de selecció existent s'interseca bit a bit.
