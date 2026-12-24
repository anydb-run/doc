# anydbd

`anydbd` est le démon de service d'anydb : il lie des écouteurs PostgreSQL sur `N` cœurs de travail, tandis qu'un cœur Infra dédié prend en charge le CDC du catalogue, le GC et la facturation, tout en fournissant simultanément un point de terminaison Prometheus.

Il s'adresse aux scénarios nécessitant d'exécuter sur une machine unique ou dans un conteneur plusieurs services compatibles PostgreSQL pour différentes organisations. Chaque cœur de travail est lié à son propre écouteur `SO_REUSEPORT`, sans ordonnanceur central ; chaque session n'appartient qu'à un seul cœur.

Le démarrage d'un cluster réel suit `server::run_topology` : c'est `anydb::run_topology` qui établit une topologie de liaison `N + 1` (cœur Infra + cœurs de travail) ; chaque cœur de travail est lié à son propre écouteur, et le premier cœur de travail prend également en charge l'interface de gestion.

Lorsque plusieurs fonctionnalités de moteur sont activées simultanément, un même cœur de travail, en plus de lier l'écouteur PostgreSQL, lie également les ports par défaut pour les autres moteurs selon les descripteurs `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), tous les protocoles partageant le même boucle d'événements `hio`. Le traitement des protocoles des moteurs non PostgreSQL sera intégré ultérieurement par leurs propres crates de service ; l'assemblage actuel gère l'écoute, le nombre de cœurs de travail et l'arrêt propre.

La fonctionnalité `pg` active simultanément le service Wire et le point de terminaison d'administration ; lorsque seuls `mariadb`, `oracle` ou `valkey` sont activés, `serve` ne lie que le port par défaut du moteur correspondant, et le point de terminaison d'administration n'est pas disponible. Chaque fonctionnalité peut être compilée indépendamment, sans importer les piles de protocoles non pertinentes.

## Gestion des organisations et groupes de calcul

En déploiement dédié, on peut définir `ANYDB_VALKEY_PLANE=sys` pour ouvrir le répertoire des organisations, ou `usage` pour ouvrir la consultation de la consommation de la présente organisation. Les deux sont déployés séparément, avec des espaces de clés et des identifiants indépendants. `ANYDB_VALKEY_PASSWORD` doit être fourni au démarrage. En l'absence de usage défini, les écouteurs ordinaires n'exposent pas ces commandes. `SELECT` ne permet pas de changer d'usage. Voir [Interface de gestion](https://atomgit.com/anydb/anydb/tree/main/app/admin/api) pour plus de détails.

L'état de désactivation d'une organisation est stocké dans l'espace de clés système. Lorsque les répertoires PostgreSQL et système sont séparés, les nœuds de travail s'abonnent en outre aux métadonnées des organisations et reprennent leurs abonnements selon leur propre progression. Valkey réutilise le flux de modifications du système. Après soumission de la désactivation, chaque nœud ne ferme les anciennes connexions qu'après en avoir reçu la notification. Les comptes de gestion et de lecture de la consommation déployés séparément doivent faire l'objet d'une révocation de droits distincte.

Le prototype utilise de nouveaux formats d'enregistrement pour les organisations et les bases de données. Lors du changement de version, un espace de clés vide est utilisé pour réinitialiser les groupes de calcul et les autorisations des comptes. Le service ne migre pas automatiquement les anciennes données.

Définir simultanément `ANYDB_POLICY_SOCKET` et `ANYDB_POLICY_PASSWORD` permet aux cœurs de travail PostgreSQL et Valkey de lire la base de gestion via des sockets locaux. Activer d'abord le compte en lecture seule du service avec `anydb_admin::AdminExt::set_policy_password`. L'absence ou la valeur vide d'une des variables entraîne une erreur. Si aucune des deux n'est définie, le groupe par défaut local est utilisé, avec une limite CPU de 1 seconde par requête.

