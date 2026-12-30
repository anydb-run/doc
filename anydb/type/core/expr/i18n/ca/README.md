# anydb_expr

El nucli d'expressions escalars de càlcul pur d'anydb.

L'expressió es compila en un tallat aplanat d'`ExprIr`; aquesta mateixa representació intermèdia impulsa tant l'avaluació d'una sola fila sense allocacions com l'avaluació columnar en micropartides basada en `fearless_simd`. Les funcions integrades cobreixen les funcions escalars habituals de PostgreSQL 19, els enters d'extensió i JSONB.

No depèn del parser, del catàleg ni del motor d'emmagatzematge; pot executar-se fora de línia sense connexió a cap base de dades.

## Ús

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expressió constant: 2 + 3, allotjada directament en un segment de només lectura.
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

// La reducció de constants es completa en temps de compilació.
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

// Avaluació columnar: la mateixa representació intermèdia filtra les micropartides i actualitza el vector de selecció.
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

Per a un exemple complet, consulteu `examples/expr.rs`.

## Funcionalitats

Per defecte no s'activa cap característica de dialecte; només es compilen els nuclis escalars independents del dialecte i la semàntica de PostgreSQL.

- `pg`: semàntica de PostgreSQL i determinació de la descàrrega (pushdown).
- `mariadb`: aritmètica de MariaDB, `ENUM`/`SET`, `YEAR`, conversió de text vectorial, JSON i el mòdul `MATCH AGAINST`.
- `oracle`: funcions pròpies d'Oracle, inclosos `NVL`, `DECODE`, `TO_CHAR`, dates i les variants d'expressions regulars.

Cada crate amunt només activa els dialectes que avaluï realment; per tant, les compilacions de Valkey i del pla de control no compilen expressions de dialectes SQL.

## Interfícies

- `ExprIr`, `ExprId`, `ExprNode`: un arbre d'expressions aplanat en què els nodes i els paràmetres es guarden en dos tallats separats, compatible amb constants `'static const` i reducció en temps de compilació.
- `EvalCtx`, `eval_row`: avaluació d'una sola fila que s'executa iterativament sobre un marc de pila fix; les operacions aritmètiques i de comparació no allocen memòria.
- `eval_batch`, `eval_batch_project`: avaluació columnar en micropartides; el filtratge i la projecció aritmètica d'`int4` fan servir SIMD, actualitzen `SelVec` i generen resultats coherents amb l'avaluació d'una sola fila.
- `can_cast`, `type_class`: una matriu de conversió en temps de compilació per distingir entre conversió implícita, conversió per assignació i conversió explícita.
- `FuncId`, `FUNC_BY_NAME`: registre de funcions integrades que fa servir un hash perfecte de `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard`: determinadors de la semàntica de descàrrega de TiKV que memoritzen les subexpressions comunes dins d'`ExprIr`, amb una complexitat d'`O(V + E)`.
- `SchemaHint`, `ColumnHint`: tipus estàtics de columnes i paràmetres, precisió de `numeric` i regles de col·lació de text.

## Funcions integrades

- Cadenes de text: `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format`; la cerca de subcadenes està impulsada per `memchr::memmem`.
- Expressions regulars: només els operadors regex definits per l'usuari i les funcions `regexp_*` fan servir `regex` i `fancy-regex`.
- Temps i UUID: `now`, `date_trunc`, `extract`, `age`, `timezone`, així com `uuidv4` i `uuidv7`.
- JSONB: funcions equivalents a `->`, `->>`, `#>`, `#>>`, `@>` i `?`, impulsades per `sonic-rs`.
- Matemàtiques i hash: `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, etc.
- Vectors: `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims`; el micronucli és coherent amb `VectorFloat32` de TiKV.
- La comprovació de desbordament i divisió per zero per als enters d'extensió (`i8` a `u128`) es delega a `anydb_int`.

## Enviament a TiKV

- `ExactPushable`: operadors amb semàntica exactament equivalent a la de TiKV, inclosa la lògica de tres valors, `IS NULL`, comparacions d'enters i binaris de longitud fixa, `vec_l2_norm` i `vec_dims`.
- `GuardPushable`: només es pot descarregar quan la capa d'execució ha demostrat que es compleixen les condicions requerides. Els operadors de flotant exigeixen que els operands i el resultat siguin valors finits; la divisió d'enters exigeix que el divisor no sigui zero i que el quocient no es desbordi; els operadors de distància vectorial exigeixen que l'acumulació de `f32` no es desbordi; la distància cosinusoidal també exigeix que el vector no sigui nul; `numeric` exigeix que la precisió no superi els 38 dígits.
- `LocalOnly`: operadors que no poden mantenir coherència semàntica amb TiKV, com ara la conversió de flotant a enter, valors `numeric` sense límit o de més de 38 dígits, els operadors d'expressions regulars `~`/`~*`, regles de col·lació que no siguin C, `JSONB` i `INET`, així com literals `Int128`/`Uint128`/`Uuid` i paràmetres no substituïts que el compilador TiPB no pugui generar.

## Semàntica

- Lògica de tres valors: `AND` i `OR` admeten avaluació amb curtcircuit; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` i `NULLIF` segueixen la semàntica de PostgreSQL.
- El desbordament retorna `22003`; la divisió per zero retorna `22012`.
- El filtratge per lots només conserva les files el resultat de les quals és `TRUE`; el vector de selecció existent es combina amb AND bit a bit.
