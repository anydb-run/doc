# anydb_autoid

Attribution adaptative des IDs auto-incrémentés et fenêtres mémoire bornées pour anydb.

Chaque séquence conserve en mémoire un intervalle d’IDs déjà attribués, de sorte que les insertions ordinaires n’interrogent plus TiKV. Ce n’est que lorsque la fenêtre est épuisée qu’une mise à jour conditionnelle est utilisée pour obtenir l’intervalle suivant. Le pas de départ est de 8 ; s’il est épuisé en moins d’une minute, il est doublé. Après un délai d’inactivité, il est réduit en fonction de l’utilisation réelle, ce qui permet aux insertions groupées de conserver un faible nombre de RPC tout en minimisant les trous après un redémarrage ou une éviction.

Les fenêtres sont stockées dans un cache LRU de capacité fixe. Un seul cœur peut conserver au maximum `65536` séquences en résidence permanente, de sorte que l'augmentation du nombre d'organisations n'entraîne pas de hausse de la mémoire du tas.

## Utilisation

```rust
use anydb_autoid::{
  AutoIdCfg, AutoIdKey, AutoIdKind, BoundedAutoIdCache, MemAutoIdStore,
};

async fn demo() -> Result<(), anydb_autoid::AutoIdErr> {
  let cache = BoundedAutoIdCache::new(MemAutoIdStore::new(), AutoIdCfg::default())?;
  let key = AutoIdKey::column(7, 9, 0, 42)?;
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Lors de la réessai en cas de conflit sur le dernier ID non consommé, celui-ci est récupéré sur place, sans laisser de trou.
  assert!(cache.try_rollback_last(key, id));
  let id = cache.alloc_one(key, AutoIdKind::Int8, 0).await?;

  // Une instruction INSERT multi-lignes obtient d’un seul coup un intervalle continu.
  let range = cache.alloc_batch(key, AutoIdKind::Int8, 100, 0).await?;
  assert!(range.start() > &id);
  Ok(())
}
```

`now_ms` est fourni par l’appelant, ce qui permet de contrôler précisément les limites de TTL en test ; en production, une horloge monotone en millisecondes est utilisée.

## Interfaces

### Fenêtres et pas

- `AutoIdKey` : construit via `AutoIdKey::system(kind, org_id, db_id)` ou `AutoIdKey::column(org_id, db_id, table_id, col_id)` ; pour les séquences de colonnes, le numéro de table sur 31 bits et le numéro de colonne sur 32 bits sont encodés dans `seq_id`, tandis que le domaine d'identification du système est marqué par le bit de poids le plus élevé. `from_raw(org_id, db_id, seq_id)` reconstruit la même clé à partir du triplet extrait de `SYS_AUTOID`.
- `AutoIdKind` : `Int2` / `Int4` / `Int8` correspondent aux séquences SQL ; `Oid`, `PhysTable`, `Org`, `Database`, `Schema`, `Table`, `Scope`, `View`, `Sequence`, `RowId`, `GinDoc`, `GcTask`, `DdlJob` correspondent aux domaines d'identification globaux du cluster.
- `AutoIdCfg` : `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- Lors d’un démarrage à froid, `step = 8` ; si la fenêtre est épuisée avant l’expiration du TTL, `step = (step * 2).min(max_step)`.
- Si le TTL expire alors que la fenêtre n’est pas épuisée, les IDs restants sont abandonnés : les IDs non consommés ou inactifs pendant plus de deux TTL sont réinitialisés à 8 ; si plus de la moitié a été consommée, le pas d’origine est conservé pour éviter les oscillations autour du seuil ; sinon, il est réduit d’un niveau selon `used.next_power_of_two()`.
- Chaque attribution est limitée par `type_max - current` et ne dépasse jamais la limite du type SQL ; en cas d’épuisement effectif, `AutoIdErr::Overflow` est renvoyé, avec le SQLSTATE `22003`.

### Cache borné

- `BoundedAutoIdCache` : emplacements `hio_slab::Slab`, liste doublement chaînée intrusive en `u32` et index `ihash::HashMap` ; les accès réussis, les insertions et les évictions s’exécutent en O(1).
- `hio::try_register_reclaim` est enregistré pour réduire la capacité à la moitié en cas de pression mémoire ; `reclaim(target_cnt)` permet de procéder manuellement à cette réduction.
- `sweep_expired(now_ms)` nettoie les fenêtres inactives ; `invalidate(key)` / `invalidate_org(org_id)` / `invalidate_table(org_id, db_id, table_id)` sont utilisés pour l'invalidation lors des opérations DROP et des DDL distants, tandis que `clear()` vide l'intégralité du cache.
- Les allocations concurrentes d’une même clé chaude sont regroupées localement par `SingleFlight` en un seul RPC de stockage, et les appelants en attente partagent la nouvelle fenêtre.

### Groupement et cycle de vie

- `alloc_batch(key, kind, count, now_ms)` : si le cache dispose de suffisamment de réserves, l’intervalle est simplement découpé ; sinon, une attribution unique est effectuée selon `step.max(count.next_power_of_two()).max(count)`, garantissant un intervalle continu et strictement croissant. Si la réserve du type est insuffisante, `Overflow` est renvoyé, tandis que les IDs restants dans le cache sont conservés pour les allocations mono-ligne.
- `try_rollback_last(key, allocated_id)` : ne fait reculer `next` que si cet ID constitue toujours la dernière valeur livrée de la fenêtre locale ; il est utilisé pour les réessais `ON CONFLICT`.
- `rebase(key, kind, min_next_val, now_ms)` : élève de manière monotone le niveau de stockage et synchronise la fenêtre locale avec ce niveau ; après un `INSERT` explicite, un `setval` ou un `RESTART`, aucun conflit ne se produit. L’extrémité de la fenêtre locale est élevée jusqu’au niveau de stockage, puis aucune requête de stockage inutile n’est émise une fois la limite du type atteinte.

### Stockage

- La clé est `b't' || encode_i64(SYS_AUTOID=133) || b"_r" || org_id_be || db_id_be || seq_id_be`.
- `TiKvAutoIdStore` : sur `SYS_AUTOID`, effectue d’abord une lecture puis une écriture avec le même `start_ts` ; en cas d’absence de ligne, `Assertion::NotExist` est utilisé, et en cas de présence, `Assertion::Exist` ; après un conflit, les réessais sont effectués avec un délai aléatoire borné de 1 à 16 millisecondes, jusqu’à un maximum de 16 tentatives ; en cas d’épuisement, `40001` est renvoyé.
- `AutoIdStore::fetch_add_budget` : transmet le `TimeoutBudget` de l’instruction de l’appelant à la lecture, à la pré-écriture et à la validation ; la date limite est vérifiée avant chaque tentative et, en cas d’expiration, `57014` est renvoyé.
- `MemAutoIdStore` : implémentation en mémoire monothread, destinée aux tests et à l’exécution en mode autonome ; `pause_next_fetch()` est un point d’accrochage déterministe pour les tests, exposé uniquement par l’implémentation mémoire.
- `SysIdAllocator` : fournit l’attribution des numéros de table, de schéma, de vue, de séquence, d’OID, de ligne, de document GIN, de tâche GC et de travail DDL au-dessus du même cache de fenêtres adaptatives ; tous les nœuds sans état partagent la même ligne de niveau.
