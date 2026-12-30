# Référence de fichier de configuration

AnyDB utilise une configuration de type répertoire au format [NestedText](https://nestedtext.org/) (`.nt`) ; tous les champs sont vérifiés en mode strict au démarrage, et toute faute de frappe ou champ inconnu entraîne un refus immédiat de démarrage.

La priorité de résolution du répertoire de configuration est : option de ligne de commande `--conf-dir` > variable d'environnement `ANYDB_CONF_DIR` > chemin par défaut `/etc/anydb`.

Le fichier `node.nt` est obligatoire dans le répertoire ; les autres fichiers `.nt` peuvent être ajoutés à la demande pour activer le rôle correspondant, ou désactivés en écrivant explicitement `enabled: false` dans le fichier.

## Obligatoire : node.nt

`node.nt` définit l'identité du nœud, les adresses d'écoute, le nombre de cœurs, la sécurité des transports, la topologie du consensus et les paramètres d'exécution partagés.

```nt
node_id: 1
worker_core_cnt: 4
keyspace_prefix: anydb
data_dir: /var/lib/anydb
admin_listen: 127.0.0.1:9187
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

Champs courants de niveau supérieur :

- `node_id` : identifiant unique du nœud au sein du cluster ; `anydbd` exige un entier non négatif, tandis que `anydb-compactd` accepte également un texte non vide.
- `worker_core_cnt` : nombre de cœurs de travail.
- `pin_cpu_li` : facultatif, liste des cœurs CPU à associer, séparés par des virgules (ex. `"1,2,3,4"`).
- `data_dir` : répertoire local de persistance des données et métadonnées.
- `keyspace_prefix` : préfixe d'isolation de l'espace de clés logique partagé par tous les moteurs.
- `admin_listen` : adresse d'écoute HTTP pour l'administration et les sondes, fournissant `/livez`, `/healthz`, `/metrics` et les interfaces d'administration ; en production, il est conseillé de lier à une adresse interne ou locale.
- `admin_uds` : chemin du socket Unix local d'administration (utilisé pour les commandes d'initialisation et de récupération).
- `node_key` : chemin du fichier de clé de signature HMAC du nœud.
- `uds_dir` : répertoire des sockets Unix du protocole local.
- `peer_listen` : adresse d'écoute principale QUIC inter-nœuds.
- `peer_listen_li` : facultatif, liste des adresses d'écoute inter-nœuds supplémentaires (ne doit être ni vide ni comporter de doublons).
- `advertise_endpoint_li` : liste des points de terminaison multi-plans déclarés par le nœud (chaque élément supporte `addr`, le facultatif `net_class` valant `private` ou `public`, le facultatif `planes` valant `control` / `data` / `bulk` / `all`, le facultatif `nic_group`, le facultatif `weight` par défaut `100`) ; `endpoint_li` est un alias de l'ancienne version, les deux ne doivent pas être en conflit.
- `peer_endpoint_li` : chaîne d'adresses de pairs du cluster, séparées par des virgules.
- `shutdown_grace_ms` : fenêtre d'attente de vidange pour un arrêt propre (en millisecondes).
- `kv_enabled` : contrôle explicite de l'activation du rôle KV lorsque `--roles` n'est pas transmis.
- `consensus_enabled` : contrôle explicite de l'activation du rôle consensus lorsque `--roles` n'est pas transmis.
- `kv_peer_li` : liste des adresses de pairs KV utilisées pour le routage inter-nœuds.
- `obj_peer_li` : liste des adresses de pairs de stockage d'objets utilisées pour le routage inter-nœuds.

Champs de sécurité des transports `tls` (héritables et surchargeables au besoin par chaque module de protocole) :

- `tls.mode` : niveau TLS, valant `disabled`, `allow` ou `require` ; `tls_mode` au niveau supérieur est un alias, les deux ne doivent pas être en conflit.
- `tls.cert` : chemin du fichier de chaîne de certificats PEM ; `tls_cert` au niveau supérieur est un alias.
- `tls.key` : chemin du fichier de clé privée PEM ; `tls_key` au niveau supérieur est un alias.
- `tls.peer_ca_cert` : chemin du fichier CA pour la validation de la chaîne de certificats, utilisé pour le TLS bidirectionnel QUIC inter-nœuds.
- `tls.peer_cert` : chemin du fichier de chaîne de certificats utilisé pour la communication inter-nœuds.
- `tls.peer_key` : chemin du fichier de clé privée utilisé pour la communication inter-nœuds.
- Les trois champs `peer_*` ci-dessus doivent être configurés simultanément ou omis simultanément ; il est interdit de n'en configurer que certains ou de les laisser vides ; lorsqu'un point de terminaison annoncé est accessible depuis Internet public et que la vérification est activée, les trois champs sont obligatoires.

Sous-champ du consensus et du partitionnement `consensus` :

- `cluster_id` : identifiant de cluster non nul, unique à l'échelle globale.
- `seed_li` : liste des adresses des nœuds seed utilisés lors du démarrage ou de l'adhésion au cluster.
- `witness_li` : liste des adresses des nœuds témoins (`node_id@ip:port` ou `ip:port`).
- `consensus_peer_li` : liste des membres du consensus (`node_id@ip:port`).
- `learner` : indique si le nœud démarre en tant qu'apprenant non votant.
- `lease_ttl_ms` : durée de validité du bail du nœud principal (en millisecondes).
- `heartbeat_ms` : intervalle de battement de cœur du consensus (en millisecondes).
- `election_timeout_ms` : délai d'expiration de l'élection (en millisecondes).
- `shard_count` : nombre de shards lors de l'initialisation par bootstrap.
- `init_shard_li` : liste des numéros de shards explicitement hébergés au démarrage.

Sous-segments d'exécution facultatifs supplémentaires :

- `storage` : contient `data_dir` et `peer_endpoint_li` séparés par des virgules.
- `autoid` : réglages du cache des identifiants auto-incrémentés, contenant `max_entry`, `min_step`, `max_step`, `max_step_i32`, `ttl_ms`.
- `usage` : persistance des mesures et politique de rétention, contenant `flush_interval_ms`, `hourly_retention_day`, `daily_retention_month`.

## Stockage d'objets : obj.nt

Définit les chemins NVMe physiques locaux, les pools de stockage à code correcteur initiaux et les adresses des nœuds d'objets distants.

```nt
enabled: true
pool_li:
  - name: default
    ec: 2+1
    stripe_byte: 65536
    weight: 100
    tier: standard
obj_peer_li:
  - 10.0.0.1:9200
  - 10.0.0.2:9200
  - 10.0.0.3:9200
```

Description des champs :

- `enabled` : indique si le rôle de stockage d'objets est activé ; par défaut `true` lorsque le fichier existe.
- `nvme_li` : liste des répertoires NVMe physiques locaux ou des périphériques de bloc nus ; chaque élément contient `path` (obligatoire) ainsi que les facultatifs `io_budget_cost`, `ec_k`, `ec_m` (`ec_k` et `ec_m` doivent être fournis en paire ou omis simultanément ; en leur absence, les paramètres géométriques du premier pool de stockage sont hérités).
- `pool_li` : liste des pools de stockage initiaux ; le nom du pool ne peut être ni vide ni dupliqué, chaque élément contient :
  - `name` : nom du pool de stockage.
  - `ec` : ratio de code correcteur `K+M` (`K >= 1`, écriture directe sur un nœud unique valant `1+0`) ; par défaut, `K + M <= 32`.
  - `allow_wide_ec` : indique si un ratio de code correcteur large dépassant 32 shards est autorisé (max. `K + M <= 255`).
  - `stripe_byte` : Nombre d'octets par unité de bande, doit être supérieur à `0`, valeur par défaut `65536`.
  - `weight` : Poids de planification d'écriture, doit être supérieur à `0`, valeur par défaut `100`.
  - `tier` : Étiquette de hiérarchisation du stockage, ne peut pas être vide, valeur par défaut `standard`.
- `obj_peer_li` : Liste d'adresses de nœuds de stockage d'objets distants supplémentaires.

## Protocole PostgreSQL : pg.nt

Active l'écoute du protocole fil PostgreSQL.

```nt
enabled: true
plain_listen: 0.0.0.0:5432
```

Description des champs :

- `enabled` : Indique si la passerelle PostgreSQL est activée, valeur par défaut `true` lorsque le fichier existe.
- `plain_listen` : Adresse d'écoute TCP en clair.
- `tls_listen` : Adresse d'écoute TLS indépendante ; une fois configurée, requiert un mode TLS valide de `allow` ou `require` ainsi que la présence de `cert` et `key`.
- `uds_dir` : Annule le répertoire de sockets Unix défini dans `node.nt`.
- `tls` : Section de remplacement TLS indépendante, hérite de la configuration TLS par défaut de `node.nt`.
- `default_org_timeout` : Limite de délai d'expiration des énoncés par défaut (millisecondes).

## Passerelle de stockage d'objets S3 : s3.nt

Active la passerelle HTTP de stockage d'objets compatible S3.

```nt
enabled: true
listen: 0.0.0.0:9000
```

Description des champs :

- `enabled` : Indique si la passerelle S3 est activée, valeur par défaut `true` lorsque le fichier existe.
- `listen` : Adresse d'écoute HTTP S3 (alias de `plain_listen`, les deux ne peuvent pas être contradictoires s'ils sont tous deux configurés).
- `plain_listen` : Adresse d'écoute en clair explicite.
- `virtual_host_domain_li` : Liste de domaines en mode hôte virtuel, la passerelle intégrée actuelle prend en charge au maximum 1 domaine non vide.

Les champs suivants ont été définis dans le schéma de configuration, mais ne sont pas encore pris en charge par la passerelle S3 intégrée actuelle ; des valeurs non vides saisies seront refusées au démarrage : `tls_listen`, `tls`, `region`, `inline_max_byte`, `pack_volume_byte`, `storage_class_li` (éléments enfants incluant `name`, `pool`, `ec`, `allow_wide_ec`).

## Compaction en arrière-plan : compact.nt

Active le rôle sans état de fusion LSM en arrière-plan et de récupération des fichiers orphelins.

```nt
enabled: true
work_dir: /var/lib/anydb/compact
poll_ms: 1000
heartbeat_ms: 2000
lease_timeout_ms: 10000
gc_grace_ms: 60000
max_job_cnt: 4
bottommost_level: 6
```

Description des champs :

- `enabled` : Indique si le rôle de compaction est activé, valeur par défaut `true` lorsque le fichier existe.
- `work_dir` : Facultatif, répertoire temporaire local pour le tri de la sous-compaction (ne peut pas être vide s'il est rempli).
- `poll_ms` : Intervalle de pollage des tâches (millisecondes), doit être supérieur à `0`, valeur par défaut `1000`.
- `heartbeat_ms` : Intervalle de battement de cœur de location (millisecondes), doit être supérieur à `0`, valeur par défaut `2000`.
- `lease_timeout_ms` : Délai d'expiration de location (millisecondes), doit être strictement supérieur à `heartbeat_ms`, valeur par défaut `10000`.
- `gc_grace_ms` : Délai de grâce pour la récupération sécurisée des SST expirés (millisecondes), doit être supérieur à `0`, valeur par défaut `60000`.
- `max_job_cnt` : Nombre maximal de tâches de compaction concurrentes par cycle, doit être supérieur à `0`, valeur par défaut `4`.
- `bottommost_level` : Niveau LSM le plus bas comme cible de compaction, doit être supérieur à `0`, valeur par défaut `6`.

## Runtime de fonctions serverless : worker.nt

Configure les garde-fous de ressources pour les instances isolées de fonctions serverless.

```nt
enabled: true
max_workers: 8
mem_limit_mb: 64
timeout_ms: 30000
```

Description des champs :

- `enabled` : Indique si le runtime de fonctions est activé, valeur par défaut `true` lorsque le fichier existe.
- `max_workers` : Nombre maximal d'instances concurrentes par cœur, doit être supérieur à `0`, valeur par défaut `8`.
- `mem_limit_mb` : Plafond mémoire par instance (MiB), doit être supérieur à `0`, valeur par défaut `64`.
- `timeout_ms` : Limite de délai d'expiration par exécution (millisecondes), doit être supérieur à `0`, valeur par défaut `30000`.

## Tâches planifiées : cron.nt

Configure les paramètres de la boucle de planification des tâches planifiées distribuées.

```nt
enabled: true
tick_ms: 1000
max_concurrent: 16
```

Description des champs :

- `enabled` : Indique si le planificateur est activé, valeur par défaut `true` lorsque le fichier existe.
- `tick_ms` : Pas de vérification de la boucle de planification (millisecondes), doit être supérieur à `0`, valeur par défaut `1000`.
- `max_concurrent` : Nombre maximal de tâches déclenchées en parallèle par instance, doit être supérieur à `0`, valeur par défaut `16`.

## Résolution de noms d'autorité : dns.nt

Active le service intégré de résolution de noms d'autorité UDP/TCP.

```nt
enabled: true
listen_addr: 0.0.0.0
listen_port: 53
```

Description des champs :

- `enabled` : Indique si le service de résolution de noms est activé, valeur par défaut `true` lorsque le fichier existe.
- `listen_addr` : Adresse IP d'écoute.
- `listen_port` : Port d'écoute.
- `max_udp_payload` : Taille maximale de la charge utile de réponse UDP (octets).
- `rrl_per_sec` : Limitation du débit de réponses (par seconde).
- `cache_max_byte` : Plafond mémoire du cache (octets).
- `soa_mname` : Nom du serveur de noms maître SOA.
- `soa_rname` : Nom de domaine de l'adresse e-mail de l'administrateur SOA.
- `soa_serial` : Numéro de série SOA.
- `soa_refresh` : Intervalle de rafraîchissement SOA (secondes).
- `soa_retry` : Intervalle de nouvelle tentative SOA (secondes).
- `soa_expire` : Délai d'expiration SOA (secondes).
- `soa_minimum` : Durée de vie minimale de la cache négative SOA (secondes).
- `root_base` : Préfixe de référence du domaine racine.

## Service de messagerie : mail.nt

Active la réception en amont, l'expédition en aval et l'interface HTTP de transfert.

```nt
enabled: true
hostname: mail.example.com
port_li:
  - 25
  - 587
```

Description des champs :

- `enabled` : Indique si le service de messagerie est activé, valeur par défaut `true` lorsque le fichier existe.
- `hostname` : Nom d'hôte de messagerie déclaré vers l'extérieur.
- `port_li` : Ports d'écoute, prend en charge une chaîne unique ou une liste de chaînes (alias `ports`), chaque élément doit être un numéro de port valide.
- `max_msg_byte` : Taille maximale d'un message (octets).
- `auth_cache_ttl_ms` : Durée de vie du cache d'authentification (millisecondes).
- `auth_cache_max_byte` : Plafond du cache d'authentification (octets).
- `outbound_concurrency` : Nombre maximal de livraisons sortantes concurrentes.
- `tls_cert_path` : Chemin du certificat TLS du service de messagerie.
- `tls_key_path` : Chemin de la clé privée TLS du service de messagerie.
- `tls_enabled` : Indique si TLS est activé (chaîne booléenne).
- `mem_budget_byte` : Plafond de budget mémoire (octets).
- `max_received_hops` : Nombre maximal de sauts `Received`.
- `strict_dmarc_temp_err` : Indique si les erreurs temporaires DMARC sont gérées en mode strict (chaîne booléenne).
- `fbl_local_parts` : Liste des adresses locales de la boucle de retour (accepte une chaîne simple ou une liste de chaînes).
- `trusted_fbl_domains` : Liste des domaines de boucle de retour de confiance (accepte une chaîne simple ou une liste de chaînes).
- `bucket_resource_id` : Numéro de ressource du bucket associé.
- `forward_http_listen` : Adresse d'écoute du service de transfert HTTP (doit être une adresse socket valide).
- `forward_http_trust_proxy` : Indique si le transfert HTTP fait confiance aux en-têtes du proxy inverse (chaîne booléenne).
- `public_base_url` : URL racine d'accès public (doit commencer par `http://` ou `https://`).

## Variables d'environnement courantes

- `ANYDB_CONF_DIR` : Chemin du répertoire de configuration ; pris en compte en l'absence de l'option `--conf-dir` en ligne de commande ; par défaut, lit `/etc/anydb` si non définie.
- `ANYDB_POSTGRESQL_PASSWORD` : Définit le mot de passe du superutilisateur PostgreSQL par défaut.
- L'interface HTTP d'administration ne lit plus la variable d'environnement de jeton statique ; utilisez le jeton `adb1` émis par `anydb init` ou `anydb recover-root`, transmis via `Authorization: Bearer adb1.<tenant_id>.<key_id>.<secret>`.
