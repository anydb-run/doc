# anydb

`anydb` est un crate de moteur embarqué pour anydb : il assemble au sein d'un même processus « un cœur Infra/CDC/GC + N cœurs de travail SQL », appelle directement le catalogue, l'exécuteur et le client TiKV, et saute l'encodage/décodage du protocole PostgreSQL Wire.

Il résout deux types de problèmes :

- L'application ou les tests doivent exécuter un véritable moteur SQL multi-locataires dans le même processus, sans introduire de surcoût réseau ni de surcharge liée au protocole ;
- Le démon `anydbd` a besoin d'une base d'exécution réutilisable : la sélection des cœurs, leur liaison, la diffusion inter-cœurs des invalidations, l'agrégation de la facturation et l'arrêt propre y sont tous centralisés.

## Démarrage rapide

```rust
use anydb::{AnyDbConfig, AnyDbInstance};

# async fn demo() -> Result<(), Box<dyn core::error::Error>> {
let mut cfg = AnyDbConfig::default();
cfg.worker_core_cnt = 2; // Ajoute 1 cœur Infra supplémentaire, soit 3 cœurs au total
let mut instance = AnyDbInstance::new(cfg).await?;

let mut session = instance.session()?;
let out = session.execute("SELECT 1 AS one").await?;
assert_eq!(out.row_li[0][0].as_deref(), Some(b"1".as_slice()));

instance.shutdown().await?;
# Ok(())
# }
```

`AnyDbInstance` ne dispose que d'un seul emplacement d'instance sur le thread courant. Toute création ultérieure renvoie `Error::DuplicateInstance` ; une nouvelle instance peut être créée après la destruction de la première.

## Types principaux

- `AnyDbInstance` : possède un cœur Infra et `worker_core_cnt` cœurs de travail ; il est chargé de la sélection des cœurs, de la diffusion ordonnée des invalidations CDC, de la facturation et des files de contrôle.
- `SessionHandle` : descripteur SQL embarqué `!Send`, lié au reactor courant. Les instructions sont exécutées via `anydb_parser -> anydb_plan -> anydb_exec` ; les tables virtuelles sont synthétisées par `anydb_sysview`, et `EXPLAIN` est rendu par `anydb_gen`. Prend en charge les jointures multi-tables, `WHERE`, les agrégations, les fonctions de fenêtrage, `ORDER BY`, `MERGE`, `COPY ... TO`, `UPDATE`, `DELETE`, `ON CONFLICT`, les transactions explicites ainsi que les paramètres de protocole étendus.
- `PgTenantAuth` : analyse de connexion et admission basées sur `TenantPlane`. Le routage s'effectue dans l'ordre suivant : SNI TLS, paramètre `tenant`, `user@tenant` et locataire par défaut. Les limites de nombre de connexions sont appliquées sur trois niveaux — locataire, base de données et rôle — via `SYS_CONN_LEASE`.
- `EmbedSqlSession` : implémente `SqlSessionSpi` et permet à `pg/server` de piloter directement les connexions PG Wire.
- `EmbedReplBackend` : implémente `ReplBackend` dans `pg/repl` ; les emplacements et les points d'eau des instantanés sont gérés de manière atomique par des transactions Percolator optimistes via compare-and-put, tandis que le flux de modifications provient du CDC du même keyspace.
- `UsageFlushMsg` : tranche de facturation pour `Copy`, envoyée des cœurs de travail au cœur Infra via `hio::chan`.

## Contrôle des fonctionnalités

La fonctionnalité `pg` active la chaîne complète d'exécution SQL, le Tier-2, la recherche textuelle intégrale et les capacités de partitionnement, et tire les dépendances `sql/*`, `anydb_fts`, `anydb_partition`, etc. `mariadb`, `oracle` et `valkey` ne registrent pour l'instant que leurs descripteurs `EngineModuleSpi` respectifs, sans introduire la pile SQL.

Si seuls des moteurs autres que PostgreSQL sont nécessaires, utilisez `--no-default-features --features valkey` (ou `mariadb`, `oracle`) : la couche embarquée n'expose alors que la configuration, les descripteurs de module, les métriques d'exécution et les tranches de facturation ; les types SQL tels que `AnyDbInstance` et `EmbedSqlSession` ne sont pas compilés.

