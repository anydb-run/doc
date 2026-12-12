# anydb_expr

Nucli d'expressions escalars de càlcul pur d'anydb.

Les expressions es compilen en un tall plan `ExprIr`; el mateix IR impulsa simultàniament l'avaluació d'una sola fila sense allocació i l'avaluació en microllots columnars basada en `fearless_simd`. Les funcions integrades cobreixen els escalars habituals de PostgreSQL 19, els enters d'extensió i el JSONB.

No depèn d'analitzadors, catàlegs ni motors d'emmagatzematge; pot executar-se fora de línia sense connexió a cap base de dades.

## Ús

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expressió constant: 2 + 3, allotjada directament en el segment de només lectura.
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

// La plegada de constants es completa en temps de compilació.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Avaluació d'una sola fila: els valors de columna els aporta el context d'avaluació.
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

// Avaluació columnar: el mateix IR filtra els microllots i actualitza el vector de selecció.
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

Per a un exemple complet, vegeu `examples/expr.rs`.

## Funcionalitats

Per defecte no s'activa cap funcionalitat de dialecte; només es compilen el nucli escalar independent del dialecte i la semàntica de PostgreSQL.

- `pg`: semàntica de PostgreSQL i determinació de la descàrrega.
- `mariadb`: aritmètica de MariaDB, `ENUM`/`SET`, `YEAR`, conversió de vector a text, JSON i mòdul `MATCH AGAINST`.
- `oracle`: funcions pròpies d'Oracle, incloses `NVL`, `DECODE`, `TO_CHAR`, dates i branques d'expressions regulars.

Cada crate de nivell superior només activa el dialecte que realment avaluï; per tant, Valkey i les compilacions de la capa de control no compilen expressions de dialecte SQL.

## Interfícies

- `ExprIr`, `ExprId`, `ExprNode`: arbre d'expressions plan, amb els nodes i els paràmetres emmagatzemats en dos talls separats; admet constants `'static const` i plegada en temps de compilació.
- `EvalCtx`, `eval_row`: avaluació d'una sola fila, execució iterativa amb un marc d'apilament fix; l'aritmètica i les comparacions no fan cap allocació.
- `eval_batch`, `eval_batch_project`: avaluació en microllots columnars; el filtratge i la projecció aritmètica amb `int4` recorren a SIMD, actualitzen `SelVec` i donen resultats coherents amb l'avaluació d'una sola fila.
- `can_cast`, `type_class`: matriu de conversió en temps de compilació, que distingeix entre implícites, d'assignació i explícites.
- `FuncId`, `FUNC_BY_NAME`: registre de funcions integrades amb hash perfecte mitjançant `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinació de la semàntica de descàrrega de TiKV, amb memorització per subexpressions comunes de `ExprIr` i complexitat `O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipus estàtics de les columnes i els paràmetres, precisió de `numeric` i regles de col·lació textual.

## Funcions integrades

- Cadenes: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; la cerca de subcadenes es basa en `memchr::memmem`.
- Expressions regulars: només l'operador regular definit per l'usuari i les funcions `regexp_*` fan servir `regex` i `fancy-regex`.
- Data i hora i UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, així com `uuidv4` i `uuidv7`.
- JSONB: funcions corresponents a `->`, `->>`, `#>`, `#>>`, `@>` i `?`, basades en `sonic-rs`.
- Matemàtiques i hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, etc.
- Vectors: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; els micronuclis són compatibles amb `VectorFloat32` de TiKV.
- La comprovació de desbordament i divisió per zero per als enters d'extensió, d'`i8` a `u128`, es delega a `anydb_int`.

## Descàrrega a TiKV

- `ExactPushable`: operadors amb semàntica totalment equivalent, com ara lògica de tres valors, `IS NULL`, comparacions d'enters i binaris de longitud fixa, `vec_l2_norm` i `vec_dims`.
- `GuardPushable`: només es poden descarregar un cop la capa d'execució ha demostrat les condicions necessàries. Els operadors de flotant exigeixen que els operands i el resultat siguin finits; la divisió d'enters exigeix que el divisor no sigui zero i que el quocient no es desbordi; les distàncies vectorials exigeixen que la suma d'`f32` no es desbordi; la distància cosinusoidal exigeix, a més, vectors no nuls; i `numeric` exigeix que la precisió no superi 38.
- `LocalOnly`: operadors que no poden mantenir la coherència amb TiKV, com ara la conversió de flotants a enters, `numeric` sense límit o amb més de 38 dígits, `~`/`~*` d'expressions regulars, regles de col·lació que no siguin C, `JSONB` i `INET`; també hi ha literals d'`Int128`/`Uint128`/`Uuid` que el compilador de TiPB no pot materialitzar ni paràmetres no substituïts.

## Semàntica

- Lògica de tres valors: `AND` i `OR` fan curtcircuit; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` són coherents amb PostgreSQL.
- El desbordament retorna `22003` i la divisió per zero retorna `22012`.
- El filtratge en lot només conserva les files amb resultat `TRUE`; si ja hi ha un vector de selecció, es calcula la intersecció bit a bit.
