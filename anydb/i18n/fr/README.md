<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fr/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fr/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fr/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/fr/mobile.24.svg" width="100%" alt="Cliquez pour essayer la base de données distribuée AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

À l'ère de l'intelligence artificielle, les principaux utilisateurs des bases de données passent progressivement des humains aux agents intelligents.

Un dialogue, une tâche, une génération d'application : les bases de données sont créées à tout moment et en tout lieu, et continuent de croître.

Ce nouveau modèle de bases de données infinies vient directement contrecarrer l'architecture des bases de données traditionnelles :

- Des micro-bases de données massives que le système ne peut plus absorber :

  Les bases de données traditionnelles allouent des processus, de la mémoire partagée et des pools de connexions par instance, ce qui entraîne une consommation importante de mémoire même à l'état vide.

  Face à une infinité de micro-bases créées à la demande et laissées en veille prolongée, le matériel est mis à bout de souffle.

- Complexité opérationnelle élevée :

  Avec la baisse continue des coûts de développement, « créer un site web en une seule phrase » est devenu monnaie courante.

  La configuration de l'environnement et des clés pour les agents intelligents devient un nouveau coût opérationnel.

  Bases de données, stockage d'objets, noms de domaine, certificats, messagerie, tâches planifiées, et ainsi de suite.

  Les multiples services fonctionnent chacun de leur côté, ce qui rend leur maintenance coûteuse.