## Configuration

`AnyDbConfig` couvre le keyspace, la sélection des cœurs, work_mem, les 9 réglages de TiKV, la compression gRPC, le cache AutoID, TLS, la vidange de la facturation et les espaces réservés pour le stockage froid. Si `pd_endpoint_li` est vide, un cluster mock déterministe en processus est utilisé ; sinon, il se connecte à PD, analyse ou crée le keyspace, découvre les stores et établit un client TiKV réel.

`tls_mode_explicit` indique si le mode a été spécifié explicitement par l'opérateur : seul le mode déduit est promu à `allow` lorsque les certificats sont complets ; `disabled` explicitement défini reste inchangé. `auto_create_keyspace` contrôle si un keyspace doit être créé lorsqu'il est absent.

Contraintes clés :

- `default_tenant_timeout` ne sert que de modèle pour la création lors de `CREATE TENANT` ; la valeur par défaut `0` signifie aucune limite. Aucune limite stricte globale n'est appliquée en cours d'exécution.
- Le délai d'expiration de la session est déterminé par la plus petite valeur non nulle parmi les quatre niveaux — locataire, base de données, rôle et session. `SET ... = 0` ou une valeur extrêmement grande ne permettent pas de dépasser la limite non nulle définie au niveau supérieur.
- Par défaut, `autoid` utilise `max_entry = 65536`, `ttl_ms = 60000`, `min_step = 8`, `max_step = 32768` et `max_step_i32 = 4096`.
- `cold_store` est par défaut `None`.

## Sémantique d'exécution des instructions

- Une `SimpleQuery` peut contenir plusieurs instructions : `execute_simple` les exécute une par une selon les délimitations fournies par l'analyseur, renvoie le résultat de chaque instruction et s'arrête dès que la première échoue. Une erreur dans une transaction explicite annule cette transaction et place la session en état `Failed`. `SAVEPOINT`/`RELEASE SAVEPOINT`/`ROLLBACK TO SAVEPOINT` maintiennent la profondeur des points de sauvegarde au sein de la transaction courante ; en dehors d'une transaction, ils renvoient `25P01`. `BEGIN ISOLATION LEVEL ...` ouvre une transaction selon le niveau d'isolation demandé ; le biais d'écriture des transactions sérialisées est rejeté lors de la validation par vérification des prédicats, avec le code `40001`.
- Lors du premier `Execute`, un Portal en attente matérialise toutes les lignes et les met en cache ; les `Execute` ultérieurs se contentent d'en extraire des tranches par décalage, sans rejouer les DML. Les délais d'expiration sont vérifiés avant la liaison.
- Les CTE modifiant des données exécutent d'abord `WITH ... AS (INSERT/UPDATE/DELETE ... RETURNING ...)` et matérialisent les lignes renvoyées sous forme de relation `VALUES` avant d'exécuter l'instruction principale ; les CTE modificateurs sans `RETURNING` ne sont pas pris en charge. Dans une transaction implicite, l'ensemble de l'instruction est validé dans la même transaction.
- Les curseurs SQL sont matérialisés dans une transaction par `DECLARE ... CURSOR FOR` ; `FETCH`/`MOVE` prend en charge `NEXT`, `PRIOR`, `FIRST`, `LAST`, `ALL`, `FORWARD` et `BACKWARD` ; `CLOSE` ferme un ou l'ensemble des curseurs ; les curseurs non détenus sont fermés au commit ou au rollback, et `WITH HOLD` renvoie `0A000`.
- Les horodatages de type instruction tels que `now()` et `current_timestamp` restent cohérents entre toutes les lignes et toutes les expressions d'une même instruction.
- Les instructions DML sans `RETURNING` génèrent toujours `INSERT 0 N`, `UPDATE N` ou `DELETE N` en fonction du nombre réel de lignes affectées.
- `ON CONFLICT DO UPDATE` ne remplace que les colonnes `SET` à partir de la ligne en conflit ; `EXCLUDED` et les colonnes de la table cible peuvent participer simultanément à une expression. Lorsque `anydb.on_conflict_defer_autoid` est activé, les conflits sur la clé primaire et les index uniques sont d'abord détectés, puis AutoID est alloué ; en cas d'échec de l'écriture, la dernière allocation est annulée. Un deuxième heur sur la même cible de conflit au sein de la même commande renvoie `21000` ; `DO UPDATE`, `DO SELECT` et `MERGE` portent chacun le message d'origine PostgreSQL.

