# anydb

`anydb` est le crate du moteur embarqué d'anydb : il assemble en interne « un cœur Infra/CDC/GC + N cœurs de travail SQL », appelle directement le répertoire, l'exécuteur et le client TiKV, et contourne l'encodage/décodage de PostgreSQL Wire.

Il traite deux catégories de problèmes :

- L'application ou les tests doivent exécuter un véritable moteur SQL multi-locataire dans le même processus, sans supporter la surcharge réseau ou protocolaire ;
- Le démon `anydbd` nécessite une base d'exécution réutilisable : la sélection des cœurs, leur liaison, la diffusion inter-cœurs des invalidations, l'agrégation de la facturation et l'arrêt propre sont tous centralisés ici.

## Démarrage rapide

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Ajoute 1 cœur Infra, pour un total de 3 cœurs
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ne dispose que d'un seul emplacement d'instance par thread. Toute création ultérieure renvoie `Error::DuplicateInstance` ; une nouvelle instance ne peut être créée qu'après la libération de la première.

## Types de cœurs

- `AnyDbInstance` : possède un cœur Infra et `worker_core_cnt` cœurs de travail ; il est responsable de la sélection des cœurs, de la diffusion ordonnée des invalidations CDC, de la facturation et de la file de contrôle.
- `SessionHandle` : gestionnaire SQL embarqué `!Send` lié au Reactor courant. Les instructions sont exécutées via `anydb_parser -> anydb_plan -> anydb_exec` ; les tables virtuelles sont synthétisées par `anydb_sysview`, et `EXPLAIN` est rendu par `anydb_gen`. Prend en charge les jointures multi-tables, `WHERE`, les agrégations, les fonctions de fenêtrage, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, les transactions explicites ainsi que les paramètres de protocole étendus.
- `PgOrgAuth` : analyse de connexion et admission basées sur `OrgPlane`, avec routage selon l'ordre TLS SNI, paramètre `org`, `user@org` et locataire par défaut, et application des limites de connexion au niveau du locataire/de la base de données/du rôle via `SYS_CONN_LEASE`.
- `EmbedSqlSession` : implémente `SqlSessionSpi`, ce qui permet à `pg/server` de piloter directement via une connexion PG Wire.
- `EmbedReplBackend` : implémente `ReplBackend` dans `pg/repl` ; les emplacements et les lignes d'eau des instantanés utilisent des transactions Percolator optimistes pour réaliser une comparaison-puis-remplacement atomique (CAS), le flux de modifications provenant du même espace de clés CDC.
- `UsageFlushMsg` : tranches de facturation `Copy` envoyées par les cœurs de travail au cœur Infra via `hio::chan`.

## Options fonctionnelles

La fonctionnalité `pg` active la chaîne complète d'exécution SQL, le Tier-2, la recherche plein texte et le partitionnement, et introduit des dépendances telles que `sql/*`, `anydb_fts` et `anydb_partition` ; en revanche, `mariadb`, `oracle` et `valkey` ne registrent actuellement que leurs descripteurs `EngineModuleSpi` respectifs, sans introduire la pile SQL.

Lorsque seuls des moteurs non PostgreSQL sont nécessaires, utilisez `--no-default-features --features valkey` (ou `mariadb`, `oracle`) : dans ce cas, la couche embarquée n'expose que la configuration, les descripteurs de module, les métriques d'exécution et les tranches de facturation, tandis que les types SQL tels que `AnyDbInstance` et `EmbedSqlSession` ne sont pas compilés.

## Configuration

`AnyDbConfig` couvre l'espace de clés, la sélection des cœurs, la mémoire de travail, le réglage de TiKV 9, la compression gRPC, la mise en cache AutoID, TLS, l'écriture de la facturation ainsi que les espaces réservés pour le stockage à froid. Lorsque `pd_endpoint_li` est vide, un cluster simulé déterministe en interne est utilisé ; lorsqu'il n'est pas vide, il se connecte à PD, analyse ou crée l'espace de clés, découvre les nœuds de stockage et établit un client TiKV réel.

`tls_mode_explicit` indique si le mode a été spécifié explicitement par l'opérateur : lorsque des certificats sont disponibles, seul le mode déduit est promu à `allow`, tandis que `disabled` spécifié explicitement reste inchangé. `auto_create_keyspace` contrôle la création automatique de l'espace de clés en cas d'absence.

Contraintes relatives aux clés :

- `default_org_timeout` ne sert que de modèle lors de la création via `CREATE ORG` ; la valeur par défaut `0` signifie aucune limite. Aucune limite stricte globale de délai d'attente n'existe en temps d'exécution.
- Le délai d'attente de la session est déterminé par la valeur minimale non nulle parmi les niveaux organisation, base de données, rôle et session ; `SET ... = 0` ou une valeur trop élevée ne peut pas écraser les limites non nulles des niveaux supérieurs.
- Valeurs par défaut d'`autoid` : `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` est par défaut `None`.

## Sémantique d'exécution des instructions

