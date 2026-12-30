# Cluster en production

Du serveur standalone au cluster en production, sans remplacer l'image ni introduire de composant de coordination externe.

Il suffit de préparer un répertoire de configuration [NestedText](https://nestedtext.org/) pour chaque hôte et de le placer dans `/etc/anydb` pour déployer un cluster hautement disponible symétrique à trois nœuds, ou de le scinder davantage par rôle en architecture séparant le stockage du calcul.

L'environnement de production prend en charge deux modes d'installation : le téléchargement du binaire Linux via GitHub Releases et sa supervision par systemd, ou l'exécution directe de conteneurs avec l'image Docker officielle.

## Installation du binaire (recommandé en production sur machine nue)

L'exemple ci-dessous télécharge l'archive de l'architecture correspondante depuis GitHub Releases et vérifie le résumé SHA-256. Remplacez `VERSION` par le numéro de version cible (par ex. `v0.1.0`) et `ARCH` par `x86_64` ou `aarch64` :

```sh
VERSION="v0.1.0"
ARCH="x86_64"

wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/anydb-linux-${ARCH}.tar.xz"
wget "https://github.com/anydb-run/anydb/releases/download/${VERSION}/SHA256SUMS.txt"
sha256sum -c --ignore-missing SHA256SUMS.txt
tar -xJf "anydb-linux-${ARCH}.tar.xz"
```

L'archive est décompressée dans le sous-répertoire `anydb/` pour éviter de polluer le répertoire de travail courant. La structure interne est la suivante :

- `anydb/anydbd` : programme principal du serveur
- `anydb/anydb` : client en ligne de commande et outils d'exploitation
- `anydb/conf/` : répertoire de configuration par défaut pour un serveur standalone (contenant `node.nt`, `obj.nt`, `pg.nt`, `s3.nt`)
- `anydb/anydb.service` : modèle d'unité de service systemd
- `anydb/LICENSE` : licence open source

Installez le binaire, le répertoire de configuration et l'unité de service systemd dans les chemins système, puis créez le répertoire de données :

```sh
sudo install -m 0755 anydb/anydbd anydb/anydb /usr/local/bin/
sudo mkdir -p /etc/anydb /var/lib/anydb
sudo cp -rn anydb/conf/. /etc/anydb/
sudo install -m 0644 anydb/anydb.service /etc/systemd/system/anydb.service
sudo systemctl daemon-reload
sudo systemctl enable --now anydb
```

En production, configurez `ANYDB_POSTGRESQL_PASSWORD` via `/etc/default/anydb` ou un fichier de substitution systemd (`sudo systemctl edit anydb`), afin d'éviter de coder en dur le mot de passe dans le fichier d'unité ; le jeton d'administration du locataire racine `adb1` doit être obtenu après le premier déploiement via `anydb init`.

Consultez la [référence des fichiers de configuration](./config.md) pour la signification et les valeurs par défaut de chaque champ.

## Planification des ports et du réseau

Outre les ports exposés (`5432`, `9000`, `9187`), la communication QUIC entre nœuds occupe trois ports UDP consécutifs à partir de `peer_listen` (par défaut de `9200` à `9202`).

Avant le déploiement, autorisez ce groupe de ports UDP dans le pare-feu du réseau interne du cluster.

`admin_listen` expose les contrôles de santé, les métriques de supervision et les interfaces de gestion ; en production, liez-le à une adresse interne ou locale pour éviter son exposition directe sur l'internet.

## Scénario 1 : cluster hautement disponible symétrique à trois nœuds

Supposons que trois hôtes du réseau interne soient respectivement `10.0.0.1` (nœud 1), `10.0.0.2` (nœud 2) et `10.0.0.3` (nœud 3), formant ensemble un consensus à trois témoins et un pool d'objets en code correcteur `2+1`, tolérant la panne d'un nœud sans perte de données ni interruption de service.

Créez le répertoire de configuration `./conf` sur le nœud 1 et y inscrivez les quatre fichiers suivants :

`./conf/node.nt`

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 10.0.0.1:9187
peer_listen: 10.0.0.1:9200
consensus:
  cluster_id: 1
  shard_count: 16
  consensus_peer_li:
    - 1@10.0.0.1:9200
    - 2@10.0.0.2:9200
    - 3@10.0.0.3:9200
kv_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/obj.nt`

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

`./conf/pg.nt`

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

`./conf/s3.nt`

```nt
enabled: true
listen: 0.0.0.0:9000
```

Sur les nœuds 2 et 3, utilisez le même répertoire et modifiez uniquement `node_id`, `admin_listen` et `peer_listen` dans `node.nt` : nœud 2 (`2`, `10.0.0.2:9187`, `10.0.0.2:9200`) et nœud 3 (`3`, `10.0.0.3:9187`, `10.0.0.3:9200`).

Démarrez le service sur les trois hôtes de l'une des manières suivantes.

Mode A : démarrage systemd sur machine nue

Copiez la configuration dans `/etc/anydb`, inscrivez le mot de passe de la base de données dans `/etc/default/anydb`, puis démarrez :

```sh
sudo cp ./conf/*.nt /etc/anydb/
sudo tee /etc/default/anydb >/dev/null <<'EOF'
ANYDB_POSTGRESQL_PASSWORD=your-cluster-password
EOF
sudo chmod 600 /etc/default/anydb
sudo systemctl restart anydb
```

Vous pouvez également vérifier la commande de démarrage directement en premier plan :

```sh
anydbd --conf-dir /etc/anydb
```

Mode B : démarrage en conteneur Docker

Sur chacun des trois hôtes, montez les répertoires de configuration et de données locaux, puis démarrez le conteneur en mode réseau hôte :

```sh
mkdir -p ./data
docker run -d \
  --name anydb \
  --restart unless-stopped \
  --network host \
  --user "$(id -u):$(id -g)" \
  -e ANYDB_POSTGRESQL_PASSWORD=your-cluster-password \
  -v "$PWD/conf:/etc/anydb:ro" \
  -v "$PWD/data:/var/lib/anydb" \
  anydb/anydb:latest
```

Une fois les trois nœuds démarrés, vérifiez l'état de disponibilité des nœuds et l'état du consensus des témoins :

Récupérez d'abord les identifiants d'administration à partir du jeton jetable du locataire racine `adb1` dans la réponse du nœud, puis exécutez les requêtes d'interface de gestion ci-dessous.

```sh
curl -i http://10.0.0.1:9187/healthz
curl -H "Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>" http://10.0.0.1:9187/api/v1/witness/status
```

À ce stade, toute écriture de données vers le port `5432` ou `9000` d'un nœud quelconque est automatiquement persistée entre nœuds grâce au routage par fragments et à la couche objet ; côté application, il suffit de placer un équilibreur de charge de niveau 4 classique en amont pour offrir un point d'accès unifié.

## Scénario 2 : cluster séparant le stockage du calcul par rôle

Lorsque le débit de la charge de travail continue d'augmenter, il est possible de déployer séparément le stockage à état et les points d'entrée de calcul sans état, avec une mise à l'échelle indépendante par couche.

- Passerelle de protocole sans état indépendante (par exemple le nœud 4 `10.0.0.4`) :

  Désactivez le stockage local et le consensus dans `node.nt`, conservez uniquement la liste de routage vers le cluster en arrière-plan, et placez uniquement `pg.nt` ou `s3.nt` dans le répertoire de configuration.

  ```nt
  node_id: 4
  worker_core_cnt: 8
  keyspace_prefix: anydb
  admin_listen: 10.0.0.4:9187
  peer_listen: 10.0.0.4:9200
  kv_enabled: false
  consensus_enabled: false
  consensus:
    cluster_id: 1
    seed_li:
      - 10.0.0.1:9200
      - 10.0.0.2:9200
      - 10.0.0.3:9200
  kv_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  obj_peer_li:
    - 10.0.0.1:9200
    - 10.0.0.2:9200
    - 10.0.0.3:9200
  ```

- Nœud de compaction asynchrone indépendant :

  Configurez `compact.nt` sur une machine à faible coût et exécutez `anydbd --roles compact` ou le démon autonome `anydb-compactd`.

  Déplacez la compaction LSM et la réclamation de mémoire hors des nœuds de requête en ligne.

- Renforcement TLS bidirectionnel entre datacenters :

  Lorsque les nœuds communiquent via l'internet, il est impératif de configurer `peer_ca_cert`, `peer_cert` et `peer_key` complets dans la section `tls` de `node.nt` pour activer l'authentification et le chiffrement QUIC bidirectionnels entre nœuds.

- Écriture directe sur NVMe brut sous Linux :

  Les nœuds de stockage en production peuvent déclarer le chemin d'un périphérique à blocs brut dans `nvme_li` de `obj.nt`.

  Pour l'initialisation d'un disque brut vierge, il faut approuver explicitement l'identité du périphérique via `--roles obj --init-raw-cluster <32位十六进制集群标识> --init-raw-device <主设备号:次设备号:字节数>` afin d'éviter une écriture erronée sur le disque système.

## Étapes suivantes

- [Initialisation et gestion des identifiants](./init.md) : réaliser l'initialisation unifiée de l'ensemble du moteur sur les nœuds du cluster via `admin_uds` et `anydb init`.
- [Activation et droits PostgreSQL](../pg/provision.md) : connecter la base de données, gérer les ressources multi-organisations, utiliser les extensions intégrées et consulter les statistiques d'utilisation.
- [Activation et déploiement du stockage objet](../storage/provision.md) : obtenir les clés d'accès et lire/écrire des objets via AWS CLI ou SDK.
- [Mise à l'échelle en ligne et exploitation du stockage objet](../storage/ops.md) : vérifications préalables, extension à chaud, routage pondéré et vidage progressif.
- [Activation et déploiement du runtime de fonctions](../fn/provision.md) : déployer des fonctions, gérer les clés et configurer des déclencheurs.
- [Référence des fichiers de configuration](./config.md) : consulter la documentation complète de tous les fichiers de configuration `.nt` et des variables d'environnement.
- [Vue d'ensemble de l'architecture](../arch/overview.md) : comprendre la conception par couches, la gouvernance multi-locataires et les modalités d'intégration entre les couches (cf. [Couche de stockage d'objets](../arch/storage.md) et [Couche de base de données relationnelle](../arch/db.md)).
