# Construction et publication publique des images conteneur AnyDB

Fournit des définitions d'images conteneur multi-architectures pour AnyDB, des configurations de services de base ainsi que des outils de compilation et de déploiement automatisés.

L'image est encapsulée à partir d'une base d'exécution dynamique minimaliste, réduisant sa taille tout en conservant la capacité de charger dynamiquement des modules d'extension externes. Elle est prête à l'emploi pour se connecter à des clusters de stockage clé-valeur distribués et fournir des services compatibles avec les protocoles existants.

## Description du répertoire

- `.dockerignore` : liste blanche du contexte de construction, n'autorisant que les produits de compilation croisée et le répertoire de configuration par défaut.
- `Dockerfile` : définition d'une image légère pour le temps d'exécution, destinée à l'emballage de produits multi-architectures
- `Dockerfile.source` : définition de construction multi-étapes indépendante pour le code source, sans environnement de compilation croisée
- `dist.js` : script basé sur Bun pour la compilation multi-architectures, le déploiement sur un registre public et la synchronisation de la page de présentation.
- `conf/anydb.nt` : modèle de configuration serveur par défaut inclus dans l'image.

## Démarrage rapide d'un cluster de conteneurs

L'environnement de développement local, les orchestrations de démonstration ainsi que l'environnement de développement complet avec console d'administration ont été séparés dans un sous-dépôt indépendant. Veuillez cloner directement ce dépôt de déploiement pour le lancer :

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Démarrer un cluster de démonstration léger (montage automatique de ./data/pd et ./data/tikv)
mkdir -p data/pd data/tikv
docker compose up -d

# Ou utiliser le script de développement et de débogage en un clic pour lancer l'environnement local complet avec console intégrée
cd dev && ./up.js
```

En cas d'impossibilité d'accéder à GitHub, vous pouvez utiliser l'adresse AtomGit pour le clonage : `https://atomgit.com/anydb/docker.git`. Pour plus d'informations sur les répertoires et les options, consultez le [dépôt de déploiement conteneur](https://github.com/anydb-run/docker).

## Sélection d'image et stratégie de construction

- La base d'exécution utilise la variante non privilégiée de [gcr.io/distroless/cc-debian13](https://github.com/GoogleContainerTools/distroless), ne conservant que les bibliothèques dynamiques et les certificats minimaux nécessaires à l'exécution, tout en éliminant l'interpréteur de commandes et le gestionnaire de paquets, mais en préservant la capacité de charger dynamiquement des extensions externes.
- Pendant la compilation, l'optimisation complète en temps de liaison, l'unité de compilation unique, la stratégie d'arrêt immédiat en cas d'exception et la suppression des symboles sont activées. Après avoir produit des exécutables pour deux architectures par compilation croisée sur la machine hôte, ceux-ci sont directement intégrés à l'image de base.
- Concernant la base d'instructions du processeur, les plateformes de bureau et serveur doivent prendre en charge les jeux d'instructions AVX2 et AES, tandis que les plateformes embarquées et serveurs à haute densité doivent prendre en charge les instructions de chiffrement étendues et vectorielles.

## Compilation et publication sur le réseau public

### Exigences environnementales

- Le temps d'exécution Bun nécessaire pour exécuter le script de publication
- La chaîne d'outils configurée avec une version spécifiée du compilateur Rust de nuit et les composants sources de la bibliothèque standard
- Zig et le constructeur d'emballage pour la compilation croisée multi-architectures
- Un environnement de moteur de conteneur dont l'authentification auprès du dépôt d'images public cible a déjà été effectuée

### Processus de publication en une seule étape

Une fois dans le répertoire de packaging de l'image, vous pouvez exécuter selon vos besoins des prévisualisations, des déploiements publics officiels, des mises à jour de la seule page de présentation ou des vérifications locales pour une architecture unique :

```bash
cd anydb/docker/anydb

# Prévisualiser le contexte détecté, le nom du dépôt, le numéro de version et la séquence de commandes à exécuter
./dist.js --dry-run

# Compiler des produits pour deux architectures, créer une image avec manifeste mixte, la déployer sur le registre public et synchroniser la page de présentation en anglais
./dist.js

# Synchroniser uniquement la page de présentation en anglais du dépôt sur Docker Hub, sans déclencher la compilation ni le déploiement de l'image
./dist.js --readme-only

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
- `--readme` : spécifie explicitement le chemin du document à utiliser pour mettre à jour la page de présentation du dépôt Docker Hub (par défaut, le document racine du dépôt de déploiement est privilégié ; en cas de dépassement de la limite, il revient au document source intégré en anglais uniquement).
- `--readme-only` : synchronise uniquement la mise à jour de la page de présentation du dépôt Docker Hub, en sautant la compilation et le déploiement de l'image.
- `--no-readme` : saute la synchronisation de la page de présentation du dépôt Docker Hub après le déploiement de l'image.
- `--dry-run` : afficher uniquement les résultats de l'analyse et le plan des commandes, sans déclencher de compilation réelle ni de publication d'image

### Construction multi-étapes indépendante à partir du code source

Dans un environnement d'intégration continue sans compilateur croisé préinstallé, vous pouvez exécuter le fichier de description standard multi-étapes à la racine de l'espace de travail du code principal pour effectuer le packaging et le déploiement :

```bash
cd anydb
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f docker/anydb/Dockerfile.source \
  -t anydb/anydb:latest \
  --push .
```
