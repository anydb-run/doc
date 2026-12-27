<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fr/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fr/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fr/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fr/mobile.24.svg" width="100%" alt="Cliquez pour essayer AnyDB, base de données distribuée multi-protocoles" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB est une base de données multi-protocoles entièrement écrite en Rust, construite autour d'une interface de stockage clé-valeur unifiée, d'un temps d'exécution sans verrou à cœur unique partagé et d'un moteur de stockage local haute densité.

Elle intègre plusieurs protocoles sur la base d'un moteur de stockage unifié, d'une architecture multi-locataire et d'un système de mesure de l'utilisation, éliminant la nécessité de maintenir des instances distinctes pour chaque moteur. Elle prend en charge une extension progressive ainsi que la déshydratation et la mise en veille de millions de connexions inactives.

Outre son fonctionnement en tant que base de données maître indépendante, AnyDB peut être monté directement en tant que réplique d'une base de données maître PostgreSQL (PG) ou Valkey (Redis) existante, afin de couvrir la sauvegarde à distance, le délestage des analyses en lecture seule et la migration incrémentale. Les capacités équivalentes pour MariaDB et Oracle figurent toujours dans la feuille de route.

## Prise en charge des protocoles

PostgreSQL et Valkey sont activés par défaut côté serveur et peuvent être désactivés à la demande via des indicateurs de fonctionnalité Cargo. MariaDB et Oracle ne font pas partie de l'ensemble de fonctionnalités par défaut et doivent être explicitement activés. Chaque protocole écoute sur un port distinct et isole son propre espace de données via un préfixe d'espace de clés, permettant à une même instance d'héberger plusieurs espaces de travail sans interférence mutuelle.

