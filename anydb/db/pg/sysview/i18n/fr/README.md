# anydb_sysview

Répertoire système virtuel de PostgreSQL 19 : synthèse en temps réel de `pg_catalog` et `information_schema`, sans écriture sur disque, sans copie, sans attente de synchronisation.

Il résout le problème d’explosion des tables système dans les scénarios multi-locataires : un million de tables ne génère pas un million de lignes dans le répertoire physique, et les objets visibles par le client correspondent toujours au répertoire courant.

## Balayage

`VirtualSysTableScan` produit les lignes en flux par blocs. La mémoire reste constante lors de l’énumération ; les prédicats `oid = X`, `attrelid = X` ou `(relnamespace, relname)` sont résolus par une recherche ponctuelle `SYS_META_OID`, sans parcourir l’espace de noms entier.

```rust
use anydb_base::{DatabaseId, RoleId, TenantId};
use anydb_plan::SchemaSnapshot;
use anydb_sysview::{
  Lookup, SessionAuth, SnapshotSource, SysContext, VirtualSysTableScan, relation,
};

fn main() -> Result<(), Box<dyn std::error::Error>> {
  let snapshot = SchemaSnapshot::from_ddl("CREATE TABLE public.orders (id int8, name text);")?;
  let source = SnapshotSource::from_snapshot(&snapshot);
  let session = SessionAuth::database_scoped(
    TenantId::new(1),
    DatabaseId::new(1),
    RoleId::new(10),
    "anydb",
    "tenant_a",
    "alice",
  );
  let ctx = SysContext::new(session, 1_700_000_000, 4242);
  let spec = relation("pg_attribute").ok_or("missing pg_attribute")?;
  let lookup = Lookup::by_attrelid(16_384);
  let row_li = VirtualSysTableScan::new(spec, &source, &ctx, lookup).collect();
  println!("{} attribute rows", row_li.len());
  Ok(())
}
```

`RoleScope` de `SessionAuth` détermine le périmètre de visibilité physique : les rôles au niveau de la base ne lisent que la base courante, les administrateurs de locataire lisent l’ensemble du locataire, et les superutilisateurs de cluster accèdent aux données inter-locataires. L’isolation inter-locataires ne dépend pas d’une clause `WHERE` SQL.

Les dictionnaires statiques sont générés à la compilation : `pg_type`, `pg_proc`, `pg_operator`, `pg_am`, `pg_cast`, `pg_language`, `pg_collation`, `pg_tablespace`, etc. ; les requêtes n’allouent aucune mémoire sur le tas.

## Couverture des répertoires

- Les répertoires principaux intègrent l’évolution des colonnes de PG 17/18/19 : `pg_constraint.contype = 'n'`, `conenforced`, `conperiod`, `pg_database.datlocale`, `pg_class.relallfrozen`, `pg_class.relrowsecurity` reflétant l’activation de la sécurité au niveau des lignes, `pg_attribute.attgenerated`, ainsi que les champs implicites `tableoid` et `xmin`.
- Les OID des séquences, contraintes, valeurs par défaut, politiques et déclencheurs sont générés par une même table d’allocation au niveau de la capture instantanée, selon un ordre fixe : amorce FNV-1a plus sondage linéaire. Les OID déjà stockés sont conservés en priorité, de sorte que plusieurs objets ne voient jamais leurs OID se chevaucher.
- `pg_roles`, `pg_user`, `pg_authid` et `pg_db_role_setting` sont synthétisés à partir du répertoire des rôles du locataire : les limites de connexion, la durée de validité et les indicateurs d’autorisation sont extraits des métadonnées des rôles ; les délais d’expiration de la base et du rôle sont projetés respectivement sous forme de lignes de configuration. Lorsque les métadonnées du rôle source ne sont pas fournies, le rôle de la session lui-même est utilisé.
- `pg_database.datconnlimit` reflète la limite de connexions de la base ; `0` (hérité/illimité) est mappé à `-1`.
- Les vues de supervision couvrent le tableau de bord et l’arborescence des objets de pgAdmin 4 : `pg_stat_activity`, `pg_stat_gssapi`, `pg_stat_ssl`, `pg_stat_database`, `pg_stat_all_tables`, `pg_statio_all_*`, `pg_statio_all_sequences`, `pg_stat_replication`, `pg_stat_subscription`, `pg_stat_subscription_stats`, etc. `rolbypassrls` reflète la véritable propriété `BYPASSRLS` du rôle ; pour les superutilisateurs, elle est ramenée à vrai.
- Ensemble complet d’`information_schema` : `tables`, `columns`, `views`, `schemata`, `table_constraints`, `key_column_usage`, `routines`, `parameters`, `triggers`, `sequences`, etc.
- `pg_trigger` génère des lignes de déclencheur internes à partir des clés étrangères ; `pg_policy`/`pg_policies` projettent les commandes de politique, le mode souple ou restrictif et la liste des rôles, tandis que `pg_policies.schemaname` est résolu à partir du schéma propriétaire de la table. `information_schema.triggers` et `information_schema.sequences` sont synthétisés en temps réel à partir des répertoires des tables et des séquences.

## Vues de facturation

`pg_stat_tenant_usage` (9001) à `pg_billing_current` (9005) sont des vues virtuelles en lecture seule, ne consommant aucun stockage par locataire.

`storage_byte_sec` utilise `u128` et un report différé : les bases inactives n’écrivent pas de blocs vides ; lors de la lecture, la taille logique actuelle est multipliée par le nombre de secondes écoulées. `pg_stat_tenant_usage` agrège en une seule ligne toutes les bases visibles du même locataire ; `storage_gb_month` et `storage_gib_month` de `pg_billing_current` sont également calculés à partir des octets-secondes reportés.

## Fonctions système

`SysFuncEval` évalue `version()`, `current_database()`, `current_setting()`, `set_config()`, `format_type()`, `pg_get_expr()`, `pg_get_viewdef()`, `pg_get_triggerdef()`, `pg_get_ruledef()`, `pg_get_partkeydef()`, `pg_get_partbounddef()`, `pg_size_pretty()`, ainsi que les fonctions relatives aux autorisations et aux descripteurs. Les descripteurs de déclencheurs, de règles et de partitions sont interrogés par OID via les méthodes optionnelles de `MetaSource` ; les recherches d’index et de contraintes couvrent le périmètre visible de la session (les administrateurs de locataire et les superutilisateurs de cluster peuvent interroger plusieurs bases). En cas d’absence, une erreur « non trouvé » est renvoyée. `pg_get_viewdef` accepte également l’OID d’une vue ; `pg_database_size` recherche dans la base actuellement visible et inclut les octets des index. Les modifications effectuées par `set_config` sont visibles au sein de la même session.