Chaque cœur de travail met en cache les délais par organisation et par utilisateur lié. Les utilisateurs non liés appartiennent au groupe en lecture seule 1. La plateforme configure le hachage `group` à l'aide de numéros de groupe numériques ; les comptes d'organisation sont en lecture seule. La première lecture fusionne les requêtes concurrentes ; en cas de succès du cache, il n'est pas nécessaire d'attendre la base de gestion. Pour les utilisateurs actifs, un rafraîchissement en arrière-plan est déclenché après 2,5 secondes de cache plein, et une nouvelle valeur doit être obtenue après 5 secondes. Les utilisateurs inactifs ne déclenchent pas de sondage.

La lecture par groupe inclut une attente en file d'attente maximale de 2 secondes, qui n'est pas comptabilisée dans le CPU métier. En l'absence de stratégie valide, l'exécution est refusée et PostgreSQL annule les transactions ouvertes. Les requêtes déjà lancées conservent leur budget initial. La configuration des groupes ne modifie ni les autorisations de la base ni la consommation historique.

## Plugins personnalisés

`ServerApp` charge par défaut toutes les extensions intégrées activées par les fonctionnalités courantes, et permet d'y superposer des extensions personnalisées. Les plugins sans état sont installés automatiquement au démarrage via `with_auto_plugin`, tandis que `with_plugin` se contente d'enregistrer l'extension et d'attendre un `CREATE EXTENSION` :

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Exemple d'extension personnalisée")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Pour les plugins détenant un état interne tel que `Rc` ou `Cell`, utilisez `with_plugin_factory` ou `with_auto_plugin_factory` : la fermeture d'usine est transmise entre les cœurs, et l'instance du plugin elle-même n'a pas besoin d'être `Send`, car elle est recréée par chaque cœur de travail :

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Un exemple complet est disponible dans `examples/custom_plugin.rs`.

Les extensions intégrées non nécessaires peuvent être supprimées dans `Cargo.toml`, tout en conservant les fonctionnalités de moteur requises :

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Seules les extensions activées parmi `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` et `hstore` sont compilées ; les extensions non activées et leurs dépendances ne sont pas incluses dans le binaire.

## Construction et exécution

```bash
cargo build -p anydb_srv --bin anydbd
target/debug/anydbd --pd-endpoint-li 127.0.0.1:2379 --auto-create-keyspace true --worker-core-cnt 2
```

Démarrer d'abord PD et TiKV. Spécifier l'adresse de PD via `--pd-endpoint-li` ou le fichier de configuration. Le service résout l'espace de clés via PD et se connecte à TiKV ; lors de la première création de l'espace de clés, il faut activer `--auto-create-keyspace`.

Pour arrêter le processus, utilisez `SIGTERM` ou `SIGINT` : le service cesse d'accepter de nouvelles connexions, et les connexions inactives sont fermées après avoir reçu un `FATAL 57P01` ; les sessions encore actives attendent au maximum `--shutdown-grace-ms`, puis sont annulées et libérées via un jeton d'interruption en cas de dépassement.

`anydb_conn{state="active"|"idle"}` sur `/metrics` provient de chaque `ServerStat` et reflète le nombre actuel de sessions et de connexions en attente, et non le nombre d'exécutions d'instructions.

### Construction de débogage

Dans l'espace de travail, les constructions de développement et de test de `anydb_srv` activent l'optimisation de niveau 1 tout en conservant les assertions de débogage et le déroulement des exceptions. Cela permet de réduire la table de déroulement de pile des constructions intégrant l'ensemble des protocoles, afin d'éviter de dépasser la plage de décalage du format de déroulement compact de macOS.

On peut construire le serveur avec `cargo build -p anydb_srv --all-features --bin anydbd`, puis exécuter `size -m target/debug/anydbd` pour consulter la taille de `__eh_frame`.

## Ligne de commande

