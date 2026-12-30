# anydb_ddl

Couche de DDL en ligne et d'actualisation des vues matérialisées d'anydb.

Les `DdlJob` sont répartis selon `hash64(org_id)` sur plusieurs fragments de `SYS_DDL_JOB` ; les opérations `CREATE`, `ALTER` et `DROP` de différentes organisations utilisent chacune leur propre clé, sans verrou global ni ligne critique.

`TRUNCATE` et `DROP TABLE` ne font, au sein d'une seule transaction de catalogue, que remplacer le numéro de table physique ou le périmètre, retirer la description de la table et inscrire les anciennes plages de lignes ainsi que toutes les plages d'index dans la file GC. La destruction des plages est pilotée par le `GcCoordinator` de chaque Keyspace : `unsafe_destroy_range` n'est appelé qu'après que le point de sécurité GC de l'API PD v2 et le point de sécurité du service ont tous deux dépassé `drop_ts`, si bien que la latence côté client est indépendante de la taille de la table.

`CREATE INDEX` progresse en quatre phases : `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. À partir de `WriteOnly`, les nouvelles écritures maintiennent l'index ; pendant `WriteReorg`, les lignes existantes sont réinsérées par transactions bornées. Seule la phase `Public` est visible par l'optimiseur, et l'avancement de chaque phase est consigné dans `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <constante>` ne fait que mettre à jour `ColumnMeta::default_val` et incrémenter `table_version` ; le côté lecture comble la colonne avec la valeur par défaut sans nécessiter de balayage. Les valeurs par défaut variables telles que `random()` et les séquences sont traitées par réinsertion par lots bornés.

`ALTER TABLE` ne réécrit que la description du catalogue et la correspondance des OID ; il est interdit de modifier le numéro de table physique ou le périmètre. Tout changement d'identité physique doit passer par `TRUNCATE`.

Les tables de Mode A partageant une Region utilisent `StaleRead(target_ts)` avec réécriture transactionnelle des différences, sans geler la Region. Le flashback au niveau de la Region n'est invoqué que pour une table physiquement exclusive, sur autorisation d'un administrateur et lorsque `target_ts >= gc_safe_point`.

Les vues matérialisées prennent en charge l'actualisation complète par échange atomique de table, ainsi que l'actualisation parallèle fondée sur des jointures externes par clé unique. L'actualisation parallèle lit par pagination les instantanés des deux côtés selon la clé unique et soumet les différences minimales dans des transactions bornées, sans charger intégralement aucun instantané en mémoire. La maintenance incrémentielle CDC n'accepte que les requêtes algébriquement maintenables, et utilise le verrou de bail mono-écrivain de `SYS_IVM_LEASE` pour encadrer les actualisations multi-nœuds.

Toutes les écritures du catalogue sont soumises dans la même transaction que leur `commit_ts` ; les modifications de structure et les DML observés par CDC sont strictement ordonnés selon le moment de leur soumission.

## Utilisation

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // Les DDL d'une même organisation sont exécutés en série ; les autres fragments ne sont pas affectés.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfaces

### Files par fragment

- `DdlQueue::new`, `shard_of` : hachage par organisation vers un fragment fixe.
- `DdlQueue::submit`, `next`, `pending`, `complete` : écriture, lecture et suppression des tâches au sein d'un fragment.
- `DdlQueue::try_lease` : location d'un fragment ; plusieurs fragments peuvent être loués simultanément.

### Reconstruction et recyclage de tables

- `DdlExecutor::truncate_table` : en Mode B, alloue un nouveau numéro de table physique ; en Mode A, fait avancer le périmètre et renvoie les tâches GC correspondant aux anciennes plages.
- `DdlExecutor::drop_table` : retire la description de la table et sa correspondance d'OID, puis enregistre toutes les plages.
- `DdlExecutor::alter_table` : incrémente la version de la table et réécrit atomiquement la description et la correspondance d'OID ; tout changement d'identité physique est refusé.
- `DdlExecutor::create_index` : crée l'index en ligne et renvoie la description finale, le nombre de lignes réinsérées, le `job_id` et le fragment ; en cas d'échec, la tâche est marquée `Failed`, permettant de reprendre à partir des phases déjà soumises.
- `DdlOutcome.reset_byte_li` / `ResetTableByte` : lors de la soumission de `DROP` ou `TRUNCATE`, réinitialise le compteur d'octets logiques de la table concernée, de sorte que le côté facturation n'ait pas à attendre la compensation des écarts.
- `GcQueue::enqueue`, `drain`, `advance_and_drain` : ne supprime les plages qu'après que le point de sécurité a dépassé `drop_ts`.
- `GcQueue::acquire_lease` : obtient ou renouvelle le bail par une opération de comparaison-écriture sur la ligne du catalogue ; en cas de concurrence, un seul cœur réussit, et les baux expirés sont encadrés par une `lease_epoch` supérieure.
- `prefix_next`, `table_range` : borne supérieure des plages sans débordement ; lorsque la valeur est `i64::MAX`, la plage se termine par `b'u'`.

### Colonnes et restauration

- `DdlExecutor::add_column` : les valeurs par défaut constantes sont directement écrites dans le catalogue ; les valeurs par défaut variables renvoient un `BackfillJob`.
- `DdlExecutor::run_backfill` : découpe les tâches de balayage à partir du cache local de la Region et réécrit les lignes existantes par lots ; les requêtes portent les indicateurs `not_fill_cache` et `internal_ddl`. En cas de conflit d'écriture, la taille des lots est réduite et l'opération est réessayée ; entre les itérations, le processus cède volontairement le temps de planification, le tout étant limité par `TimeoutBudget`.
- `DdlExecutor::flashback_shared` : balayage `StaleRead` suivi d'une réécriture des différences ; les lignes et tous les index secondaires sont restaurés dans la même transaction, sans geler la Region.
- `DdlExecutor::flashback_isolated` : vérifie l'autorisation administrative et le point de sécurité, puis invoque `RegionFlashbackHook`.
- `load_table` : lit la description la plus récente de la table à partir de la clé de l'objet du catalogue.

### Vues matérialisées et maintenance incrémentielle

- `MatView` : identifiant de la vue, nom, table physique visible, algèbre d'actualisation monotone, indication de remplissage et liste d'index uniques candidats ; `MatView::new` crée une vue déjà remplie, tandis que `MatView::new_without_data` crée une vue non remplie.
- `UniqueIndex`, `UniqueIndexSpec` : description de l'index unique requis pour l'actualisation parallèle ; seuls les index uniques simples sur colonnes, valides, non partiels, non différés et non fondés sur des expressions peuvent être utilisés pour la correspondance des différences.
- `validate_concurrent` : refuse l'actualisation parallèle pour les vues non remplies ou dépourvues d'un index unique approprié, et renvoie `55000`.
- `refresh_full` : échange atomique de `phys_table_id`, confie les plages de l'ancienne table à `DestroyHost` pour un recyclage différé et incrémente l'algèbre d'actualisation.
- `refresh_concurrently` : lit les instantanés anciens et nouveaux par pagination sur clé unique et soumet la différence minimale dans une transaction bornée ; `begin_refresh` occupe d'abord la barrière de rafraîchissement par vue, un second rafraîchissement concurrent reçoit directement `RefreshEpochChanged`, en cas d'échec intermédiaire la barrière est libérée et la vue est marquée comme devant être rechargée intégralement, afin d'éviter que la table visible ne reste dans un état de demi-rafraîchissement non balisé.
- `MatViewHost` : rôle hôte pour le remplacement de table, l'horodatage de lecture partagée, le scan d'instantané paginé, l'application de la différence en une seule transaction, l'occupation de la barrière de rafraîchissement et sa libération en cas d'échec ; l'application de la différence doit vérifier `expected_phys_table_id` et `expected_refresh_epoch`.
- `ViewShape`, `action_for` : détermine si une requête peut faire l'objet d'une maintenance incrémentale ; une projection filtrée sur table unique, une jointure interne bornée clé primaire–clé étrangère ainsi que `COUNT`/`SUM`/`AVG` produisent un `Delta`, les autres cas déclenchent un repli sur rafraîchissement intégral.
- `ivm_lease_key` : le bail de maintenance incrémentale réside dans `SYS_IVM_LEASE`, la clé étant composée de l'organisation, de la base de données et de la vue.
- `acquire`, `renew`, `mark_applied`, `release` : le bail est maintenu par comparaison-écriture ; `acquire` refuse la sentinelle de zéro propriétaire (retourne `22023`), un bail expiré est repris avec un epoch supérieur, l'ancien rédacteur étant bloqué par la barrière lors de sa prochaine écriture.
