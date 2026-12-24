# anydb_catalog

Répertoires `u64` illimités, disposition physique à voie unique `phys_table_id` et invalidation en millisecondes pour anydb.

L'espace de noms à quatre niveaux `OrgId -> DatabaseId -> SchemaId -> TableId` n'a aucune limite supérieure. Les métadonnées sont stockées dans des tables système réservées dont le `phys_table_id` est compris entre `1..=1023`. Les objets individuels sont interrogés à la demande, et la mémoire résidente ne dépend que du nombre de tables actives.


## Utilisation

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Les identifiants globaux sont uniformément alloués par `anydb_autoid::SysIdAllocator` ; le niveau du répertoire ne conserve plus d'allocateur local.

## Interfaces

### Espace de noms et tables système

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ` : organisent les lignes pour des requêtes ponctuelles selon `(org, database, schema, table)`.
- `SYS_META_OID` : recherche inverse `(org, database, oid) -> obj_key` ; les valeurs `1..=16383` sont réservées aux objets d'amorçage intégrés, les objets utilisateur commençant à `16384`.
- L'intervalle de métadonnées CDC est `[SYS_META_DB, 64)` et inclut les bases, schémas, objets, OID inverses, tables de rôles et tables système d'organisation ; `meta_stream_range` utilise le préfixe de table sur neuf octets comme délimiteur, couvrant simultanément l'espace des lignes `_r` et l'espace d'index `_i`.
- Les tables de coordination se situent dans `[64, 71]` : `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71` ; `SYS_SSI_EPOCH=72` est fréquemment utilisé. Aucune d'entre elles n'est incluse dans le flux de métadonnées CDC.
- Zone système non-CDC `[128, 1024)` : `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205` ; `is_system_key` couvre l'intégralité de cette plage. Le codage/décodage des clés se termine par `org_id_be || db_id_be || ... || node_id`, permettant des mises à jour sans verrou par nœud.
- `SYS_AUTOID` : niveau d'eau de la fenêtre d'incrémentation, avec une clé `(org, database, seq)` ; `autoid_org_prefix` / `autoid_org_end` définissent l'intervalle précis pour le nettoyage par organisation.
- `SYS_GC_LEASE` : bail du coordinateur de GC pour chaque Keyspace. Le détenteur est un identifiant unique de processus sur 128 bits, et l'expiration est déterminée par les millisecondes physiques du TSO de PD ; `Catalog::acquire_gc_lease` utilise le même `start_ts` pour la lecture, la détermination de l'expiration et l'écriture CAS ; l'absence de ligne entraîne `Assertion::NotExist`.
- `SYS_NODE_LEASE` : battement de cœur du nœud, enregistrant le numéro du nœud, le détenteur du bail, la version du schéma appliquée et le `start_ts` de la transaction active la plus ancienne.

Toutes les tables système suivent le format `b't' || encode_i64(id) || b"_r"` et peuvent utiliser directement les transactions TiKV, Row v2 et CDC. Le répertoire et le niveau d'incrémentation partagent le même noyau de soumission : lorsqu'une seule région est concernée et que le nombre de clés ne dépasse pas la limite, une soumission en une phase est tentée ; si `already_committed_ts` est trouvé, l'opération réussit directement ; en attente de la première phase, une sonde en lecture seule vérifie l'état de la clé primaire ; une fois la deuxième phase entamée, aucun rollback n'est émis pour les clés secondaires.

### Disposition physique à voie unique `phys_table_id`

- Les tables physiques, schémas, vues, séquences, OID, numéros de ligne, numéros de documents GIN, numéros de tâches GC et numéros de jobs DDL sont tous alloués par la fenêtre monotone sans état de `anydb_autoid` ; tous les nœuds de calcul partagent la même ligne de niveau d'eau.

### Cache et invalidation

- `BoundedLru` : combine des emplacements `hio_slab::Slab` avec une liste doublement chaînée intrusive ; les accès, insertions et expulsions s'exécutent en O(1) ; la table d'emplacements et l'index s'agrandissent à la demande, et sont réduits et libérés lors de la récupération des espaces libres.
- `CatalogCache` conserve des `Rc<TableMeta>` et des extensions dialectales ; les accès réussis n'impliquent aucun copiage ; `get_cached` renvoie directement l'entrée partagée.
- `CatalogInvalidation` : message `Copy` ne contenant que cinq `u64`, pouvant être diffusé entre cœurs via le maillage `hio` ; `table_id == 0` indique un vidage complet du cache, sinon seule la table cible est invalidée. `apply_invalidation` n'emprunte que `&self`.
- `MetaStream::invalidation` : projette les événements CDC situés dans l'intervalle de métadonnées de neuf octets en messages d'invalidation ; les clés non métadonnées sont ignorées sans allocation.

### Modèle de métadonnées

- `ColumnMeta` : `col_id >= 1` ; `default_val` permet de combler les colonnes sans réécriture dans Row v2, et `attgenerated` distingue les colonnes ordinaires, générées et stockées, et générées virtuellement.
- `ConstraintMeta` : prend en charge les contraintes `NOT NULL` de première classe de PostgreSQL 17+ (`contype = 'n'`), ainsi que `conenforced` et `conperiod`.
- `IndexMeta` : conserve les octets de l'expression d'ordre, `nulls_not_distinct`, les colonnes `INCLUDE` et l'état en ligne.
- `OrgMeta` : `timeout_ceiling` constitue l'autorité de référence au niveau de l'organisation, `max_conn` limite le nombre de connexions de l'organisation (`0` signifie illimité) et `require_tls` impose TLS au niveau de l'organisation.
- `DatabaseMeta` : outre le nom de la base, le propriétaire et les informations de tri, ajoute `timeout_ceiling` et `max_conn` ; lors de l'écriture, les valeurs ne doivent pas être plus larges que celles de l'organisation d'appartenance.
- `RoleMeta` : stocké selon `(org_id, role_id)` et indexé par le nom sur `(org_id, name)` ; comprend `scope`, `allowed_db_id`, les indicateurs de connexion et de création de base/rôle/audit/réplication, `conn_limit`, `rolvaliduntil`, le vérificateur SCRAM et `timeout_ceiling`. Différentes organisations peuvent chacune posséder des rôles homonymes tels que `app` ou `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li` : lors de l'écriture, vérifie que le niveau inférieur n'est pas plus large que l'organisation ; un dépassement renvoie SQLSTATE `42501` et un rôle homonyme au sein de la même organisation renvoie `42710` ; la création et le renommage garantissent l'unicité de l'index de nom par assertion d'absence, et la suppression et le renommage maintiennent l'index de nom de manière synchrone.
- `TableMeta.tier_policy` : politique de stratification chaud/froid et d'écriture, par défaut `HOT_ONLY`.
- `DatabaseMeta` : complète avec `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate` et `ctype`.
- L'encodage n'admet qu'un seul format compact normalisé : les champs principaux fixes sont suivis d'une queue TLV optionnelle propre au dialecte. Pour les colonnes de type tableau, les deux représentations sont conservées simultanément, `*Array` et `AnyArray + elem_type` ; `elem_type` assure un aller-retour sans perte.
- Toutes les opérations d'écriture composées effectuent la lecture, la vérification et la pré-écriture dans le même `start_ts` ; `register_table` enregistre le seuil d'invalidation observé avant l'écriture, puis remplit le cache en fonction de la fraîcheur après validation.
