# anydb_expr

Le noyau d'expressions scalaires à calcul pur d'anydb.

Les expressions sont compilées en un segment plat de `ExprIr` ; le même IR pilote à la fois l'évaluation sur une seule ligne sans allocation et l'évaluation par micro-lots colonnaires basée sur `fearless_simd`. Les fonctions intégrées couvrent les scalaires courants de PostgreSQL 19, les entiers étendus et JSONB.

Il ne dépend ni d'un analyseur syntaxique, ni d'un catalogue, ni d'un moteur de stockage, et peut s'exécuter hors ligne sans connexion à une base de données.

## Utilisation

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expression constante : 2 + 3, résidant directement dans le segment en lecture seule.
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

// Le pliage de constantes est effectué au moment de la compilation.
const SUM_FOLDED: Option<i64> = SUM.fold_i64(ExprId(2));
assert_eq!(SUM_FOLDED, Some(5));

// Évaluation sur une seule ligne : les valeurs des colonnes sont fournies par le contexte d'évaluation.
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

// Évaluation colonnaire : le même IR filtre un micro-lot et met à jour le vecteur de sélection.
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

Consultez `examples/expr.rs` pour un exemple complet.

## Fonctionnalités

Par défaut, aucune fonctionnalité de dialecte n'est activée ; seuls le noyau scalaire indépendant du dialecte et la sémantique PostgreSQL sont compilés.

- `pg` : Sémantique PostgreSQL et détermination de la descente de prédicats.
- `mariadb` : Arithmétique MariaDB, `ENUM`/`SET`, `YEAR`, conversion de texte vectoriel, JSON et module `MATCH AGAINST`.
- `oracle` : Fonctions spécifiques à Oracle, notamment `NVL`, `DECODE`, `TO_CHAR`, ainsi que les branches relatives aux dates et aux expressions régulières.

Chaque crate en amont n'active que les dialectes qu'elle évalue réellement ; les builds Valkey et du plan de contrôle ne compilent donc pas les expressions de dialectes SQL.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode` : un arbre d'expressions plat où les nœuds et les arguments sont stockés dans deux tranches distinctes, prenant en charge les constantes `'static const` et le pliage à la compilation.
- `EvalCtx`, `eval_row` : évaluation sur une seule ligne, exécutée de manière itérative sur un stack frame fixe ; les opérations arithmétiques et les comparaisons n'effectuent aucune allocation.
- `eval_batch`, `eval_batch_project` : évaluation par micro-lots colonnaires ; le filtrage et les projections arithmétiques `int4` utilisent le SIMD, mettent à jour le `SelVec` et produisent des résultats cohérents avec l'évaluation sur une seule ligne.
- `can_cast`, `type_class` : une matrice de conversion à la compilation distinguant les conversions implicites, d'affectation et explicites.
- `FuncId`, `FUNC_BY_NAME` : un registre de fonctions intégrées utilisant le hachage parfait `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard` : détermination de la sémantique de poussée TiKV, mémoïsée sur les sous-expressions communes dans `ExprIr` avec une complexité de `O(V + E)`.
- `SchemaHint`, `ColumnHint` : type statique, précision `numeric` et collation de texte pour les colonnes et les paramètres.

## Fonctions intégrées

- Chaînes : `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format` ; la recherche de sous-chaînes est assurée par `memchr::memmem`.
- Expressions régulières : seuls les opérateurs regex définis par l'utilisateur et les fonctions `regexp_*` utilisent `regex` et `fancy-regex`.
- Date et UUID : `now`, `date_trunc`, `extract`, `age`, `timezone`, ainsi que `uuidv4` et `uuidv7`.
- JSONB : fonctions correspondant à `->`, `->>`, `#>`, `#>>`, `@>` et `?`, assurées par `sonic-rs`.
- Mathématiques et hachage : `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, et plus encore.
- Vecteurs : `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims` ; le micro-noyau est cohérent avec le `VectorFloat32` de TiKV.
- Les vérifications de dépassement et de division par zéro pour les entiers étendus (`i8` à `u128`) sont déléguées à `anydb_int`.

## Poussée TiKV

- `ExactPushable` : opérateurs dont la sémantique est entièrement équivalente à celle de TiKV, y compris la logique à trois valeurs, `IS NULL`, les comparaisons d'entiers et de binaires de longueur fixe, `vec_l2_norm` et `vec_dims`.
- `GuardPushable` : poussable uniquement après que la couche d'exécution a prouvé les conditions requises. Les opérateurs à virgule flottante exigent que les opérandes et les résultats soient finis ; la division entière exige un diviseur non nul et un quotient qui ne déborde pas ; les opérateurs de distance vectorielle exigent que l'accumulation `f32` ne déborde pas ; la distance cosinus exige en outre des vecteurs non nuls ; `numeric` exige une précision ne dépassant pas 38 chiffres.
- `LocalOnly` : opérateurs ne pouvant être maintenus cohérents avec TiKV, tels que la conversion de flottant en entier, les valeurs `numeric` non bornées ou de plus de 38 chiffres, les expressions régulières `~`/`~*`, les collations non-C, `JSONB` et `INET`, ainsi que les littéraux `Int128`/`Uint128`/`Uuid` et les paramètres non remplacés que le compilateur TiPB ne peut pas émettre.

## Sémantique

- Logique à trois valeurs : `AND` et `OR` procèdent par court-circuit ; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` et `NULLIF` suivent la sémantique de PostgreSQL.
- Le dépassement renvoie `22003` ; la division par zéro renvoie `22012`.
- Le filtrage par lot ne conserve que les lignes dont le résultat est `TRUE` ; un vecteur de sélection existant est intersecté bit à bit.
