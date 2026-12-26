<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fr/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fr/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fr/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fr/mobile.24.svg" width="100%" alt="Cliquez pour essayer AnyDB, base de données distribuée multiprotocole" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB est une base de données distribuée multi-protocole entièrement développée en Rust. Elle repose sur la clé [TiKV](https://github.com/tikv/tikv)

Elle unifie plusieurs protocoles sur une base commune de stockage distribué, de multi-locataires et de facturation de consommation, éliminant le besoin de maintenir des clusters indépendants pour chaque moteur. Elle prend en charge une extension horizontale fluide, pouvant atteindre des dizaines de millions d'instances, et est capable de gérer des millions de connexions inactives.

Outre son fonctionnement en tant que base de données maître indépendante, AnyDB peut être monté directement en tant que réplique d'une base de données maître PostgreSQL (PG) ou Valkey (Redis) existante, afin de couvrir la sauvegarde à distance, le délestage des analyses en lecture seule et la migration incrémentale. Les capacités équivalentes pour MariaDB et Oracle figurent toujours dans la feuille de route.

## Prise en charge des protocoles

PostgreSQL et Valkey sont activés par défaut côté serveur et peuvent être réduits selon les besoins via des flags de fonctionnalités Cargo. MariaDB et Oracle ne font pas partie de l'ensemble de fonctionnalités par défaut et doivent être activés explicitement. Chaque protocole écoute sur un port indépendant et isole son espace de clés dédié à l'aide d'un préfixe configurable, permettant à un seul cluster TiKV d'héberger plusieurs instances AnyDB sans interférence.