- Extensibilité limitée :

  Les solutions telles que [Cloudflare D1](https://developers.cloudflare.com/d1/platform/limits/), basées sur SQLite et le stockage d'objets, sont légères au démarrage, mais la capacité maximale d'une base ne dépasse pas 10 GB, et les écritures sont limitées par un traitement sériel en point unique.

  Dès qu'une application créée à la volée connaît une forte hausse de trafic et une augmentation massive des données, elle atteint rapidement les plafonds architecturaux de capacité et de débit.

Une nouvelle ère exige une nouvelle architecture.

AnyDB est né pour répondre à ce besoin : une fondation full stack construite de zéro en Rust, conçue spécifiquement pour l'ère de l'intelligence artificielle afin de soutenir un nombre illimité de bases de données.

AnyDB = stockage d'objets + base de données + environnement d'exécution de fonctions sans serveur + tâches planifiées + serveur de messagerie + demande automatisée de certificats + résolution de noms de domaine + …

## Avantages architecturaux

### Prise en charge d'un nombre illimité de bases de données et de tables

Dans les bases de données traditionnelles, chaque nouvelle base ou table exige la création de répertoires et de plusieurs fichiers physiques sur le système de fichiers, ainsi que la duplication des catalogues système ; cela consomme plusieurs Mo de disque ainsi qu'un volume non négligeable de mémoire et de descripteurs de fichiers. À partir de dizaines de milliers d'objets, le nœud s'effondre.

Dans AnyDB, chaque organisation, base de données et table n'est qu'un préfixe numéroté léger au sein d'un espace de clés unifié : aucun fichier physique n'est créé, aucun processus dédié ou pool mémoire fixe n'est alloué.

Créer une organisation ou une base de données vide n'ajoute qu'environ 1 Ko de métadonnées sur disque ; créer une table vide n'ajoute que quelques centaines d'octets de métadonnées.

Les données et les métadonnées sont chargées à la demande et évacuées automatiquement en cas d'inactivité : même si des millions de bases et de tables, créées par des agents puis laissées en veille prolongée, dorment dans le cluster, l'empreinte mémoire est quasi nulle en l'absence de requêtes, et la réponse est immédiate dès qu'une requête arrive.

### Une seule base couvre toute la pile et réduit les coûts d'exploitation

Une image regroupe l'ensemble des composants backend d'un site web, activables à la demande :

- Base de données relationnelle distribuée (compatible PostgreSQL, avec recherche vectorielle et en texte intégral intégrées)
- Lecture/écriture clé-valeur avec Valkey, scripts Lua et répliques en lecture seule
- Stockage d'objets compatible S3
- Environnement d'exécution de fonctions serverless
- Tâches planifiées distribuées
- Serveur de messagerie
- Provisionnement automatisé de certificats
- Résolution DNS autoritaire

Gestion centralisée des autorisations, des quotas et du recyclage de tous les services au sein d'une même organisation.

Intégrer l'environnement d'exécution serverless, le moteur de base de données et le stockage d'objets dans un même processus supprime directement les frais de communication inter-services et apporte des gains de performance substantiels :

- Suppression des coûts réseau multi-sauts et de passerelle :

  Dans les architectures cloud traditionnelles, une fonction qui interroge la base doit traverser le réseau, effectuer une poignée de main TLS et passer par un proxy de pool de connexions (généralement 1 à 5 ms dans le même centre de données, 10 à 30 ms en inter-zones ou via une passerelle HTTP) ; les lectures et écritures du stockage d'objets cloud par une fonction ou une base impliquent en outre du HTTPS, une authentification par signature et un routage par passerelle (10 à 50 ms par opération, avec des latences de queue atteignant souvent 50 à 150 ms).

  Une seule requête métier ne comportant que quelques interrogations de base et une ou deux lectures/écritures de fichiers consomme déjà des dizaines à des centaines de millisecondes rien qu'en aller-retours réseau inter-services.

- Connexion directe en mémoire, réduisant considérablement la latence :

  AnyDB intègre son environnement d'exécution `workerd` embarqué, son moteur de base de données et son stockage d'objets dans un même processus partageant une unique boucle d'événements `hio` ; les accès d'une fonction à la base, au stockage d'objets et aux déclencheurs du nœud local passent directement par des canaux intra-processus, sans HTTP, sans poignée de main cryptographique supplémentaire et sans routage par une passerelle externe.

  Sur un nœud unique, une interrogation de base ou une lecture/écriture d'objet descend à l'échelle de 0,1 à 0,5 ms (entre nœuds du cluster via une connexion QUIC directe sur le réseau interne, comptez seulement 0,5 à 2 ms).

  Par rapport à une architecture multi-services classique, la latence de chaque échange de stockage ou de requête peut être réduite de 10 à 50 fois ; pour les API typiques et les tâches d'agents qui effectuent en séquence des requêtes successives, des opérations de fichiers et des rappels dans une même requête, la vitesse de réponse globale est généralement améliorée de 5 à 20 fois, et la latence en queue sous forte concurrence est nettement réduite.

### Réduction significative des coûts de stockage

- Stockage d'objets : codage par suppression de codes (erasure coding) et compression transparente par niveaux

  Contrairement aux trois réplicas traditionnels qui exigent 3× l'espace disque, le codage par suppression ne demande que 1,5× (petits clusters : `2+1`, `4+2`) voire 1,25× (grands clusters : `8+2`, `16+4`) ; la seule redondance permet déjà d'économiser 50 % à plus de 58 % d'espace.

  Y ajouter la compression transparente par niveaux `mzstd` (implémentation pure Rust) et LZ4 permet, pour les objets de type journaux, JSON ou texte, d'économiser encore 50 % à 75 % (les fichiers audio, vidéo et image déjà compressés sont automatiquement passés, sans gaspillage de cycles de calcul).

- Base relationnelle : réduction drastique des coûts par rapport à trois réplicas PostgreSQL traditionnels

  Le PostgreSQL haute disponibilité classique adopte généralement un déploiement à un maître et deux répliqués (trois exemplaires), où les données des tables, les index et les journaux WAL sont tous stockés en trois copies complètes.

  Par ailleurs, PostgreSQL ne déclenche par défaut la compression par valeur (TOAST, utilisant `pglz` ou `lz4`) que pour les champs dépassant 2 Ko ; dans les tables métier courantes, la majorité des lignes courtes, des textes brefs et des pages d'index restent essentiellement non compressés.

  AnyDB applique une compression par niveaux aux tables et index au niveau du bloc de données (LZ4 pour le niveau chaud, `mzstd` au ratio supérieur avec support de dictionnaire partagé pour les niveaux tiède et froid), puis écrit le résultat avec un codage par suppression (×1,5 ou ×1,25) ; le compaction en arrière-plan n'a lieu qu'une seule fois.

  En combinant les gains de compression et du codage par suppression : même pour une charge de travail dominée par de longs textes (là où PostgreSQL a déjà déclenché la compression TOAST), l'occupation disque totale représente généralement un tiers à un cinquième de celle des trois réplicas classiques ; pour des charges dominées par de petites lignes et de nombreux index, elle peut descendre jusqu'à un cinquième, voire un dixième.

### Dépassement de la limite d'une base unique et mise à l'échelle horizontale progressive

- Démarrage extrêmement léger, sans migration en cas de pic de volume :

  À sa base, AnyDB repose naturellement sur un stockage sharded distribué.

  Les micro-bases créées à la volée s'étendent automatiquement au-delà des shards et des nœuds en cas de pic de trafic, en ligne et sans interruption de service.

- Couchée de calcul sans état :

  Toutes les données persistantes résident dans la couche de stockage d'objets ; les nœuds de calcul ne conservent localement que des caches d'accélération jetables à tout moment.

  Les nœuds de calcul peuvent être ajoutés ou retirés à tout moment selon le trafic. En cas de panne, à l'expiration du bail (15 s par défaut, configurable), les autres nœuds prennent automatiquement le relais ; aucune transaction validée n'est perdue.

- Extension à chaud prise en charge :

  Les nœuds et pools de stockage prennent en charge l'extension en ligne : les opérations de lecture et d'écriture se poursuivent normalement et les données existantes restent en place.

  Par exemple, si vous avez démarré avec 3 machines dans un pool `2+1`, vous pouvez, au fil de la croissance des données et de l'ajout de nouvelles machines, monter directement un nouveau pool au ratio plus économe en espace `8+2` ; il suffit d'augmenter le poids du nouveau pool pour que les données fraîches y affluent automatiquement.

  Pour désactiver un pool ancien, il suffit de ramener sa pondération à 0 : il passe en état `Draining` et cesse de recevoir de nouvelles écritures. Les données existantes restent lisibles tant qu'au moins `K` répliques du shard subsistent. La migration automatique des données entre pools n'est pas encore disponible côté serveur.

- Découplage entre la fusion en arrière-plan et les requêtes en ligne :

  La fusion de données et la collecte des orphelins, opération intensives en disque, peuvent être déportées sur des machines dédiées à bas coût fonctionnant de manière asynchrone, sans empiéter sur la puissance de calcul ni la bande passante disque des requêtes en ligne, garantissant des latences stables sous forte concurrence.

### Runtime sous-jacent propriétaire et mise en veille des connexions

- Runtime asynchrone et bibliothèque réseau propriétaires :

  La couche infrastructurelle repose sur [hio](https://atomgit.com/anydb/hio), développé en interne, couvrant en totalité la planification asynchrone, l'E/S de fichiers ainsi que les piles réseau TCP, UDP, TLS, HTTP et QUIC ; sous Linux, `io_uring` est activé par défaut avec repli automatique sur `epoll`.

  L'architecture est monofilaire par cœur : chaque thread de travail est greffé un-à-un sur un cœur CPU, et chaque cœur dispose de sa propre boucle d'événements et de son propre pool mémoire, ce qui supprime toute contention de verrous inter-cœurs et tout basculement de contexte sur les chemins critiques.

  Dans une comparaison menée sur 11 machines physiques multiplateformes et 103 scénarios de référence, les performances sont supérieures en moyenne de ×1,4 par rapport aux principaux temps d'exécution asynchrones Rust.

- Un très grand nombre de connexions inactives n'occupent quasiment aucune mémoire :

  Sous Linux, 20 000 connexions TCP en veille n'occupent que 311,2 Ko de mémoire tas en pratique, soit 15 octets par connexion.

  Lorsqu'une connexion est inactive, le système libère les caches de lecture/écriture et le contexte d'exécution, ne conservant qu'un marqueur minimal pour continuer à écouter le port.

  Pour les connexions silencieuses depuis longtemps, l'état de session est consolidé et regroupé ; la mémoire physique dégagée est périodiquement fragmentée puis restituée au système d'exploitation.

  Dès qu'un client émet une nouvelle requête, le système se réveille instantanément et restaure le contexte, sans que l'application n'en ressente aucun effet.

## Prise en main rapide

Déployez une instance monoposte avec volume persistant en une seule commande Docker (remplacez le mot de passe par le vôtre) :

```sh
docker run -d \
  --name anydb \
  -e ANYDB_POSTGRESQL_PASSWORD=change-me-now \
  -p 127.0.0.1:5432:5432 \
  -p 127.0.0.1:6379:6379 \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9187:9187 \
  -v anydb_data:/var/lib/anydb \
  anydb/anydb:latest
```

Les ports locaux mappés servent aux usages suivants :

- `127.0.0.1:5432` : point d'entrée du protocole PostgreSQL, compatible avec `psql` et les pilotes standards ; l'utilisateur et la base par défaut sont tous deux `anydb`.
- `127.0.0.1:6379` : point d'entrée du protocole Valkey (compatible avec les clients Redis), authentification par numéro de ressource et jeton du locataire.
- `127.0.0.1:9000` : passerelle HTTP de stockage d'objets compatible S3, avec vérification de la signature SigV4 activée par défaut.
- `127.0.0.1:9187` : point d'entrée de la gestion opérationnelle et de la surveillance, offrant les sondes `/livez` et `/healthz`, les métriques `/metrics` ainsi que des interfaces de gestion.

Pour aller plus loin sur le développement en local, les vérifications d'intégrité et l'orchestration Compose, consultez [Environnement de développement](./deploy/dev.md) ; pour l'installation binaire sur serveur nu en production et les clusters haute disponibilité, consultez [Clusters en production](./deploy/cluster.md).

`ANYDB_POSTGRESQL_PASSWORD` ne sert qu'à définir le mot de passe PostgreSQL par défaut. Les clés d'accès S3 s'obtiennent via [Initialisation et gestion des identifiants](./deploy/init.md) ; les ressources et jetons Valkey se provisionnent dans PostgreSQL conformément à [Provisionnement et autorisation Valkey](./valkey/provision.md).

## Navigation du document

- [Vue d'ensemble de l'architecture](./arch/overview.md) : positionnement en couches de la pile complète, gouvernance multi-locataires et mécanismes d'intégration inter-couches au sein du même processus.
- [Couche de stockage d'objets](./arch/storage.md) : compatibilité avec le protocole S3, codes d'effacement, compression hiérarchisée, extension à chaud, routage par consensus et écriture directe sur disque nu.
- [Couche de base de données relationnelle](./arch/db.md) : compatibilité avec PostgreSQL, moteur clé-valeur pour le stockage orienté objet, cache à deux niveaux, calcul sans état et transactions distribuées.
- [Temps d'exécution des fonctions et services d'extension](./arch/runtime.md) : temps d'exécution des fonctions `workerd` intégré, tâches planifiées distribuées, messagerie, certificats et résolution de noms de domaine.
- [Environnement de développement](./deploy/dev.md) : démarrage rapide en nœud unique avec Docker, vérification de la persistance, gestion multi-organisation et orchestration Compose.
- [Cluster de production](./deploy/cluster.md) : paquets d'installation binaires pour Linux et déploiement avec systemd, haute disponibilité sur trois nœuds et cluster à stockage et calcul séparés.
- [Initialisation et gestion des identifiants](./deploy/init.md) : mot de passe pour machine unique, initialisation de tous les moteurs (PostgreSQL et clés S3) et restauration de l'administrateur racine.
- [Répartition des rôles du plan de contrôle et jetons](./deploy/control.md) : répartition des rôles entre la base de données et l'interface HTTP, authentification native des rôles et modèle unifié de jetons.
- [Activation et autorisations PostgreSQL](./pg/provision.md) : gestion multi-organisation et multi-base de données, autorisation des rôles et extensions intégrées.
- [Activation et autorisation de Valkey](./valkey/provision.md), incluant [Connexion et opérations de lecture/écriture](./valkey/usage.md), [Exécution de scripts Lua](./valkey/lua.md), [Répliques en lecture seule](./valkey/replica.md) et [Requête sur l'utilisation](./valkey/metering.md).
- [Provisionnement et déploiement du stockage d'objets](./storage/provision.md) : pools de stockage, clés d'accès, connexion des clients, extension en ligne et [reprise après sinistre](./storage/recovery.md).
- [Activation et déploiement du temps d'exécution des fonctions](./fn/provision.md) : publication de fonctions, appels de déclencheurs et liaison intra-processus.
- [Référence des fichiers de configuration](./deploy/config.md) : description complète du fichier `node.nt`, des fichiers `.nt` pour chaque rôle optionnel et des variables d'environnement.
- [Résolution de noms de domaine](./dns/provision.md) : zones et enregistrements faisant autorité, enregistrements générés dynamiquement pour la messagerie.
- [Automatisation des certificats](./cert/provision.md) : émission et renouvellement automatiques via ACME, rechargement à chaud et diffusion sur plusieurs terminaux.
- [Service de messagerie](./mail/provision.md) : activation du domaine de messagerie, DKIM, routage et redirection, comptes d'envoi.

## Compilation à partir des sources

Si vous souhaitez réduire la taille des binaires en fonction des rôles ou participer au développement du noyau, clonez directement le dépôt open source `anydb` pour le construire (installez au préalable la chaîne d'outils Rust et [Bun](https://bun.sh)) :

```sh
git clone https://atomgit.com/anydb/anydb.git
cd anydb

# Récupérer une version verrouillée de workerd autonome (nécessaire pour résoudre les dépendances de l'espace de travail applicatif)
./sync.js

# Construire le serveur (anydbd) et l'outil en ligne de commande (anydb)
cargo build --manifest-path app/Cargo.toml --release -p anydb_srv -p anydb_cli
```

La compilation par défaut intègre PostgreSQL, Valkey, S3, le stockage d'objets, le clé-valeur distribué, le consensus, les tâches planifiées, la résolution de noms de domaine et les capacités e-mail, avec pour unique dépendance la chaîne d'outils Rust. Pour inclure le temps d'exécution de fonctions sans serveur (`workerd`), installez Bazel puis activez la fonctionnalité `worker_workerd`.

Exemples de compilation indépendante combinant les rôles :

```sh
# Compilation uniquement de la couche de stockage (objets, clé-valeur, consensus et compactage)
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-storage -p anydb_srv

# Compilation uniquement de la passerelle PostgreSQL et S3
cargo build --manifest-path app/Cargo.toml --release --no-default-features --features role-sql, role-s3, builtin_all -p anydb_srv
```

Pour participer au développement et exécuter la suite de tests, exécutez `./init.sh` pour installer les scripts de développement partagés, puis `./test.sh` ; avant la construction, vous pouvez également utiliser `./sync.js --dry-run` pour vérifier préalablement le répertoire de l'espace de travail. Pour plus d'informations sur la validation de l'espace de travail, les tests par module et la construction hors ligne, consultez [Construction et tests en dépôt unique](https://atomgit.com/anydb/anydb/blob/main/BUILD.md).

## Dépôts associés et lectures complémentaires

- [Image officielle Docker Hub](https://hub.docker.com/r/anydb/anydb) : images préconstruites pour les architectures Linux AMD64 et ARM64.
- [Orchestration de conteneurs et environnement de développement en un clic](https://github.com/anydb-run/docker) : orchestration de développement sur machine unique et à deux bases de données, environnement de référence PostgreSQL natif et console web.
- [Suite de tests de compatibilité](https://atomgit.com/anydb/compat) : vérification de la compatibilité avec de véritables pilotes et des applications open source.
- [Espace de travail d'évaluation des performances](https://atomgit.com/anydb/bench) : tests de référence YCSB, TPC-H et charges mixtes sur stockage objet.
