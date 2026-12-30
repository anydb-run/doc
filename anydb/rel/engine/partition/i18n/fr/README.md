# anydb_partition

La couche de partitionnement déclarative d'anydb.

`RANGE`, `LIST`, `HASH` et les sous-partitions multi-niveaux partagent un répertoire de partitions unique. Chaque partition possède un `phys_table_id` indépendant ; `DROP PARTITION` ne détruit qu'une seule plage physique, avec un temps d'exécution indépendant du nombre historique de lignes.

L'élagage des partitions ne dépend pas de `TypePartitionTableScan`, non encore implémenté dans TiKV : le planificateur élimine d'abord selon les prédicats, puis développe les partitions atteintes en `Append` à concurrence bornée. Le routage par plage est une recherche dichotomique sur des bornes contiguës, le routage par liste une recherche de n-uplet normalisé, le routage par hachage une recherche par modulo.

Un `UPDATE` inter-partitions interdit l'engagement en une phase lorsque la table physique source et la table physique cible diffèrent ; il passe systématiquement par une transaction Percolator. Pour la mise à jour des vues matérialisées et la maintenance incrémentale CDC, voir `anydb_ddl`.

## Utilisation

```rust
use anydb_base::ColId;
use anydb_partition::{
  AppendPlan, BoundValue, FanoutBudget, PartBound, PartPred, PartValue, Partition,
  PartitionDirectory, PartitionHost, PartitionMeta, PartitionScheme, PartitionStrategy,
  ScanReq, SchemeCfg,
};

fn directory() -> anydb_partition::Result<PartitionDirectory> {
  let scheme = PartitionScheme::new(
    SchemeCfg::new(
      "orders",
      1,
      1,
      vec![ColId::new(1)],
      PartitionStrategy::Range,
    ),
    vec![
      Partition::new(
        PartitionMeta::new("orders_2025", 11, 1001),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(1))],
          upper: vec![BoundValue::Value(PartValue::Int(100))],
        },
      ),
      Partition::new(
        PartitionMeta::new("orders_2026", 12, 1002),
        PartBound::Range {
          lower: vec![BoundValue::Value(PartValue::Int(100))],
          upper: vec![BoundValue::Value(PartValue::Int(200))],
        },
      ),
    ],
  )?;
  Ok(PartitionDirectory::new(scheme))
}

async fn scan_window<H: PartitionHost>(
  host: &H,
  dir: &PartitionDirectory,
  order_id: i64,
) -> anydb_partition::Result<usize> {
  let leaf = dir.route(&[vec![PartValue::Int(order_id)]])?;
  let pruned = dir.prune(&[PartPred::Point(vec![PartValue::Int(order_id)])])?;
  let plan = AppendPlan::new(pruned);
  // N'émet qu'un seul balayage lorsqu'une partition est atteinte ; même avec des dizaines de milliers de partitions, la fenêtre reste dans la limite budgétée.
  let outcome = plan
    .execute(host, &FanoutBudget::balanced(), &ScanReq::full(leaf.phys_table_id))
    .await?;
  Ok(outcome.row_cnt)
}
```

## Interface

### Répertoire de partitions

- `SchemeCfg`, `PartitionScheme::new` : déclare la clé de partition, la stratégie et l'identité de la table racine ; valide à la construction la largeur, le type et les chevauchements des bornes.
- `PartitionMeta` : nom de partition, identifiant logique de table, identifiant physique de table, éventuelle surcharge de `TierPolicy` et état du cycle de vie.
- `PartitionDirectory::route` : achemine vers la partition feuille selon la clé de partition de chaque niveau, utilisé par `INSERT`/`UPDATE`.
- `PartitionDirectory::prune` : élague selon `PartPred` et renvoie la liste des partitions feuilles ordonnées par plage ; les partitions `Detached` sont exclues automatiquement.
- `PartitionDirectory::attach`, `create_default` : avant l'ajout d'une partition, balaye les lignes existantes de la partition `DEFAULT` et rejette si elles tombent dans une nouvelle borne ou une partition explicite.
- `PartitionDirectory::set_tier_policy` : surcharge la politique de niveau de table par partition ; les partitions `Hash` refusent le cloisonnement automatique par plage.
- `begin_detach`, `poll_detach`, `drop_partition` : détachement en deux phases ; rejette d'abord les nouvelles écritures et attend l'assèchement des transactions existantes sur chaque table physique feuille de ce sous-arbre, puis détruit ces tables physiques ; en cas d'échec, l'appel est répétable.
- `PartitionDirectory::publication_identity` : lorsque `publish_via_partition_root` est vrai, l'identifiant logique de table correspond à la table racine, tandis que l'identifiant physique pointe toujours vers la partition feuille.

### Éventail et arrêt précoce ordonné

- `FanoutBudget` : encapsule la fenêtre adaptative de `kv/flow` ; `max_in_flight` fixe le plafond de concurrence par fenêtre.
- `AppendPlan::execute` : soumet les balayages par fenêtre ; l'hôte les exécute en parallèle à l'intérieur de chaque fenêtre. Le nombre de fenêtres croît linéairement avec celui des partitions, tandis que le nombre de balayages simultanés reste borné.
- `AppendPlan::execute_stream` : remet chaque page à l'appelant dès qu'elle est terminée, sans conserver les lignes des partitions précédentes ; si le rappel renvoie `ControlFlow::Break`, l'exécution s'arrête immédiatement, sans balayer les partitions suivantes, et vérifie le budget de l'instruction au début de chaque fenêtre.
- `OrderedAppendPlan` : lorsque `ORDER BY` débute par la clé de partition de plage complète et qu'aucun prédicat de filtrage résiduel ne subsiste, balaye dans l'ordre des partitions avec terminaison anticipée ; une partition par défaut, une stratégie non par plage ou un tri non aligné ramène automatiquement à un `Append` ordinaire. Une page non épuisée est considérée comme une violation du contrat de l'hôte.

### Déplacement inter-partitions

- `MovePlan` : chemins source/cible, clés de partition à deux niveaux, ancienne et nouvelle ligne avec leurs entrées d'indexe, contraintes d'unicité à re-vérifier.
- `move_row` : verrouille l'ancienne ligne et vérifie que sa valeur correspond à celle du plan, supprime l'ancienne ligne et ses entrées d'indexe, valide les bornes et contraintes d'unicité de la destination, insère la nouvelle ligne et ses entrées d'indexe, déclenche `BEFORE UPDATE`, `BEFORE/AFTER DELETE`, `BEFORE/AFTER INSERT` et `RETURNING` dans l'ordre PostgreSQL ; l'événement `BEFORE UPDATE` porte à la fois les valeurs OLD et NEW. En cas de divergence de la valeur verrouillée, renvoie `40001` pour éviter de déplacer une ligne déjà modifiée de façon concurrente.
- Lorsque les tables physiques source et cible diffèrent, `MoveTxnReq::forbid_one_pc` est toujours vrai ; le back-end signale une erreur si un engagement en une phase est malgré tout renvoyé.
- `MoveHost` : rôle hôte `!Send` assurant le verrouillage, la lecture/écriture des lignes et index, la détection d'unicité et l'exécution des déclencheurs au sein d'une transaction.
