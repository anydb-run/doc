# anydb

`anydb` est le crate du moteur embarqué pour anydb : il assemble « un cœur Infra/CDC/GC + N cœurs SQL de travail » au sein du processus, en appelant directement le catalogue, l'exécuteur et le client TiKV, et en contournant l'encodage/décodage du protocole PostgreSQL Wire.

Il traite deux catégories de problèmes :

- Les applications ou les tests doivent exécuter un véritable moteur SQL multi-organismes dans le même processus, sans surcoût réseau ni surcoût de protocole ;
- Le démon `anydbd` nécessite un substrat d'exécution réutilisable : la sélection des cœurs, la liaison, la diffusion d'invalidation inter-cœurs, l'agrégation de la facturation et l'arrêt progressif sont tous centralisés ici.

## Démarrage rapide

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // ajoute 1 cœur Infra, soit 3 cœurs au total
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ne dispose que d'un seul emplacement d'instance par thread. Toute création dupliquée renvoie `Error::DuplicateInstance` ; l'instance peut être recréée une fois la première détruite.

## Types de cœurs

- `AnyDbInstance` : possède le cœur Infra et `worker_core_cnt` cœurs de travail ; il est chargé de la sélection des cœurs, de la diffusion ordonnée de l'invalidation CDC, de la facturation et des files de contrôle.
- `SessionHandle` : un handle SQL embarqué `!Send` lié au réacteur courant. Les instructions sont exécutées via `anydb_parser -> anydb_plan -> anydb_exec` ; les tables virtuelles sont synthétisées par `anydb_sysview` et `EXPLAIN` est rendu par `anydb_gen`. Prend en charge les jointures multi-tables, `WHERE`, l'agrégation, les fonctions de fenêtrage, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, les transactions explicites ainsi que les paramètres étendus du protocole.
- `PgOrgAuth` : résolution de la connexion et admission des connexions fondée sur `OrgPlane`, avec routage dans l'ordre suivant : SNI TLS, paramètre `org`, `user@org` et organisme par défaut, et application des limites de connexion aux niveaux organisme/base de données/rôle via `SYS_CONN_LEASE`.
- `EmbedSqlSession` : implémente `SqlSessionSpi`, ce qui permet à `pg/server` de le piloter directement via des connexions PG Wire.
- `EmbedReplBackend` : implémente `ReplBackend` de `pg/repl` ; les emplacements et les points d'eau des instantanés utilisent des transactions Percolator optimistes pour des opérations atomiques de comparaison et de mise à jour, le flux de modifications étant tiré du CDC du même espace de clés.
- `UsageFlushMsg` : un segment de facturation `Copy` envoyé des cœurs de travail vers le cœur Infra via `hio::chan`.

## Pales de fonctionnalités

La fonctionnalité `pg` active la chaîne complète d'exécution SQL, le niveau 2 (Tier-2), la recherche en texte intégral et les capacités de partitionnement, en intégrant les dépendances telles que `sql/*`, `anydb_fts` et `anydb_partition` ; `mariadb`, `oracle` et `valkey` se contentent actuellement d'enregistrer leurs respectifs descripteurs `EngineModuleSpi` sans intégrer la pile SQL.

Lorsqu'un moteur autre que PostgreSQL est nécessaire, utilisez `--no-default-features --features valkey` (ou `mariadb`, `oracle`) : la couche intégrée n'expose alors que la configuration, les descripteurs de modules, les métriques d'exécution et les segments de facturation, tandis que les types SQL tels que `AnyDbInstance` et `EmbedSqlSession` sont exclus de la compilation.

## Configuration

`AnyDbConfig` couvre l'espace de clés (keyspace), la sélection des cœurs, `work_mem`, le réglage de TiKV 9, la compression gRPC, le cache AutoID, le TLS, le vidage de facturation et les placeholders du tier froid. Lorsque `pd_endpoint_li` est vide, un cluster simulé déterministe en cours est utilisé ; lorsqu'il est non vide, il se connecte à PD, résout ou crée l'espace de clés, découvre les entrepôts et établit un client TiKV réel.

`tls_mode_explicit` indique si le mode a été explicitement spécifié par l'opérateur : seul un mode inféré est promu en `allow` lorsque des certificats sont disponibles, tandis qu'un `disabled` explicite reste inchangé. `auto_create_keyspace` contrôle la création de l'espace de clés lorsqu'il est absent.

Contraintes principales :

- `default_org_timeout` n'est qu'un modèle de création pour `CREATE ORG` ; la valeur par défaut `0` signifie aucune limite. Il n'existe pas de plafond strict de délai d'attente global au moment de l'exécution.
- Le délai d'attente de session est déterminé en prenant le minimum non nul parmi les niveaux organisation, base de données, rôle et session ; `SET ... = 0` ou une valeur excessive ne peut pas contourner un plafond non nul d'un niveau supérieur.
- Valeurs par défaut de `autoid` : `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768`, `max_step_i32 = 4096`.
- `cold_store` a pour valeur par défaut `None`.

## Sémantique d'exécution des instructions

