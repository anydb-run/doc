# AnyDB

AnyDB est une base de données distribuée et multi-protocole, écrite entièrement en Rust. Construite sur le magasin clé-valeur [TiKV](https://github.com/tikv/tikv) et une planification sans verrouillage par cœur, elle propose actuellement PostgreSQL (PG) et Valkey (Redis) comme principale offre, tout en renforçant en permanence les fondations partagées d'organisation, de catalogue, de transaction, d'indexation et de collecte de déchets. MariaDB (MySQL) et Oracle (IvorySQL) conservent leurs implémentations et leurs tests, mais sont désactivés par défaut et reportés sur la feuille de route.

Il consolide plusieurs protocoles sur une seule base de stockage distribuée, de multi-locataire et de facturation, éliminant la nécessité de maintenir des clusters distincts pour différents moteurs. Il prend également en charge le redimensionnement horizontal fluide jusqu'à l'échelle des dizaines de millions et peut héberger des millions de connexions inactives.

En plus de fonctionner comme base de données primaire autonome, AnyDB peut être rattaché directement en tant que réplique d'une base de données primaire existante PostgreSQL (PG) ou Valkey (Redis), pour la sauvegarde hors site, le délestage de l'analyse en lecture seule et la migration incrémentale. Les mêmes capacités pour MariaDB et Oracle demeurent sur la feuille de route.

## Prise en charge des protocoles

PostgreSQL et Valkey sont activés par défaut sur le serveur et peuvent être réduits sélectivement à l'aide des drapeaux de fonctionnalité Cargo. MariaDB et Oracle ne font pas partie de l'ensemble de fonctionnalités par défaut et nécessitent une activation explicite. Chaque protocole écoute sur un port distinct et isole son propre espace de clés à l'aide d'un préfixe configurable, permettant à un unique cluster TiKV d'héberger plusieurs instances AnyDB sans interférence.

| Protocole | Port par défaut | Drapeau de fonctionnalité | État par défaut | Compatibilité et périmètre de réplication |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Activé | Protocole PostgreSQL 19 et réplication logique bidirectionnelle via `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Activé | Protocole Valkey 9.2 (RESP2 par défaut, avec passage à RESP3 via `HELLO 3`), Lua 5.1/Fonction (RESP2 par défaut, avec RESP3 activé via `setresp(3)`), et réplication `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Désactivé, feuille de route | Protocole MariaDB 11.8 et réplication Binlog bidirectionnelle |
| Oracle(IvorySQL) | `1521` | `oracle` | Désactivé, feuille de route | Sémantique basée sur [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocole TNS et flux de changements logiques |

Des tests de régression bout en bout couvrant la compatibilité des principaux flux de travail avec des applications et outils d'administration en code source ouvert sont disponibles dans [compat](https://atomgit.com/anydb/compat).

## Répliques et sauvegarde hors site

En ingérant le flux de réplication natif de chaque protocole, AnyDB peut synchroniser les données en tant que réplique sans modifier les bases de données principales existantes ni le code applicatif :

- Sauvegarde de reprise après sinistre hors site : s'abonner aux modifications d'une base principale amont traversant les centres de données et les conserver de manière centralisée dans le même cluster TiKV.
- Délestage des requêtes en lecture seule et du reporting : traiter les requêtes métier en lecture seule, les exports statistiques et les extractions de sauvegarde afin de réduire la charge sur la base principale source.
- Prévention des boucles bidirectionnelles et basculement progressif : utiliser les identifiants d'origine des transactions pour éviter les boucles de réplication, avec prise en charge des comparaisons de double écriture et des exercices de basculement pendant la migration.

## Multi-locataire et gouvernance

- Isolation des organisations et des bases de données : prend en charge les identifiants d'organisation `u64` et les identifiants de base de données `u64`. Une organisation inactive ne consomme qu'environ 1 Ko de métadonnées et ne se voit allouer ni threads dédiés ni régions vides.
- Planification des connexions et déshydratation : met en œuvre le rattachement par cœur de processeur et des boucles d'événements réseau sans verrouillage via [hio](https://crates.io/crates/hio). L'état des connexions inactives peut être déshydraté et mis en veille pour maintenir le plancher mémoire sous contrôle.
- Gouvernance des délais d'attente à quatre niveaux : la plus petite valeur non nulle parmi les niveaux organisation, base de données, utilisateur et session est utilisée comme limite de délai d'attente, ce qui impose des contraintes uniformes sur les requêtes lentes et les transactions de longue durée.
- Mesure de l'utilisation et répartition des coûts : fournit des statistiques en temps réel sur les lectures et les écritures, la consommation de calcul et de stockage par organisation, base de données et utilisateur, facilitant ainsi la création d'un système de facturation multi-organisations.

## Conteneurs à très grande échelle et segmentation de mots chinois

- Stockage pour des centaines de millions de conteneurs : les conteneurs Hash, Set, ZSet, List, Stream et Bitmap de Valkey (Redis) sont divisés en sous-clés versionnées et stockés dans TiKV. Les conteneurs volumineux sont supprimés par commutation de version combinée à un nettoyage asynchrone en arrière-plan, tandis que les réveils des files d'attente bloquantes sont déclenchés par des flux de modifications et des notifications inter-cœurs.
- Segmentation de mots chinois et recherche plein texte : la recherche plein texte SQL et Valkey Search utilisent toutes deux [mcut](https://crates.io/crates/mcut) pour la segmentation de mots chinois et [lexf](https://crates.io/crates/lexf) pour la normalisation des formes de mots afin de construire des index inversés.

## Feuille de route : MariaDB et Oracle

Le périmètre de livraison visible par l'utilisateur pour cette phase est PostgreSQL, Valkey et la fondation partagée. Les suites de protocole, de dialecte, de vue système, de réplication et de compatibilité de MariaDB et Oracle restent dans le dépôt et sous la barrière de régression, mais elles ne font pas partie de la distribution par défaut :

- Les fonctionnalités Cargo par défaut de `app/srv` et `app/embed` ne contiennent que `pg`, `valkey`, `builtin_all` et `pg_abi` ; la compilation de MariaDB ou Oracle nécessite une fonctionnalité explicite `mariadb` ou `oracle`.
- Les configurations de conteneur et de développement local définissent par défaut `mariadb.enabled` et `oracle.enabled` sur `false` ; les configurations d'intégration dédiées peuvent les réactiver.
- Leurs fiches de tâche se trouvent sous `issue/next/`, regroupées par suite de compatibilité, administration, réplication, applications de l'écosystème et performance. La branche principale actuelle n'active pas de files concurrentes pour celles-ci.
- `./test.sh` et `./sh/clippy.sh` continuent d'utiliser `--all-features`, de sorte que les tests existants pour les deux moteurs restent une barrière de non-régression plutôt qu'un objectif d'acceptation en cours.

Leur réactivation exige d'assainir le backlog P0/P1 de PostgreSQL, Valkey et de la fondation partagée, de fournir au moins un chemin d'acceptation reproductible basé sur une application réelle et de confirmer qu'elles ne reprennent plus le contrôle des chemins d'exécution ou de protocole partagés.

## Structure des modules

| Répertoire | Responsabilités |
| --- | --- |
| `core/` | Types agnostiques du protocole, codage arithmétique, sérialisation de tuples et évaluation vectorisée d'expressions |
| `codec/` | Encodage binaire et outils de génération de code |
| `kv/` | Couche de transport gRPC de TiKV, contrôle de flux, handles de Keyspace et coordination des transactions |
| `engine/` | Métadonnées du catalogue, AutoID, index, stockage transactionnel, DDL en ligne, partitionnement et recherche plein texte |
| `pg/` | Protocole de fil PostgreSQL, entrée réseau, SPI, réplication logique et serveur |
| `sql/` | Analyse syntaxique SQL, optimiseur, génération de plans d'exécution, vues système, langages procéduraux et déclencheurs |
| `plugin/` | Plugins d'extension intégrés et adaptateurs de compatibilité avec l'ABI C de PG |
| `app/` | Environnement d'exécution embarqué, démon de service et outils en ligne de commande |
| `tests/` | Évaluations de compatibilité fondamentales et cas de test de validation de bout en bout |

## Démarrage rapide avec des conteneurs

Clonez le dépôt autonome [AnyDB container deployment repository](https://github.com/anydb-run/docker) pour déployer en un clic un cluster de démonstration ou un environnement de développement local doté d'une console intégrée :

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cluster central minimal (persistance des données montée sur ./data/pd et ./data/tikv)
./up.js

# Ou lancez l'environnement de développement local en un clic avec pgAdmin 4 sans mot de passe et la console phpMyAdmin
./dev.js
```

Pour les réseaux situés en Chine continentale, vous pouvez utiliser l'URL AtomGit `https://atomgit.com/anydb/docker.git` à la place ; consultez [docker](https://atomgit.com/anydb/docker) pour plus d'informations sur les options et paramètres de configuration.

## Construction et exécution

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

Les fichiers de configuration utilisent le format [NestedText](https://nestedtext.org/) et sont analysés par [serde_nt](https://crates.io/crates/serde_nt) :

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace` : nom de l'espace de clés de l'API v2.
- `auto_create_keyspace` : indique s'il faut créer automatiquement l'espace de clés via PD s'il n'existe pas.
- `worker_core_cnt` : nombre de cœurs de travail. Un cœur supplémentaire pour l'infrastructure est automatiquement alloué à CDC et GC.
- `plain_listen` : adresse d'écoute pour les services en clair.
- `admin_listen` : adresse d'écoute pour l'interface d'administration et les métriques de surveillance.
- `default_org_timeout` : modèle de délai d'attente par défaut pour les organisations nouvellement créées, en millisecondes (`0` signifie aucune limite).
- `tls_mode` : mode de sécurité du transport ; prend en charge `disabled`, `allow` et `require`.
- `tikv.pd_endpoint_li` : liste d'adresses de nœuds PD séparées par des virgules.

Consultez [bench](https://atomgit.com/anydb/bench) pour les tests de charge de performance et les résultats comparatifs.