## Capacités de niveau 2

`SessionHandle` traite un ensemble d'instructions étendues avant le planificateur :

- `DO $$ ... $$`, `CREATE [OR REPLACE] FUNCTION / PROCEDURE ... LANGUAGE plpgsql`, `DROP [FUNCTION|PROCEDURE] [IF EXISTS]`, `CALL` et `SELECT func()` sans paramètre sont compilés et exécutés par `anydb_plpgsql`. L'hôte actuel n'exécute que le contrôle de flux, les affectations, `RAISE` et les expressions ; tout SQL imbriqué dans le corps d'une fonction renvoie `0A000`.
- `CREATE TRIGGER` / `DROP TRIGGER` enregistre les descripteurs de `anydb_trigger` ; avant et après `INSERT`/`UPDATE`/`DELETE`, un déclencheur au niveau instruction `BEFORE`/`AFTER` est déclenché une fois par événement. Les requêtes simples et le protocole de requête étendue empruntent le même chemin de déclenchement ; les déclencheurs au niveau ligne et les transition tables nécessitent toujours le pipeline de lignes de l'exécuteur.
- `CREATE TABLE ... PARTITION BY HASH (...) PARTITIONS n` crée un répertoire `anydb_partition` ; `partition_for(table, key)` renvoie la partition physique correspondante.
- `to_tsvector(...) @@ to_tsquery(...)` est évalué directement par `anydb_fts` ; les paramètres sont découpés sur les virgules du niveau supérieur, les virgules contenues dans les chaînes ne déclenchant pas de coupure. `LISTEN`/`UNLISTEN`/`NOTIFY` sont distribués via la table d'écoute de session du moteur, et `take_notification_li()` récupère les livraisons. `NOTIFY` n'est livré qu'au commit de la transaction ; un rollback ou une erreur d'instruction abandonne les éléments en attente. `rls_visible(table, cmd, ...)` détermine la visibilité des lignes au moyen de `RlsPolicy`/`RlsPlan`.

## Topologie et arrêt

`new()` sélectionne un cœur via `hio::topo::select_core_li(worker_core_cnt + 1, Placement)` ; lorsque `pin_cpu_li` n'est pas vide, `Placement::PinList` est utilisé. Si un conteneur restreint refuse le fixage sur CPU, le cœur sélectionné est conservé et un avertissement explicite est enregistré.

`run_topology()` utilise `hio::run_each` pour démarrer les `N + 1` threads fixés réels : chaque thread appelle `pin_verify` en interne ; le cœur Infra collecte les `CoreState` de chaque cœur de travail, transmet aux cœurs de travail correspondants les points de réception extraits par `ChangeWatcher`, consolide les tranches de facturation et fait avancer les points de sécurité GC sur le cluster réel. Chaque cœur de travail instancie son propre moteur et exécute la boucle de travail fournie par l'appelant.

Le cœur Infra détient en exclusivité le pipeline CDC ordonné du catalogue, la coordination GC et la consolidation de la facturation ; les cœurs de travail ne partagent aucun état métier modifiable. `CdcPipeline` projette les modifications validées en `InvalidationKey` compacts, et `ChangeWatcher` les livre dans l'ordre des commits aux gestionnaires d'inactivation de catalogue, de locataire, d'AutoID et de partition de chaque cœur de travail ; lorsque la file circulaire d'un cœur de travail est pleine, les inactivations sont fusionnées en une inactivation complète et livrées après reprise, sans perte silencieuse de paquets. L'assemblage monofilaire embarqué et `run_topology` utilisent le même ensemble de points de terminaison `ChangeWatcher`.

Le slot singleton est un marqueur atomique au niveau du processus : une deuxième instance dans le même processus renvoie `Error::DuplicateInstance`, et le marqueur est libéré après la destruction de la première instance. `shutdown()` arrête l'acceptation du travail et libère ce marqueur ; aucun descripteur résiduel n'est produit.
