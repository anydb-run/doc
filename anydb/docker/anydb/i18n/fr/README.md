# Déploiement conteneurisé et publication d'images AnyDB

Fournit des images conteneurs multi-architectures pour AnyDB, un cluster d'orchestration de démonstration local ainsi que des outils de publication sur le réseau public.

L'image est encapsulée autour d'un temps d'exécution dynamique minimal, alliant compacité et capacité d'extension externe. Elle permet dès le départ de se connecter à un cluster TiKV pour expérimenter les protocoles PostgreSQL, MariaDB et Valkey.

## Description du répertoire

- `.dockerignore` : liste blanche du contexte de construction, n'autorisant que les produits de compilation et le répertoire de configuration par défaut
- `.env` : variables d'environnement pour les étiquettes d'images par défaut et les ports de mappage de la machine hôte utilisés dans l'orchestration de démonstration
- `Dockerfile` : définition d'une image légère pour le temps d'exécution, destinée à l'emballage de produits multi-architectures
- `Dockerfile.source` : définition de construction multi-étapes indépendante pour le code source, sans environnement de compilation croisée
- `dist.js` : script de compilation multi-architectures et de publication vers un dépôt public, basé sur Bun
- `docker-compose.yml` : fichier d'orchestration pour un cluster de démonstration mono-nœud, avec montage explicite d'un répertoire de données persistantes
- `conf/anydb.nt` : modèle de configuration du service principal dans le conteneur, se connectant par défaut à un nœud PD du même réseau
- `conf/pd.toml` : configuration du service PD en version mono-réplique
- `conf/tikv.toml` : configuration de stockage TiKV activant l'interface de deuxième génération et le TTL

## Sélection d'image et stratégie de construction

- La base d'exécution utilise la variante non privilégiée de [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), ne conservant que les bibliothèques dynamiques et certificats minimaux du temps d'exécution, tout en éliminant l'interpréteur de commandes et le gestionnaire de paquets. Cela réduit la taille tout en préservant la capacité de charger dynamiquement des extensions PostgreSQL externes.
- Pendant la compilation, l'optimisation complète en temps de liaison, l'unité de compilation unique, la stratégie d'arrêt immédiat en cas d'exception et la suppression des symboles sont activées. Après avoir produit des exécutables pour deux architectures par compilation croisée sur la machine hôte, ceux-ci sont directement intégrés à l'image de base.
- Concernant la base d'instructions du processeur, les plateformes de bureau et serveur doivent prendre en charge les jeux d'instructions AVX2 et AES, tandis que les plateformes embarquées et serveurs à haute densité doivent prendre en charge les instructions de chiffrement étendues et vectorielles.

## Démarrage du cluster de démonstration

L'orchestration suivante lance simultanément le nœud d'ordonnancement des métadonnées, le nœud de stockage clé-valeur distribué ainsi que le service principal. Le répertoire de données persistantes est directement monté sur le répertoire de travail de la machine hôte, ce qui facilite l'observation des écritures disque et la conservation de l'état après reconstruction des conteneurs.

1. Créer le répertoire de montage persistant sur la machine hôte et démarrer le cluster en arrière-plan :

```bash
cd anydb/docker/anydb
mkdir -p data/pd data/tikv
docker compose up -d
```

2. La relation de mappage entre les volumes de données de la machine hôte et des conteneurs est la suivante :

- `./data/pd` est monté sur `/pd-data` dans le nœud d'ordonnancement, pour sauvegarder de manière persistante la topologie du cluster et l'état d'allocation des horodatages
- `./data/tikv` est monté sur `/tikv-data` dans le nœud de stockage, pour sauvegarder de manière persistante les données clé-valeur sous-jacentes et les journaux

3. Vérifier l'état de santé du cluster et les sondes de détection intégrées :

```bash
# Afficher l'état d'exécution et de santé des conteneurs
docker compose ps

# Exécuter l'outil de diagnostic intégré pour vérifier la connectivité du nœud de métadonnées, du moteur de stockage et de l'écouteur de protocoles
docker compose exec anydb /usr/local/bin/anydb --pd http://pd:2379 --host 127.0.0.1 --port 5432 doctor

# Accéder aux sondes de santé et de vivacité de l'interface d'administration
curl -sf http://127.0.0.1:9187/healthz && echo ""
curl -sf http://127.0.0.1:9187/livez && echo ""
```

