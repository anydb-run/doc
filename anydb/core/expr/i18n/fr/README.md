# anydb_expr

Noyau d'expressions scalaires purement calculatoires pour anydb.

Les expressions sont compilées en une tranche plate `ExprIr` ; le même IR pilote simultanément l'évaluation sur ligne unique sans allocation et l'évaluation par micro-lots colonnaire basée sur `fearless_simd`. Les fonctions intégrées couvrent les scalaires courants de PostgreSQL 19, les types entiers étendus et JSONB.

Sans dépendance au parseur, au catalogue ni au moteur de stockage, il peut s'exécuter hors ligne, sans connexion à une base de données.

## Utilisation

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expression constante : 2 + 3, résidant directement dans la section en lecture seule.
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

// Le pliage de constantes s'effectue à la compilation.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Évaluation sur ligne unique : les valeurs de colonne sont fournies par le contexte d'évaluation.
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

// Évaluation colonnaire : le même IR filtre les micro-lots et met à jour le vecteur de sélection.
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

Pour un exemple complet, voir `examples/expr.rs`.

## Fonctionnalités

Par défaut, aucune fonctionnalité propre à un dialecte n'est activée ; seuls le noyau scalaire indépendant du dialecte et la sémantique PostgreSQL sont compilés.

- `pg` : sémantique PostgreSQL et détermination de la descente.
- `mariadb` : arithmétique MariaDB, `ENUM`/`SET`, `YEAR`, conversions de texte vectorielles, JSON et module `MATCH AGAINST`.
- `oracle` : fonctions spécifiques à Oracle, notamment `NVL`, `DECODE`, `TO_CHAR`, ainsi que les branches relatives aux dates et aux expressions régulières.

Chaque crate de niveau supérieur n'active que le dialecte qu'elle évalue réellement ; Valkey et la construction du plan de contrôle ne compilent donc pas les expressions de dialecte SQL.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode` : arbre d'expressions plat, où les nœuds et les paramètres sont stockés séparément dans deux tranches ; prend en charge les constantes `'static const` et le pliage à la compilation.
- `EvalCtx`, `eval_row` : évaluation sur ligne unique, exécution itérative à l'aide d'une pile de cadres fixes ; aucune allocation n'est effectuée pour l'arithmétique et les comparaisons.
- `eval_batch`, `eval_batch_project` : évaluation par micro-lots colonnaire ; le filtrage et la projection arithmétique `int4` utilisent le SIMD, mettent à jour `SelVec` et produisent des résultats identiques à l'évaluation sur ligne unique.
- `can_cast`, `type_class` : matrice de conversion à la compilation, distinguant les conversions implicites, d'affectation et explicites.
- `FuncId`, `FUNC_BY_NAME` : registre de fonctions intégrées utilisant le hachage parfait de `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard` : détermination de la sémantique de descente TiKV, mémorisée par sous-expression commune dans `ExprIr`, avec une complexité de `O(V + E)`.
- `SchemaHint`, `ColumnHint` : types statiques des colonnes et des paramètres, précision de `numeric` et règles de tri textuel.

## Fonctions intégrées

- Chaînes : `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format` ; la recherche de sous-chaînes repose sur `memchr::memmem`.
- Expressions régulières : seuls l'opérateur utilisateur de regex et les fonctions `regexp_*` utilisent `regex` et `fancy-regex`.
- Temps et UUID : `now`, `date_trunc`, `extract`, `age`, `timezone`, ainsi que `uuidv4` et `uuidv7`.
- JSONB : fonctions correspondant à `->`, `->>`, `#>`, `#>>`, `@>`, `?`, basées sur `sonic-rs`.
- Mathématiques et hachage : `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, etc.
- Vecteurs : `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims` ; les micro-cœurs sont compatibles avec `VectorFloat32` de TiKV.
- La vérification des dépassements et des divisions par zéro pour les types entiers étendus de `i8` à `u128` est déléguée à `anydb_int`.

## Descente TiKV

- `ExactPushable` : opérateurs dont la sémantique est entièrement équivalente, notamment la logique ternaire, `IS NULL`, les comparaisons entre entiers et binaires de longueur fixe, `vec_l2_norm` et `vec_dims`.
- `GuardPushable` : ne peut être descendu qu'après preuve des conditions par la couche d'exécution. Les opérateurs flottants exigent que les opérandes et le résultat soient finis ; la division entière exige que le diviseur soit non nul et que le quotient ne déborde pas ; les distances vectorielles exigent que l'accumulation de `f32` ne déborde pas ; la distance cosinus exige en outre des vecteurs non nuls ; `numeric` exige que la précision ne dépasse pas 38.
- `LocalOnly` : opérateurs incompatibles avec TiKV, tels que la conversion de flottants en entiers, les types `numeric` non bornés ou de plus de 38 bits, les regex `~`/`~*`, les règles de tri non C, `JSONB` et `INET`, ainsi que les littéraux `Int128`/`Uint128`/`Uuid` et les paramètres non remplacés que le compilateur TiPB ne peut pas traiter.

## Sémantique

- Logique ternaire : `AND` et `OR` court-circuitent ; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE`, `NULLIF` sont conformes à PostgreSQL.
- Le dépassement renvoie `22003` ; la division par zéro renvoie `22012`.
- Le filtrage par lots ne conserve que les lignes dont le résultat est `TRUE` ; les vecteurs de sélection existants sont combinés par intersection bit à bit.