- `--config <PATH>` : lit le fichier de configuration `.nt`.
- `--keyspace <NAME>` : nom du keyspace pour l'API v2, par défaut `anydb`.
- `--keyspace-id <24-BIT>` : identifiant explicite du keyspace.
- `--auto-create-keyspace <true|false>` : crée le keyspace via l'API v2 de PD s'il n'existe pas, activé par défaut ; `false` explicite remplace la valeur par défaut.
- `--worker-core-cnt <N>` : nombre de cœurs de travail SQL ; un cœur Infra supplémentaire est alloué.
- `--pin-cpu-li <0,2,4>` : liste explicite des CPU à lier.
- `--default-org-timeout <MS>` : modèle de période de création pour `CREATE ORG` ; la valeur par défaut `0` signifie aucune limite.
- `--tls-mode <disabled|allow|require>` : mode de sécurité du transport ; `disabled` explicite n'est pas converti en `allow` par les certificats.
- `--tls-cert <PATH>` / `--tls-key <PATH>` : certificat et clé privée du serveur.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>` : adresses d'écoute en clair et TLS séparé ; les deux peuvent être actives simultanément.
- `--admin-listen <ADDR>` : adresse du point de terminaison d'administration, par défaut `127.0.0.1:9187`.
- `--pg-port <PORT>` : port inclus dans le nom du socket local.
- `--uds-dir <DIR>` : répertoire des sockets locaux ; si défini, écoute également `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>` : délai de grâce pour l'arrêt, par défaut `30000`.
- `--grpc-compression <none|gzip>` ainsi que `--grpc-gzip-level`, `--grpc-compress-min-byte` et `--grpc-max-decode-byte` : compression gRPC de TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms` : cache AutoID.
- `--pd-endpoint-li <A,B>` : adresses PD séparées par des virgules.

La priorité est fixée comme suit : ligne de commande > fichier `.nt` > valeurs par défaut intégrées。