| Protocole | Port par défaut | Flag de fonctionnalité | État par défaut | Compatibilité et portée de réplication |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Activé | Protocole PostgreSQL 19 et réplication logique bidirectionnelle basée sur `pgoutput` |
| Valkey (Redis) | `6379` | `valkey` | Activé | Protocole Valkey 9.2 (RESP2 par défaut, upgrade vers RESP3 via `HELLO 3`), Lua 5.1 / fonctions (RESP2 par défaut, RESP3 activé via `setresp(3)`) et réplication `PSYNC2`/AOF |
| MariaDB (MySQL) | `3306` | `mariadb` | Désactivé, feuille de route | Protocole MariaDB 13.2 et réplication Binlog bidirectionnelle |
| Oracle (IvorySQL) | `1521` | `oracle` | Désactivé, feuille de route | Sémantique basée sur [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocole TNS et flux de modifications logiques |

Tests de régression de bout en bout couvrant la compatibilité avec les flux de travail essentiels des applications et outils d'administration open source ; pour les détails, voir [compat](https://atomgit.com/anydb/compat).

## Réplique et sauvegarde à distance

En ingérant les flux de réplication natifs de chaque protocole, AnyDB peut synchroniser les données en mode réplique sans modifier les bases de données maître existantes ni le code applicatif :

- Sauvegarde de reprise après sinistre à distance : abonnement aux modifications d'un maître amont inter-centres de données, avec persistance centralisée dans le même cluster TiKV.
- Répartition des charges en lecture seule et de reporting : traitement des requêtes métier en lecture seule, des exports statistiques et des récupérations de sauvegardes, afin d'alléger la charge du maître source.
- Prévention des boucles de réplication bidirectionnelle et bascule par étapes : utilisation d'identifiants de source de transaction pour empêcher les boucles de réplication, avec prise en charge de la comparaison en écriture double et des exercices de bascule pendant la migration.

## Multi-tenancy et gouvernance

- Isolation organisationnelle et par base de données : prise en charge d'identifiants d'organisation `u64` et d'identifiants de base de données `u64`. Une organisation inactive ne consomme qu'environ 1 Ko de métadonnées, sans allocation de thread dédié ni de Region vide.
- Ordonnancement des connexions et externalisation de l'état : grâce à [hio](https://crates.io/crates/hio), liaison par cœur de processeur et boucle d'événements réseau sans verrou. Les états des connexions inactives peuvent être externalisés et suspendus afin de maintenir la consommation mémoire de base dans des limites raisonnables.
- Gestion hiérarchique des dépassements de délai sur quatre niveaux : la valeur non nulle la plus faible parmi les niveaux organisation, base de données, utilisateur et session est adoptée comme plafond de délai, appliquant une contrainte unifiée aux requêtes lentes et aux transactions longues.
- Mesure de consommation et répartition des coûts : comptage en temps réel des opérations de lecture/écriture, de calcul et de stockage par organisation, base de données et utilisateur, facilitant la construction de systèmes de facturation multi-organisation.

## Conteneurs de très grande échelle et segmentation lexicale chinoise

- Stockage de conteneurs à l'échelle de centaines de millions : les conteneurs Hash, Set, ZSet, List, Stream et Bitmap dans Valkey (Redis) sont décomposés en sous-clés versionnées et stockés dans TiKV. Les conteneurs volumineux sont supprimés par bascule de version combinée à un nettoyage asynchrone en arrière-plan, tandis que la réactivation des files bloquantes est pilotée par le flux de modifications et les notifications inter-cœurs.
- Segmentation lexicale chinoise et recherche plein texte : la recherche plein texte SQL et Valkey Search utilisent [mcut](https://crates.io/crates/mcut) pour la segmentation lexicale chinoise et [lexf](https://crates.io/crates/lexf) pour la normalisation lexicale afin de construire l'index inversé.

## Feuille de route : MariaDB et Oracle

Le périmètre de livraison destiné aux utilisateurs à ce stade comprend PostgreSQL, Valkey et les composants de base partagés. Les protocoles, dialectes, vues système, réplication et suites de compatibilité de MariaDB et Oracle restent dans le dépôt de code et les portes de tests de régression, mais ne sont pas inclus dans l'édition par défaut :

- Les fonctionnalités Cargo par défaut de `app/srv` et `app/embed` ne comprennent que `pg`, `valkey`, `builtin_all` et `pg_abi` ; la compilation pour MariaDB ou Oracle nécessite l'activation explicite de la fonctionnalité `mariadb` ou `oracle`.
- Les configurations de conteneur et de développement local définissent par défaut `mariadb.enabled` et `oracle.enabled` à `false` ; des configurations d'intégration dédiées peuvent les réactiver.
- Les cartes de tâches associées se trouvent dans le répertoire `issue/next/`, classées par catégories : suite de compatibilité, administration, réplication, applications écosystème et performances. La branche principale actuelle n'a pas encore alloué de canaux de développement parallèles pour celles-ci.
- `./test.sh` et `./sh/clippy.sh` utilisent toujours `--all-features`, de sorte que les tests existants pour les deux moteurs servent encore de portes de régression plutôt que d'objectifs d'acceptation courants.

Pour les réactiver, il convient d'abord d'achever les tâches P0/P1 en attente pour PostgreSQL, Valkey et les composants de base partagés, de fournir au moins un chemin d'acceptation reproductible avec une application réelle, et de confirmer qu'ils ne réoccupent pas les exécutants partagés ni les chemins de protocole.

## Structure des modules

| Répertoire | Responsabilités |
| --- | --- |
| `core/` | Types indépendants du protocole, encodage/décodage de trames, codage arithmétique, sérialisation de tuples, structures de base pour la recherche plein texte et évaluation vectorielle d'expressions |
| `net/` | Primitives réseau et assemblage de moniteurs communs à tous les protocoles |
| `kv/` | Couche de transport gRPC TiKV, coprocesseurs, contrôle de débit, poignées de Keyspace et coordination de transactions |
| `engine/` | Métadonnées de répertoire, AutoID, index, stockage transactionnel, DDL en ligne, partitionnement, recherche plein texte, répertoire organisationnel, mesure de consommation et capture de modifications |
| `sql/` | Dialectes SQL, représentation intermédiaire, optimisation de plan, exécuteur, machine virtuelle et déclencheurs |
| `db/pg/` | Protocole PostgreSQL, analyse, liaison, accès réseau, moteur, vues système et réplication logique |
| `db/valkey/` | Protocole Valkey, stockage, serveur, réplication, files d'attente, Lua, JSON et recherche |
| `db/mariadb/`, `db/oracle/` | Protocoles et implémentations MariaDB et Oracle dans la feuille de route |
| `plugin/` | Plugins d'extension intégrés et adaptateur compatible ABI C de PG |
| `app/` | Temps d'exécution embarqué, démons de service, interface d'administration et outils en ligne de commande |
| `dev/` | Doubles de test et environnement d'exécution d'assistance au développement |
| `tests/` | Cas de test pour l'évaluation de la compatibilité du noyau et la validation bout en bout |

## Prise en main avec des conteneurs

Clonez le [dépôt de déploiement par conteneur AnyDB](https://github.com/anydb-run/docker) pour démarrer en un clic un cluster de démonstration ou un environnement de développement local avec console intégrée :

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cluster minimal (données persistées montées dans ./data/pd et ./data/tikv)
./up.js

# Ou démarrage d'un environnement de développement local en un clic, incluant les consoles pgAdmin 4 et phpMyAdmin sans mot de passe
./dev.js
```

Pour les réseaux en Chine continentale, vous pouvez utiliser l'adresse AtomGit `https://atomgit.com/anydb/docker.git` à la place ; pour plus de détails sur les options de configuration et les paramètres, consultez [docker](https://atomgit.com/anydb/docker).

## Construction et exécution

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Exécution des tests

Dans le répertoire racine du dépôt, exécutez `./test.sh` pour activer toutes les fonctionnalités, lancer les tests courants et récapituler les échecs. En développement, utilisez `-p` pour sélectionner des paquets et `--test` pour sélectionner des groupes de tests, afin d'éviter de compiler des tests non pertinents. Vous pouvez ajouter des fragments de noms de cas en fin de ligne.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

Les cas de test Valkey pour les droits d'accès, les commandes, le réseau, les pipelines et le stockage se trouvent respectivement dans `access`, `command`, `network`, `pipeline` et `storage`. Ajoutez les nouveaux cas dans le répertoire correspondant et enregistrez le module dans `main.rs`. Les tests nécessitant un allocateur global indépendant sont compilés séparément.

L'interface d'administration dispose d'un espace de travail (workspace) indépendant ; exécutez `./app/admin/test.sh` pour vérifier les permissions et la lecture/écriture d'utilisation locales. Ajoutez `--all` pour valider simultanément l'ouverture réelle de bases de données, les groupes de calcul et les flux de facturation ; `anydbd` doit d'abord être compilé.

### Configuration

Les fichiers de configuration adoptent le format [NestedText](https://nestedtext.org/) et sont analysés par [serde_nt](https://crates.io/crates/serde_nt) :

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix` : préfixe d'espace de clés de l'API v2 partagé par tous les moteurs.
- `node_id` : numéro de nœud de calcul globalement unique.
- `auto_create_keyspace` : si l'espace de clés n'existe pas, l'indique de le créer automatiquement via PD.
- `worker_core_cnt` : nombre de cœurs de travail. Le système affecte automatiquement un cœur supplémentaire d'infrastructure pour CDC et GC.
- `admin_listen` : adresse d'écoute de l'interface d'administration et des métriques de surveillance.
- `default_org_timeout` : modèle de délai par défaut pour les nouvelles organisations, en millisecondes (`0` signifie illimité).
- `tls_mode` : mode de sécurité du transport ; prend en charge `disabled`, `allow` et `require`, les deux derniers nécessitant la configuration simultanée de `tls_cert` et `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey` : sections de configuration indépendantes pour chaque moteur ; `enabled` contrôle l'activation de l'écoute et `plain_listen` configure l'adresse d'écoute en texte brut.
- `valkey.inline_value_max_byte` : limite de taille pour le stockage en ligne d'une valeur ; au-delà, le passage au mode par morceaux s'effectue.
- `tikv.pd_endpoint_li` : liste d'adresses de nœuds PD séparées par des virgules.

## Publication précompilée et construction multiplateforme

À chaque pousse de la balise `pg-v*`, le workflow construit en parallèle, dans un conteneur Linux, les six paquets de publication pour les cibles Linux, macOS et Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` et `SHA256SUMS.txt`), puis les publie dans GitHub Releases.

Aperçu local de la construction, de la validation et du flux de publication en un clic :

```bash
# Compilation croisée locale via Docker et validation de toutes les cibles (source d'images par défaut : ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Prévisualisation ou exécution de la publication en un clic (mise à jour de VERSION, commit, balisage et pousse vers GitHub via SSH)
./dist.js --dry-run
./dist.js
```

Pour les variables d'environnement hiérarchisées (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), les mises à jour planifiées des images et la description des scripts de workflow, voir [Publication multiplateforme et intégration continue](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Pour les tests de charge et les résultats comparatifs, consultez [bench](https://atomgit.com/anydb/bench).
