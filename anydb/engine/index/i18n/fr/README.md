# anydb_index

Indexes secondaires, valeurs de cluster, indexes vectoriels et remplissage en ligne d'anydb.

Le codage des clés et des valeurs est strictement aligné sur `IndexScanExecutor` de TiKV 9 : les index de cluster uniques sont écrits dans `IndexValueForClusteredIndexVersion1` ; pour les index ordinaires, le handle est ajouté à la fin de la clé. Les options `NULLS DISTINCT` et `NULLS NOT DISTINCT` de PostgreSQL ont toutes deux une sémantique bien définie. Les index partiels et les index d'expression sont évalués localement avant l'écriture ; les colonnes couvertes par `INCLUDE` sont stockées sous forme de valeurs locales et décodées par `KvScan`, sans être déléguées à TiKV.

L'index vectoriel fournit une table de voisinage KV et un format binaire `VectorFloat32`. Les données sont partitionnées selon `[0x04, scope]` du Mode A et prennent en charge les recherches par distance L2, similarité cosinus et produit scalaire. La création en ligne suit la machine à états `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public` ; seul l'état `Public` est visible par l'optimiseur.

## Utilisation

```rust
use anydb_base::{ColId, IndexId, OwnedDatum, OrgId};
use anydb_index::{Handle, IndexSpec, Row};

fn build() -> Result<(), anydb_index::Error> {
  let spec = IndexSpec::new(
    OrgId::new(1),
    1024,
    None,
    IndexId::new(7),
    vec![ColId::new(1)],
  )
  .with_unique(true);

  let row = Row::new().with_field(ColId::new(1), OwnedDatum::Int8(42));
  let entry = spec
    .entry(&row, &Handle::Int(42))?
    .ok_or(anydb_index::Error::CorruptEntry("row rejected"))?;

  // Décode les colonnes de clé, les colonnes INCLUDE et le handle, sans nécessiter de retour à la table.
  let decoded = spec.decode(&entry)?;
  assert_eq!(decoded.handle, Handle::Int(42));
  Ok(())
}
```

## Interfaces

### Clés et valeurs

- `index_key` : `t{phys_id}_i{index_id}{scope?}{key columns}{handle?}`.
- `Handle` : `Int` sur huit octets fixes ; `Common` (incluant toutes les tables du Mode A) utilise l'en-tête versionné `tail_len | 125 | 1 | 127 | u16_be(len)`.
- `IndexSpec::entry` : détermine, selon `UNIQUE NULLS [NOT] DISTINCT`, s'il faut ajouter le handle et le marqueur de valeur ; `IndexSpec::key_of` ne code que la clé, pour réutilisation lors de suppressions et de mises à jour d'index.
- `IndexSpec` met en cache le préfixe de clé partagé lors de sa première utilisation ; les entrées et décodages ultérieurs n'effectuent donc plus de vérification répétée du format.
- `IndexSpec::decode` : restaure les colonnes de clé, les colonnes `INCLUDE` et le handle.
- `supports_tikv_index_pushdown` : renvoie `false` lorsqu'il existe des colonnes `INCLUDE`.

### Index partiels et index d'expression

- `ExprPlan` : compilé à partir des octets du répertoire par `compile_expr`, et réutilise l'évaluation de l'IR aplati de `anydb_expr`.
- `Maintainer::on_update` : lorsque le prédicat passe de `false/NULL` à `true` ou inversement, seules les entrées correspondantes sont ajoutées ou supprimées.

### Index vectoriels

- `KvHnsw` : intervalles de clés pour les lignes de voisinage, les lignes de vecteurs, les lignes tombales et la file d'attente de fusion ; le scope du Mode A assure une isolation naturelle.
- `KvHnswIndex::put_node`, `enqueue`, `flush_delta`, `mark_tombstone`, `search` : écriture, fusion, tombales et recherche ; la recherche complète le voisinage borné sur le graphe creux et ne dégénère pas en balayage complet des vecteurs.
- `KvHnswIndex::with_logical_prefix` : remplace le préfixe de table physique SQL par le préfixe logique du callant, permettant à des moteurs non SQL tels que Valkey Search de partager la même implémentation dans des organisations et des domaines de recyclage distincts.
- `KvHnswIndex::with_hnsw_params` : spécifie les valeurs de `M` et `EF_CONSTRUCTION` utilisées lors de l'écriture initiale de la ligne de configuration.
- `UpperLayerCache` : cache en lecture seule des lignes de voisinage basé sur `BoundedLru` ; en cas de succès, aucune lecture supplémentaire de lignes tombales n'est effectuée, et la fusion invalide uniquement les clés modifiées.

### Remplissage en ligne

- `IndexState` : `Absent`, `DeleteOnly`, `WriteOnly`, `WriteReorg`, `Public`.
- `Maintainer::on_insert`, `on_delete`, `backfill` : décident, selon l'état, s'il faut maintenir les opérations d'écriture et de suppression.
- `write_reorg_batch` : écrit, au sein d'une transaction TiKV, un nombre borné d'entrées historiques ; si la soumission en une phase renvoie `one_pc_commit_ts`, le processus se termine directement sans envoyer de `Commit` supplémentaire. Pour la soumission en deux phases, la plus grande valeur entre `min_commit_ts` et `tso` est choisie ; en cas d'échec, les verrous sont annulés autant que possible. Les entrées dégradées de `NULLS DISTINCT` ne portent plus `Assertion::NotExist`, de sorte qu'un remplissage redondant ne déclenche plus de faux conflit d'unicité.