- Un `SimpleQuery` peut contenir plusieurs instructions : `execute_simple` les exécute une par une aux limites fournies par l'analyseur, retourne la sortie de chaque instruction et s'arrête au premier échec. Un échec au sein d'une transaction explicite annule la transaction en cours et entraîne l'état `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` maintiennent la profondeur des savepoints au sein de la transaction en cours ; leur utilisation en dehors d'une transaction renvoie `25P01`. `BEGIN ISOLATION LEVEL ...` démarre une transaction au niveau d'isolation demandé ; le write-skew dans les transactions serialisables est rejeté au moment de l'engagement par validation des prédicats et renvoie `40001`.
- Un Portal en attente matérialise et met en cache toutes les lignes au premier `Execute` ; les appels `Execute` suivants ne font qu'extraire par décalage et ne rejouent pas les DML. Les dépassements de délai sont vérifiés avant la liaison.
- Les CTE avec modification de données exécutent d'abord `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)`, matérialisent les lignes renvoyées dans une relation `VALUES`, puis exécutent l'instruction principale ; les CTE modificateurs sans `RETURNING` ne sont pas pris en charge. Sous transactions implicites, l'instruction entière est engagée dans la même transaction.
- Les curseurs SQL sont matérialisés au sein d'une transaction via `DECLARE ... CURSOR FOR`. `FETCH`/`MOVE` prennent en charge `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` et `BACKWARD`. `CLOSE` ferme un curseur unique ou tous les curseurs. Les curseurs non maintenus sont fermés à l'engagement ou à l'annulation. `WITH HOLD` renvoie `0A000`.
- Les horodatages de l'instruction tels que `now()` et `current_timestamp` restent cohérents entre toutes les lignes et expressions au sein de la même instruction.
- Les DML sans `RETURNING` génèrent toujours `INSERT 0 N`, `UPDATE N` et `DELETE N` en fonction du nombre réel de lignes affectées.
- `ON CONFLICT DO UPDATE` ne remplace que les colonnes `SET` issues de la ligne en conflit. Les colonnes `EXCLUDED` et celles de la table cible peuvent toutes participer aux expressions. Lorsque `anydb.on_conflict_defer_autoid` est activé, les conflits de clé primaire et d'index unique sont détectés avant l'attribution de l'AutoID. Un échec d'écriture annule la dernière attribution AutoID. Un second conflit sur la même cible dans la même commande renvoie `21000`. `DO UPDATE`, `DO SELECT` et `MERGE` portent chacun leur propre message d'erreur natif PostgreSQL.

## Capacités de niveau 2

`SessionHandle` traite un ensemble d'instructions d'extension avant le planificateur :

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` et `SELECT func()` sans paramètre sont compilés et exécutés par `anydb_plpgsql`. L'hôte actuel n'exécute que le contrôle de flux, les affectations, `RAISE` et les expressions. Le SQL intégré dans le corps d'une fonction renvoie `0A000`.
- `CREATE TRIGGER`/`DROP TRIGGER` enregistre des descripteurs pour `anydb_trigger`. Avant et après `INSERT`/`UPDATE`/`DELETE`, les déclencheurs `BEFORE`/`AFTER` au niveau de l'instruction se déclenchent une fois par événement. Les protocoles de requête simple et étendue partagent le même chemin de déclenchement. Les déclencheurs au niveau de la ligne et de la table de transition nécessitent toujours le pipeline de lignes de l'exécuteur.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crée un répertoire `anydb_partition`. `partition_for(table, key)` renvoie la partition physique correspondante.
- `to_tsvector(...) @@ to_tsquery(...)` est évalué directement par `anydb_fts`. Les paramètres sont séparés aux virgules de niveau supérieur. Les virgules à l'intérieur des chaînes ne sont pas séparées. `LISTEN`/`UNLISTEN`/`NOTIFY` sont acheminés via la table d'écoute de session du moteur. `take_notification_li()` récupère et transmet les notifications. `NOTIFY` n'est transmis qu'à l'engagement de la transaction. Les éléments en attente sont abandonnés en cas de rétablissement ou d'échec de l'instruction. `rls_visible(table, cmd, ...)` détermine la visibilité des lignes à l'aide de `RlsPolicy`/`RlsPlan`.

## Topologie et arrêt

`new()` sélectionne un cœur via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)`. Lorsque `pin_cpu_li` n'est pas vide, `Placement::PinList` est utilisé. Si la liaison CPU est rejetée dans un conteneur restreint, le cœur sélectionné est conservé et un avertissement explicite unique est journalisé.

`run_topology()` utilise `hio::run_each` pour lancer les `N + 1` threads réellement liés. Chaque thread appelle en interne `pin_verify`. Le cœur Infra collecte les `CoreState` de tous les cœurs de travail, transmet les points de réception séparés de `ChangeWatcher` aux cœurs de travail correspondants, finalise les tranches de facturation et avance les points de sécurité GC sur le cluster réel. Chaque cœur de travail construit son propre moteur et exécute la boucle de travail fournie par l'appelant.

Le noyau Infra détient de manière exclusive le pipeline ordonné de CDC du catalogue, la coordination du GC et la finalisation de la facturation. Les noyaux workers ne partagent pas d'état métier modifiable. `CdcPipeline` projette les modifications validées dans des entrées compactes de type `InvalidationKey`. `ChangeWatcher` les livre, dans l'ordre de validation, aux gestionnaires d'invalidation du catalogue, de l'organisation, de l'AutoID et des partitions de chaque noyau worker. Lorsque la file en anneau d'un noyau worker est pleine, les mises à jour sont fusionnées en une invalidation complète unique et livrées après récupération, sans perte silencieuse. L'assemblage monofil intégré et `run_topology` partagent les mêmes points de terminaison `ChangeWatcher`.

L'emplacement singleton est un drapeau atomique au niveau du processus. Une seconde instance dans le même processus renvoie `Error::DuplicateInstance`. Le drapeau est libéré après la destruction de la première instance. `shutdown()` cesse d'accepter des travaux et libère le drapeau. Aucune poignée résiduelle n'est produite.