- `SimpleQuery` peut contenir plusieurs instructions : `execute_simple` les exécute une par une selon les délimiteurs fournis par l'analyseur, renvoie le résultat de chaque instruction et s'arrête à la première échec. Un échec au sein d'une transaction explicite annule la transaction en cours et place la session dans l'état `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` maintient la profondeur des points de sauvegarde au sein de la transaction actuelle ; leur utilisation en dehors d'une transaction renvoie `25P01`. `BEGIN ISOLATION LEVEL ...` ouvre une transaction avec le niveau d'isolation demandé ; les écarts d'écriture dans les transactions sérialisables sont rejetés lors de la validation par vérification de prédicat et renvoient `40001`.
- Le Portal en attente matérialise et met en cache toutes les lignes lors du premier `Execute` ; les appels `Execute` ultérieurs se contentent de découper le résultat selon le décalage, sans rejouer les DML. Les délais d'attente sont vérifiés avant la liaison.
- Les CTE de modification de données exécutent d'abord `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` et matérialisent les lignes renvoyées sous forme de relation `VALUES`, puis exécutent l'instruction principale ; les CTE de modification sans `RETURNING` ne sont pas pris en charge. Dans une transaction implicite, l'instruction entière est validée dans la même transaction.
- Les curseurs SQL sont matérialisés au sein d'une transaction via `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` prend en charge `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` et `BACKWARD`. `CLOSE` ferme un curseur unique ou tous les curseurs. Les curseurs non détenus sont fermés lors d'un commit ou d'un rollback. `WITH HOLD` renvoie `0A000`.
- Les horodatages des instructions (tels que `now()` et `current_timestamp`) restent cohérents entre toutes les lignes et toutes les expressions d'une même instruction.
- Les opérations DML sans `RETURNING` génèrent tout de même `INSERT 0 N`, `UPDATE N` et `DELETE N` en fonction du nombre réel de lignes affectées.
- `ON CONFLICT DO UPDATE` ne met à jour les colonnes de la clause `SET` qu'avec les valeurs des lignes en conflit. Les colonnes d'`EXCLUDED` et celles de la table cible peuvent toutes deux être utilisées dans les calculs d'expressions. Lorsque `anydb.on_conflict_defer_autoid` est activé, les conflits sur les clés primaires et les index uniques sont d'abord détectés avant l'attribution d'un AutoID. En cas d'échec de l'écriture, la dernière attribution d'AutoID est annulée. Une deuxième collision sur la même cible au sein de la même commande renvoie `21000`. `DO UPDATE`, `DO SELECT` et `MERGE` transportent chacun les messages d'erreur natifs de PostgreSQL.

## Capacités secondaires

`SessionHandle` traite un ensemble d'instructions étendues avant le planificateur :

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` ainsi que `SELECT func()` sans paramètres sont compilés et exécutés par `anydb_plpgsql`. L'hôte actuel n'exécute que le contrôle de flux, les affectations, `RAISE` et les expressions. Le SQL intégré dans le corps d'une fonction renvoie `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` enregistre des descripteurs pour `anydb_trigger`. Avant et après `INSERT`/`UPDATE`/`DELETE`, les déclencheurs au niveau de l'instruction `BEFORE`/`AFTER` sont déclenchés une fois par événement. Le protocole de requête simple et le protocole de requête étendue partagent le même chemin de déclenchement. Les déclencheurs au niveau de la ligne et les déclencheurs sur des tables de transition nécessitent toujours la prise en charge du pipeline de lignes par l'exécuteur.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crée un répertoire `anydb_partition`. `partition_for(table, key)` renvoie la partition physique correspondante.
- `to_tsvector(...) @@ to_tsquery(...)` est évalué directement par `anydb_fts`. Les paramètres sont séparés par des virgules au niveau supérieur ; les virgules à l'intérieur des chaînes ne sont pas traitées comme des séparateurs. `LISTEN`/`UNLISTEN`/`NOTIFY` sont distribués via la table d'écoute de session du moteur. `take_notification_li()` récupère et délivre les notifications. `NOTIFY` n'est délivré qu'au moment du commit de la transaction. Les éléments en attente sont abandonnés en cas de rollback ou d'échec de l'instruction. `rls_visible(table, cmd, ...)` détermine la visibilité des lignes à l'aide de `RlsPolicy`/`RlsPlan`.

## Topologie et fermeture

`new()` sélectionne un cœur via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Lorsque `pin_cpu_li` n'est pas vide, `Placement::PinList` est utilisé. Si le liaison des CPU est refusée dans un conteneur restreint, le cœur sélectionné est conservé et un avertissement explicite est consigné dans les journaux.

`run_topology()` utilise `hio::run_each` pour démarrer les `N + 1` threads réellement liés. Chaque thread appelle en interne `pin_verify`. Le cœur Infra collecte les `CoreState` de tous les cœurs de travail, transmet les points de terminaison de réception issus de `ChangeWatcher` aux cœurs de travail correspondants, finalise le découpage de la facturation et avance les points de sécurité GC sur le cluster réel. Chaque cœur de travail construit son propre moteur et exécute la boucle de travail fournie par l'appelant.

Le cœur Infra gère de manière exclusive le pipeline CDC du répertoire ordonné, la coordination GC et le règlement de la facturation. Aucun état métier modifiable n'est partagé entre les cœurs de travail. `CdcPipeline` projette les modifications validées sous forme d'entrées compactes `InvalidationKey`. `ChangeWatcher` distribue ces entrées, dans l'ordre des commits, aux processeurs d'invalidation du répertoire, de l'organisation, de l'AutoID et des partitions de chaque cœur de travail. Lorsqu'une file circulaire d'un cœur de travail est pleine, les mises à jour sont regroupées en une seule notification d'invalidation complète, puis livrées après reprise, sans aucune perte silencieuse. L'assembleur monocœur embarqué partage le même point de terminaison `ChangeWatcher` que `run_topology`.

Le slot singleton constitue un indicateur atomique au niveau du processus. La création d'une deuxième instance dans le même processus renvoie `Error::DuplicateInstance`. Une fois la première instance libérée, cet indicateur est réinitialisé. `shutdown()` arrête la réception des tâches et libère cet indicateur, sans laisser aucun handle résiduel.