## Fichier de configuration

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 60000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` et `autoid.max_entry` sont tous deux utilisables et équivalents。

`default_org_timeout` n'affecte que le modèle de période de création lorsque `CREATE ORG` n'indique pas explicitement de limite ; il ne s'agit pas d'un plafond strict pendant l'exécution.

## Écriture par lots de la consommation

`usage.flush_interval_ms` contrôle l'intervalle d'écriture de la consommation en arrière-plan vers TiKV ; la valeur par défaut est de 60 secondes. Les requêtes vérifient en temps réel les délais CPU par groupe de calcul. Ces deux configurations sont indépendantes.

La base de données métier agrège les nanosecondes CPU des threads par numéro d'utilisateur stable ; les utilisateurs non identifiés sont regroupés dans une colonne distincte. Le stockage est calculé à partir de la variation nette locale de chaque processus ; une vérification est effectuée chaque minute pour déterminer si la variation atteint 128 MB, et le solde restant est soumis à l'heure pile UTC. Les bases dédiées à l'annuaire organisationnel et aux requêtes de consommation ne sont pas connectées à la file d'attente de facturation. Les statistiques de diagnostic affichées par le composant d'administration selon le rôle ne sont plus écrites dans la base de facturation.

Le même collecteur fusionne les incréments de chaque organisation et démarre le comptage à la réception du premier. Les requêtes continues ne retardent pas la soumission. En période d'inactivité, la consommation de la base de données n'est pas écrite ; pour chaque moteur et chaque nœud, la progression de soumission n'est mise à jour qu'à l'heure pile. Lorsque le nombre d'éléments en attente atteint la moitié de la capacité, lors d'un vidage explicite ou d'un arrêt normal, une soumission anticipée est tentée. Un vidage est découpé en blocs selon l'espace de clés cible ; en cas d'échec, le numéro de lot est réutilisé pour la nouvelle tentative.

Le service PostgreSQL à boucle d'événements unique collecte les incréments toutes les 10 secondes au rythme d'un battement de cœur et vérifie s'ils sont arrivés à échéance. Avec la configuration par défaut, un incrément ayant tout juste manqué un battement de cœur peut devoir attendre environ 70 secondes avant d'être écrit. Le service multicœur réveille le collecteur dès la réception d'un incrément.

Lors de l'arrêt d'un service PostgreSQL multicœur, celui-ci attend que les cœurs de travail terminent et reçoivent les incréments restants. Valkey attend l'enregistrement des émetteurs avant de commencer à écouter le trafic métier ; lors d'un arrêt normal, il attend au maximum 1 seconde pour vider la file d'attente. En cas de dépassement, il tente tout de même de soumettre les données reçues et conserve l'état de déclaration manquante. Une sortie anormale du processus peut entraîner la perte des incréments non soumis. Réduire l'intervalle diminue la fenêtre de risque en fonctionnement normal, mais augmente le nombre d'écritures.

## Publication de la consommation par base de données

Un composant d'arrière-plan de confiance appelle `server::ledger::publish_database` en transmettant le stockage de la consommation de l'espace de clés métier, la connexion à la base de facturation, le récépissé d'ouverture de base vérifié par l'annuaire et `end_hour`. Chaque base est traitée séquentiellement par une tâche de publication. Les requêtes ordinaires ne se connectent pas à la base de facturation.

- `end_hour` est l'heure limite exclue des statistiques. L'accumulation se fait par mois calendaire UTC ; le 1er du mois suivant à minuit sert au clôture du mois précédent.
- La progression des nœuds est lue automatiquement à partir des instantanés TiKV du moteur métier. Les nœuds en cours d'enregistrement, actifs et en état de déclaration manquante participent tous à la vérification. La publication est refusée si l'heure limite de la requête dépasse l'heure de confirmation du nœud le plus lent. Utilisez `TiKvUsageStore::source_progress` pour diagnostiquer. La planification automatique en arrière-plan et la réparation des déclarations manquantes restent à intégrer.
- Les utilisateurs par défaut conservent une valeur nulle même en période d'inactivité. La consommation non attribuée est regroupée sous le numéro d'utilisateur zéro. L'agrégation globale et les détails proviennent de la même lecture et ne doivent pas être comptés deux fois. En cas d'échec de la publication, le même lot est d'abord réessayé.

Exécutez `./app/admin/test.sh --ledger` à la racine du dépôt. L'image de test Docker, `valkey-server` et `valkey-cli` sont requis. Le chemin du programme peut être spécifié via `VALKEY_SERVER`. Le script démarre des instances temporaires de TiKV et Valkey, vérifie la relecture sur deux nœuds, la capacité inter-mensuelle, le refus des rapports manquants et les requêtes en lecture seule, puis procède au nettoyage à la sortie. Spécifier `ANYDB_TEST_PD` réutilise un cluster de test externe et conserve les données de test qu'il contient.

## Vérification de la récupération en arrière-plan de Valkey

Exécutez `cargo test -p anydb_srv --all-features --test valkey_gc_runtime_test` pour vérifier si les tâches en attente sont bien vidées après un redémarrage, si le traitement peut reprendre immédiatement après atteinte de la limite par cycle, et si la numérisation s'arrête en période d'inactivité. Les données sur de petites plages sont supprimées clé par clé, tandis que celles sur de grandes plages peuvent être regroupées pour la récupération. Le test doit vérifier la file d'attente des éléments à récupérer ; il ne faut pas déduire le nombre de tâches traitées ni l'espace de stockage utilisé à partir du nombre de suppressions de segment complet.

## Interface d'administration

- `GET /healthz` : vérification de disponibilité, renvoie `ok`。
- `GET /livez` : vérification de l'état actif, renvoie `ok`。
- `GET /metrics` : texte Prometheus incluant le nombre de connexions, la latence TSO, le `slow_score` de TiKV, la latence CDC, l'écriture des données de facturation, le repli paging/bucket, l'analyse des verrous, les nouvelles tentatives de Region et la latence de réplication. Le nombre de connexions et le nombre de requêtes proviennent de compteurs en temps réel des cœurs de travail et évoluent immédiatement après la requête。

Chaque connexion à l'interface d'administration est traitée dans une tâche indépendante ; la lecture de l'en-tête est soumise à un délai d'attente et le nombre de requêtes simultanées est limité ; les clients lents ne bloquent pas `/metrics`, `/healthz` ni `/livez`。

## Réseau et noyau

L'écouteur active `SO_REUSEPORT` et `TCP_DEFER_ACCEPT`, et configure le keep-alive ainsi qu'un `TCP_USER_TIMEOUT` en mode best-effort pour les connexions. Il s'appuie uniquement sur l'optimisation automatique des sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, sans forcer `SO_RCVBUF`, afin d'éviter de désactiver l'optimisation automatique de la fenêtre de réception。