- PostgreSQL (`pg`, activé par défaut, port par défaut `5432`) : protocole PostgreSQL 19 et réplication logique bidirectionnelle basée sur `pgoutput`.
- Valkey (`valkey`, activé par défaut, port par défaut `6379`) : protocole Valkey 9.2 (RESP2 par défaut, mise à niveau vers RESP3 via `HELLO 3`), Lua 5.1/fonctions (RESP2 par défaut, activation de RESP3 via `setresp(3)`) ainsi que `PSYNC2`/réplication AOF.
- MariaDB (`mariadb`, désactivé par défaut, feuille de route, port par défaut `3306`) : protocole MariaDB 13.2 et réplication Binlog bidirectionnelle.
- Oracle (`oracle`, désactivé par défaut, feuille de route, port par défaut `1521`) : sémantique basée sur [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocole TNS et flux de modifications logiques.

Tests de régression de bout en bout couvrant la compatibilité avec les flux de travail essentiels des applications et outils d'administration open source ; pour les détails, voir [compat](https://atomgit.com/anydb/compat).

## Réplique et sauvegarde à distance

En ingérant les flux de réplication natifs de chaque protocole, AnyDB peut synchroniser les données en mode réplique sans modifier les bases de données maître existantes ni le code applicatif :

- Sauvegarde et reprise après sinistre à distance : abonnement aux modifications de la base principale upstream située dans un autre centre de données, avec persistance de ces modifications dans le stockage clé-valeur unifié.
- Répartition des charges en lecture seule et de reporting : traitement des requêtes métier en lecture seule, des exports statistiques et des récupérations de sauvegardes, afin d'alléger la charge du maître source.
- Prévention des boucles de réplication bidirectionnelle et bascule par étapes : utilisation d'identifiants de source de transaction pour empêcher les boucles de réplication, avec prise en charge de la comparaison en écriture double et des exercices de bascule pendant la migration.

## Multi-tenancy et gouvernance

- Isolation des organisations et des bases de données : prise en charge d'identifiants d'organisation `u64` et d'identifiants de base de données `u64`. Une organisation inactivoconsomme uniquement environ 1 Ko de métadonnées et ne se voit attribuer ni thread dédié ni zone vide.
- Ordonnancement des connexions et externalisation de l'état : grâce à [hio](https://crates.io/crates/hio), liaison par cœur de processeur et boucle d'événements réseau sans verrou. Les états des connexions inactives peuvent être externalisés et suspendus afin de maintenir la consommation mémoire de base dans des limites raisonnables.
- Gestion hiérarchique des dépassements de délai sur quatre niveaux : la valeur non nulle la plus faible parmi les niveaux organisation, base de données, utilisateur et session est adoptée comme plafond de délai, appliquant une contrainte unifiée aux requêtes lentes et aux transactions longues.
- Mesure de consommation et répartition des coûts : comptage en temps réel des opérations de lecture/écriture, de calcul et de stockage par organisation, base de données et utilisateur, facilitant la construction de systèmes de facturation multi-organisation.

## Conteneurs de très grande échelle et segmentation lexicale chinoise

- Stockage de centaines de millions de conteneurs : les conteneurs Hash, Set, ZSet, List, Stream et Bitmap de Valkey (Redis) sont décomposés en sous-clés versionnées et stockés dans le stockage clé-valeur. La suppression des grands conteneurs s'effectue par basculement de version combiné à un nettoyage asynchrone en arrière-plan, tandis que le réveil des files d'attente bloquées est piloté par les flux de modifications et les notifications inter-cœurs.
- Segmentation lexicale chinoise et recherche plein texte : la recherche plein texte SQL et Valkey Search utilisent [mcut](https://crates.io/crates/mcut) pour la segmentation lexicale chinoise et [lexf](https://crates.io/crates/lexf) pour la normalisation lexicale afin de construire l'index inversé.

## Feuille de route : MariaDB et Oracle

Le périmètre de livraison destiné aux utilisateurs à ce stade comprend PostgreSQL, Valkey et les composants de base partagés. Les protocoles, dialectes, vues système, réplication et suites de compatibilité de MariaDB et Oracle restent dans le dépôt de code et les portes de tests de régression, mais ne sont pas inclus dans l'édition par défaut :

- Les fonctionnalités Cargo par défaut de `app/srv` et `app/embed` ne comprennent que `pg`, `valkey`, `builtin_all` et `pg_abi` ; la compilation pour MariaDB ou Oracle nécessite l'activation explicite de la fonctionnalité `mariadb` ou `oracle`.
- Les configurations de conteneur et de développement local définissent par défaut `mariadb.enabled` et `oracle.enabled` à `false` ; des configurations d'intégration dédiées peuvent les réactiver.
- Les cartes de tâches associées se trouvent dans le répertoire `issue/next/`, classées par catégories : suite de compatibilité, administration, réplication, applications écosystème et performances. La branche principale actuelle n'a pas encore alloué de canaux de développement parallèles pour celles-ci.
- `./test.sh` et `./sh/clippy.sh` utilisent toujours `--all-features`, de sorte que les tests existants pour les deux moteurs servent encore de portes de régression plutôt que d'objectifs d'acceptation courants.

Pour les réactiver, il convient d'abord d'achever les tâches P0/P1 en attente pour PostgreSQL, Valkey et les composants de base partagés, de fournir au moins un chemin d'acceptation reproductible avec une application réelle, et de confirmer qu'ils ne réoccupent pas les exécutants partagés ni les chemins de protocole.

## Structure des modules

- `core/` : types de base indépendants du protocole, codage arithmétique, sérialisation de tuples, structures de base pour la recherche plein texte et évaluation vectorisée d'expressions.
- `net/` : primitives réseau et assemblage d'écouteurs partagés entre protocoles.
- `kv/` : interface de stockage unifiée (`spi`), format compact, moteur LSM local, transactions MVCC, routage par sharding, RPC et compression asynchrone.
- `engine/` : métadonnées de répertoire, AutoID, index, stockage transactionnel, DDL en ligne, partitionnement, recherche plein texte, répertoire d'organisation, mesure de l'utilisation et capture des modifications.
- `sql/` : dialectes SQL, représentation intermédiaire, optimisation de plan, exécuteur, machine virtuelle et déclencheurs.
- `db/pg/` : protocole PostgreSQL, analyse syntaxique, liaison, accès réseau, moteur, vues système et réplication logique.
- `db/valkey/` : protocole Valkey, stockage, serveur, réplication, files d'attente, Lua, JSON et recherche.
- `db/mariadb/`, `db/oracle/` : protocoles et implémentations de MariaDB et Oracle, prévus dans la feuille de route.
- `plugin/` : extensions intégrées et adaptateurs compatibles avec l'ABI C de PG.
- `app/` : temps d'exécution embarqué, démon de service, interface d'administration et outils en ligne de commande.
- `dev/` : doublures de test et temps d'exécution d'assistance au développement.
- `tests/` : cas de test d'évaluation de la compatibilité du noyau et de validation de bout en bout.

## Prise en main avec des conteneurs

Clonez le dépôt indépendant [AnyDB Container Deployment](https://github.com/anydb-run/docker) pour démarrer en un clic un environnement de développement local à nœud unique ou doté d'une console intégrée :

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Service minimal à nœud unique (données persistantes montées dans ./data/anydb)
./up.js

# Ou démarrez l'environnement de développement local en un clic, qui inclut les consoles pgAdmin 4, phpMyAdmin et DbGate sans mot de passe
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
```

- `keyspace_prefix` : préfixe d'espace de clés partagé entre les différents moteurs.
- `node_id` : numéro de nœud globalement unique.
- `auto_create_keyspace` : indique s'il faut créer automatiquement l'espace de clés s'il n'existe pas.
- `worker_core_cnt` : nombre de cœurs de travail. Le système affecte automatiquement un cœur supplémentaire d'infrastructure pour CDC et GC.
- `admin_listen` : adresse d'écoute de l'interface d'administration et des métriques de surveillance.
- `default_org_timeout` : modèle de délai par défaut pour les nouvelles organisations, en millisecondes (`0` signifie illimité).
- `tls_mode` : mode de sécurité du transport ; prend en charge `disabled`, `allow` et `require`, les deux derniers nécessitant la configuration simultanée de `tls_cert` et `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey` : sections de configuration indépendantes pour chaque moteur ; `enabled` contrôle l'activation de l'écoute et `plain_listen` configure l'adresse d'écoute en texte brut.
- `valkey.inline_value_max_byte` : limite de taille pour le stockage en ligne d'une valeur ; au-delà, le passage au mode par morceaux s'effectue.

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
