# anydb_expr

Le noyau d'expressions scalaires à calcul pur d'anydb.

L'expression est compilée en un tableau plat de `ExprIr` ; cette même représentation intermédiaire pilote à la fois l'évaluation sur une seule ligne sans allocation et l'évaluation par micro-lots en colonnes basée sur `fearless_simd`. Les fonctions intégrées couvrent les fonctions scalaires courantes de PostgreSQL 19, les types d'entiers étendus et JSONB.

Il ne dépend ni de l'analyseur syntaxique, ni du catalogue, ni du moteur de stockage, et peut fonctionner hors ligne sans connexion à une base de données.

## Utilisation

```rust
use anydb_base::{BatchChunk, Datum, SqlType};
use anydb_expr::{BinaryOp, EvalCtx, ExprId, ExprIr, ExprNode, eval_batch, eval_row};

// Expression constante : 2 + 3, directement stockée dans la section en lecture seule.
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

// La réduction des constantes est effectuée au moment de la compilation.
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

// Évaluation en colonnes : la même représentation intermédiaire filtre les micro-lots et met à jour le vecteur de sélection.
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

Pour un exemple complet, consultez `examples/expr.rs`.

## Fonctionnalités

Aucune fonctionnalité de dialecte n'est activée par défaut ; seules les fonctions scalaires indépendantes du dialecte et la sémantique PostgreSQL sont compilées.

- `pg` : sémantique PostgreSQL et vérification de la descente.
- `mariadb` : arithmétique MariaDB, `ENUM`/`SET`, `YEAR`, conversions de texte vectorielles, JSON et module `MATCH AGAINST`.
- `oracle` : fonctions spécifiques à Oracle, notamment `NVL`, `DECODE`, `TO_CHAR`, ainsi que les branches relatives aux dates et aux expressions régulières.

Chaque crate amont n'active que le dialecte qu'il évalue réellement ; ainsi, les builds de Valkey et du plan de contrôle ne compilent pas les expressions de dialecte SQL.

## Interfaces

- `ExprIr`, `ExprId`, `ExprNode` : un arbre d'expressions plat où les nœuds et les paramètres sont stockés dans deux tableaux distincts, prenant en charge les constantes `'static const` et la réduction au moment de la compilation.
- `EvalCtx`, `eval_row` : évaluation sur une seule ligne, exécutée de manière itérative sur une pile de cadres fixes ; les opérations arithmétiques et de comparaison n'effectuent aucune allocation mémoire.
- `eval_batch`, `eval_batch_project` : évaluation en colonnes par micro-lots ; le filtrage et la projection arithmétique `int4` utilisent le SIMD, mettent à jour `SelVec` et produisent des résultats cohérents avec l'évaluation sur une seule ligne.
- `can_cast`, `type_class` : une matrice de conversion au moment de la compilation permettant de distinguer les conversions implicites, les conversions d'affectation et les conversions explicites.
- `FuncId`, `FUNC_BY_NAME` : registre de fonctions intégrées utilisant le hachage parfait de `phf`.
- `is_tikv_pushable`, `TiKvPushdownPolicy`, `PushdownGuard` : vérificateurs de la sémantique de descente TiKV, mémorisant les sous-expressions communes dans `ExprIr` avec une complexité de `O(V + E)`.
- `SchemaHint`, `ColumnHint` : types statiques des colonnes et des paramètres, précision de `numeric` et règles de tri du texte.

## Fonctions intégrées

- Chaînes : `lower`, `upper`, `casefold`, `length`, `substr`, `strpos`, `replace`, `split_part`, `like`, `ilike`, `format` ; la recherche de sous-chaînes est assurée par `memchr::memmem`.
- Expressions régulières : seuls les opérateurs regex définis par l'utilisateur et les fonctions `regexp_*` utilisent `regex` et `fancy-regex`.
- Date et UUID : `now`, `date_trunc`, `extract`, `age`, `timezone`, ainsi que `uuidv4` et `uuidv7`.
- JSONB : fonctions correspondant à `->`, `->>`, `#>`, `#>>`, `@>` et `?`, prises en charge par `sonic-rs`.
- Mathématiques et hachage : `abs`, `ceil`, `floor`, `round`, `sqrt`, `power`, `crc32`, etc.
- Vecteurs : `vec_l1_distance`, `vec_l2_distance`, `vec_cosine_distance`, `vec_negative_inner_product`, `vec_l2_norm`, `vec_dims` ; le micro-noyau est compatible avec `VectorFloat32` de TiKV.
- La vérification des dépassements et des divisions par zéro pour les entiers étendus (`i8` à `u128`) est déléguée à `anydb_int`.

## Poussée TiKV

- `ExactPushable` : opérateurs dont la sémantique est entièrement équivalente à celle de TiKV, notamment la logique ternaire, `IS NULL`, les comparaisons d'entiers et de binaires de longueur fixe, `vec_l2_norm` et `vec_dims`.
- `GuardPushable` : ne peut être descendu qu'après que la couche d'exécution a prouvé que les conditions requises sont remplies. Les opérateurs à virgule flottante exigent que les opérandes et le résultat soient tous finis ; la division d'entiers exige que le diviseur ne soit pas nul et que le quotient ne déborde pas ; les opérateurs de distance vectorielle exigent que l'accumulation de `f32` ne déborde pas ; la distance cosinus exige en outre que les vecteurs ne soient pas nuls ; `numeric` exige que la précision ne dépasse pas 38 chiffres.
- `LocalOnly` : opérateurs dont la sémantique ne peut être maintenue de manière cohérente avec TiKV, tels que la conversion d'un flottant en entier, les valeurs `numeric` non bornées ou dépassant 38 chiffres, les opérateurs d'expressions régulières `~`/`~*`, les règles de tri autres que C, `JSONB` et `INET`, ainsi que les littéraux `Int128`/`Uint128`/`Uuid` et les paramètres non remplacés que le compilateur TiPB ne peut pas générer.

## Sémantique

- Logique ternaire : `AND` et `OR` prennent en charge l'évaluation paresseuse ; `NOT`, `IS [NOT] DISTINCT FROM`, `CASE`, `COALESCE` et `NULLIF` suivent la sémantique PostgreSQL.
- Le dépassement renvoie `22003` ; la division par zéro renvoie `22012`.
- Le filtrage par lots ne conserve que les lignes dont le résultat est `TRUE` ; le vecteur de sélection existant subit une opération ET bit à bit.