4. Se connecter aux ports d'écoute des différents protocoles pour tester les opérations de lecture/écriture :

```bash
# Se connecter au port du protocole PostgreSQL
psql -h 127.0.0.1 -p 5432 -U postgres -c "SELECT version();"

# Se connecter au port du protocole MariaDB
mysql -h 127.0.0.1 -P 3306 -u root -e "SELECT VERSION();"

# Se connecter au port du protocole Valkey
redis-cli -h 127.0.0.1 -p 6379 SET hello world
redis-cli -h 127.0.0.1 -p 6379 GET hello
```

5. Consulter les répertoires persistants, arrêter et réinitialiser les données :

```bash
# Vérifier les fichiers de données persistantes dans le répertoire monté sur la machine hôte
ls -lh data/tikv data/pd

# Arrêter et décharger uniquement les conteneurs, en conservant les données disque de la machine hôte pour une récupération ultérieure
docker compose down

# Nettoyer le répertoire de données local lorsqu'une initialisation complète du cluster est nécessaire
rm -rf data/pd data/tikv
```

Si la machine hôte utilise un contexte de démon nommé de manière indépendante, veuillez ajouter le paramètre `--context` ou exporter la variable d'environnement correspondante avant d'exécuter la commande d'orchestration.

## Compilation et publication sur le réseau public

### Exigences environnementales

- Le temps d'exécution Bun nécessaire pour exécuter le script de publication
- La chaîne d'outils configurée avec une version spécifiée du compilateur Rust de nuit et les composants sources de la bibliothèque standard
- Zig et le constructeur d'emballage pour la compilation croisée multi-architectures
- Un environnement de moteur de conteneur dont l'authentification auprès du dépôt d'images public cible a déjà été effectuée

### Processus de publication en une seule étape

Une fois dans le répertoire du conteneur, vous pouvez exécuter selon vos besoins une prévisualisation, une publication officielle sur le réseau public ou une vérification locale mono-architecture :

```bash
cd anydb/docker/anydb

# Prévisualiser le contexte détecté, le nom du dépôt, le numéro de version et la séquence de commandes à exécuter
./dist.js --dry-run

# Compiler croisé les produits pour deux architectures, créer une image à manifeste mixte et la publier dans le dépôt public
./dist.js

# Construire uniquement localement l'image pour l'architecture actuelle à des fins de vérification, sans la publier sur le réseau public
./dist.js --no-push --platforms linux/arm64
```

Explication des options courantes du script :

- `--image` : remplacer le nom du dépôt d'images cible. Si non fourni, il lit en priorité la variable d'environnement ou le dépôt par défaut du compte actuellement connecté
- `--tag` : ajouter une étiquette d'image spécifiée pour la publication. Par défaut, les étiquettes de version, de version plus résumé de commit et la dernière version par défaut sont publiées simultanément
- `--platforms` : remplacer la liste des plateformes de construction cibles. Par défaut, elle couvre les architectures de processeurs courantes pour ordinateurs personnels et serveurs cloud
- `--glibc` : remplacer le suffixe de version minimale de compatibilité de la bibliothèque de base cible
- `--context` : spécifier explicitement le nom du contexte du moteur de conteneur. Si non fourni, il détecte automatiquement un par un les nœuds actifs
- `--builder` : remplacer le nom de l'instance du constructeur multi-architectures
- `--skip-build` : sauter l'étape de construction du compilateur et réutiliser directement les produits de distribution existants dans le répertoire cible local pour un nouvel emballage
- `--no-push` : désactiver l'action de publication sur le réseau public. Lors d'une construction mono-architecture, l'image est directement chargée dans la bibliothèque d'images locale
- `--dry-run` : afficher uniquement les résultats de l'analyse et le plan des commandes, sans déclencher de compilation réelle ni de publication d'image

### Construction multi-étapes indépendante à partir du code source

Dans un environnement d'intégration continue sans compilateur croisé préinstallé, il est possible d'exécuter le fichier de description multi-étapes standard à la racine de l'espace de travail du code pour effectuer l'emballage et la publication :

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
