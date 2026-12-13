# AnyDB

AnyDB est une base de données distribuée multi-protocoles entièrement écrite en Rust, construite sur le stockage clé-valeur [TiKV](https://github.com/tikv/tikv) et une planification sans verrou par cœur, compatible nativement avec les quatre protocoles PostgreSQL (PG), MariaDB (MySQL), Oracle (IvorySQL) et Valkey (Redis).

Il regroupe plusieurs protocoles sur une même infrastructure de stockage distribué, de multi-tenancy et de métrage, évitant ainsi de maintenir des clusters distincts pour chaque moteur ; il prend également en charge une extension horizontale fluide jusqu'à l'échelle des dizaines de millions d'éléments ainsi que la gestion de millions de connexions inactives.

En plus de fonctionner comme base de données principale autonome, AnyDB peut également être monté directement en tant que réplique de bases de données principales existantes PostgreSQL (PG), MariaDB (MySQL), Oracle ou Valkey (Redis), pour des sauvegardes géographiques, le délestage des requêtes en lecture seule et des migrations progressives.

## Prise en charge des protocoles

Le serveur active par défaut tous les protocoles, qui peuvent être désactivés à la demande via des fonctionnalités Cargo ; chaque protocole écoute sur un port distinct et isole son propre Keyspace selon un préfixe configurable, si bien qu'un seul cluster TiKV peut héberger plusieurs instances AnyDB sans interférence mutuelle.

| Protocole | Port par défaut | Fonctionnalité | Compatibilité et portée de réplication |
| --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Protocole PostgreSQL 19 et réplication logique bidirectionnelle avec `pgoutput` |
| MariaDB (MySQL) | `3306` | `mariadb` | Protocole MariaDB 11.8 et réplication bidirectionnelle avec Binlog |
| Oracle (IvorySQL) | `1521` | `oracle` | Sémantique de référence [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocole TNS et flux de modifications logiques |
| Valkey (Redis) | `6379` | `valkey` | Protocole Valkey 9.2 (RESP2 par défaut, mise à niveau vers RESP3 via `HELLO 3`), Lua 5.1/Function (RESP2 par défaut, activation de RESP3 via `setresp(3)`) et réplication `PSYNC2`/AOF |

Les tests de régression de bout en bout portant sur la compatibilité du flux principal avec les applications open source et les outils d'administration sont disponibles dans [compat](https://atomgit.com/anydb/compat).

## Répliques et sauvegardes géographiques

Grâce à l'intégration des flux de réplication natifs de chaque protocole, AnyDB peut synchroniser des données en tant que réplique sans modifier la base de données principale ni le code applicatif existant :

- Sauvegarde et reprise après sinistre géographiques : souscription aux modifications de la base de données principale distante entre centres de données, avec persistance centralisée dans un même cluster TiKV.
- Délestage des requêtes en lecture seule et des rapports : prise en charge des requêtes en lecture seule, des exports statistiques et des extractions de sauvegarde, réduisant ainsi la charge sur la base de données principale source.
- Prévention des boucles bidirectionnelles et basculement progressif : identification de la source des transactions pour éviter les boucles de réplication, avec prise en charge de la comparaison en double écriture et des tests de basculement pendant la migration.

## Multi-tenancy et gouvernance

- Isolation des locataires et des bases de données : prise en charge d'identifiants de locataire et de base de données de type `u64` ; un locataire inactif n'occupe qu'environ 1 Ko de métadonnées, sans allouer de thread ni de Region dédiés.
- Planification des connexions et mise en veille : implémentation basée sur [hio](https://crates.io/crates/hio) pour la liaison par cœur et une boucle d'événements réseau sans verrou ; les connexions inactives peuvent être mises en veille pour maîtriser le plancher de consommation mémoire.
- Gouvernance des délais d'attente à quatre niveaux : la valeur minimale non nulle parmi les quatre niveaux (locataire, base de données, utilisateur, session) est utilisée comme limite de délai d'attente, pour encadrer uniformément les requêtes lentes et les transactions longues.
- Facturation à l'usage : statistiques en temps réel de la consommation de lecture/écriture, de calcul et de stockage par locataire, par base de données et par utilisateur, facilitant la mise en place d'un système de facturation multi-locataires.

## Conteneurs massifs et segmentation du chinois

- Stockage de centaines de millions de conteneurs : les types Hash, Set, ZSet, List, Stream et Bitmap de Valkey (Redis) sont divisés en sous-clés versionnées et stockés dans TiKV ; la suppression de grands conteneurs s'effectue par changement de version et nettoyage asynchrone en arrière-plan, tandis que les files d'attente bloquantes sont réveillées grâce aux flux de modifications et aux notifications inter-cœurs.
- Segmentation du chinois et recherche plein texte : la recherche plein texte SQL et la recherche Valkey partagent [mcut](https://crates.io/crates/mcut) pour la segmentation du chinois et [lexf](https://crates.io/crates/lexf) pour la normalisation lexicale afin de construire des index inversés.

## Structure des modules

| Répertoire | Responsabilités |
| --- | --- |
| `core/` | Types indépendants du protocole, codage arithmétique, sérialisation de tuples et évaluation d'expressions vectorisées |
| `codec/` | Outils de codage binaire et de génération de code |
| `kv/` | Couche de transport gRPC TiKV, contrôle de flux, handles de Keyspace et coordination des transactions |
| `engine/` | Métadonnées de répertoire, AutoID, index, stockage transactionnel, DDL en ligne, partitionnement et recherche plein texte |
| `pg/` | Protocole ligne PostgreSQL, accès réseau, SPI, réplication logique et serveur |
| `sql/` | Analyse SQL, optimiseur, génération de plans d'exécution, vues système, langages procéduraux et déclencheurs |
| `plugin/` | Extensions intégrées et compatibilité avec l'ABI PG C |
| `app/` | Exécutable embarqué, démon de service et outils en ligne de commande |
| `tests/` | Évaluation de compatibilité du noyau et cas de validation de bout en bout |

## Démarrage rapide des conteneurs

Cloner le [répertoire indépendant de déploiement conteneur AnyDB](https://github.com/anydb-run/docker) permet de tester en un clic le cluster de démonstration ou l'environnement de développement local avec console intégrée :

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cluster de démonstration minimal (persistance des données montée dans ./data/pd et ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Ou lancer l'environnement de développement local en un clic avec console pgAdmin sans mot de passe
cd dev && ./up.js
```

Pour les réseaux chinois, utiliser plutôt l'adresse AtomGit `https://atomgit.com/anydb/docker.git` ; pour plus de détails sur la configuration et les paramètres, se reporter à [docker](https://atomgit.com/anydb/docker).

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

Le fichier de configuration utilise le format [NestedText](https://nestedtext.org/) (analysé par [serde_nt](https://crates.io/crates/serde_nt)) :

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace` : nom du Keyspace pour l'API v2.
- `auto_create_keyspace` : indique si le Keyspace doit être automatiquement créé par PD en cas d'absence.
- `worker_core_cnt` : nombre de cœurs de travail ; un cœur supplémentaire est automatiquement alloué à l'infrastructure pour CDC et GC.
- `plain_listen` : adresse d'écoute du service en clair.
- `admin_listen` : adresse d'écoute de l'interface d'administration et des métriques de surveillance.
- `default_tenant_timeout` : modèle de délai d'attente par défaut pour les nouveaux locataires (en millisecondes ; `0` signifie aucune limite).
- `tls_mode` : mode de sécurité de transport, prenant en charge `disabled`, `allow` et `require`.
- `tikv.pd_endpoint_li` : liste d'adresses des nœuds PD, séparées par des virgules.

Les résultats des tests de charge et des comparaisons de performances sont disponibles dans [bench](https://atomgit.com/anydb/bench).
