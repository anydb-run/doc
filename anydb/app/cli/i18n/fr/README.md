# anydb_cli

`anydb` est l'entrée de ligne de commande unifiée d'anydb : il s'agit à la fois d'un client interactif en Rust pur pour PostgreSQL v3 et d'un outil d'administration complète couvrant les organisations, bases de données, rôles, réplication et facturation. Le binaire est nommé `anydb`, le crate est nommé `anydb_cli`, et la dépendance à `app/embed` est délibérément évitée afin de permettre une construction parallèle avec le moteur embarqué.

La couche protocole réutilise directement le format de trame et la transmission TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), ainsi que l'encodage/décodage des paquets de démarrage, de SCRAM-SHA-256, de `RowDescription` et de `DataRow` dans [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Les commandes de keyspace et de vérification d'état accèdent au PD HTTP API v2, sans nécessiter le démarrage d'un runtime de client TiKV.

## Fonctionnalités

- Dans le runtime `hio` mono-cœur, les connexions, TLS et requêtes PD HTTP sont traitées sur le cœur courant, sans état partagé entre les threads.
- `clap_args` gère l'analyse des arguments en ligne de commande et prend en charge la fourniture automatique de `--version` / `--help` ; chaque sous-commande dispose de sa propre page d'aide.
- `serde_nt` sert à lire les configurations NestedText ; la priorité est fixée comme suit : ligne de commande > variables d'environnement > fichier `.nt` > valeurs par défaut.
- L'authentification prend en charge le texte clair, MD5 et SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` et `--no-tls` permettent de contrôler la sécurité de la transmission ; `--no-tls` a la priorité la plus élevée.
- Les résultats sont systématiquement sortis sous forme de tableau aligné, CSV ou JSON ; en JSON, les entiers, les nombres à virgule flottante et les booléens conservent leur type natif, tandis que toutes les autres valeurs sont sorties sous forme de chaîne.
- Lorsque le serveur renvoie `42501`, le processus se termine avec un code de retour non nul et affiche un message HINT exploitable.

## Compilation et exécution

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Vous pouvez également l'exécuter directement :

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Options globales

| Option | Description |
| --- | --- |
| `--host <HOST>` | Adresse PostgreSQL / anydbd, par défaut `127.0.0.1` |
| `--port <PORT>` | Port, par défaut `5432` |
| `--user <USER>` | rôle de connexion, pouvant être écrit sous la forme `role@org` |
| `--password <PASSWORD>` | mot de passe ; s'il n'est pas fourni, la valeur de `PGPASSWORD` est lue |
| `--database <DATABASE>` | Base de données cible |
| `--org <ORG>` | organisation de la session ; sa priorité est supérieure à celle de l'organisation dans `role@org` |
| `--keyspace-prefix <PREFIX>` | préfixe d'espace de clés API v2, par défaut `anydb` |
| `--pd <PD>` | Adresse HTTP PD, par défaut `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | force la transmission en texte clair et ignore `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv` ; par défaut `table` |
| `--config <PATH>` | Lit un fichier de configuration `.nt` |

Un `--keyspace-prefix` fourni explicitement est transmis à anydbd en tant que paramètre de démarrage `keyspace` et est également utilisé par les sous-commandes `keyspace` / `doctor` pour accéder à l'API v2 de PD.

L'acheminement de la connexion reste identique à celui de `pg/server` :

1. `--org` est transmis via le paramètre de démarrage `org` et `options=-c org=...`.
2. `--user role@org` transmet le nom de rôle composé directement au serveur pour analyse.
3. Le SNI TLS utilise `--host` ; lorsque le certificat couvre la convention `<org>.domain`, le serveur extrait le préfixe org à partir de l'étiquette la plus à gauche.

## Fichiers de configuration

Exemple de configuration NestedText :

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` n'est utilisé comme valeur de repli pour `statement_timeout` que lorsqu'aucun paramètre de délai d'attente n'est spécifié explicitement dans `org create` / `org set-timeout`. Le CLI ne définit aucune limite globale stricte ; la contrainte réellement appliquée est la plus petite valeur non nulle parmi les niveaux organisation, base de données, rôle et session.

## Sous-commandes

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` peut être utilisé de manière répétée. En mode interactif, les instructions se terminent par `;` ; `\q`, `quit` ou `exit` permettent de mettre fin à la session. `RowDescription` et `DataRow` sont analysés directement par la couche protocole ; le mode tableau collecte les lignes pour calculer la largeur des colonnes ; les formats CSV / JSON sont également pris en charge.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` ne s'exécute par défaut que comme opération de chargement ; si le keyspace n'existe pas, vous pouvez ajouter `--auto-create` pour envoyer une requête `POST /pd/api/v2/keyspaces`. Lorsque l'état n'est pas `ENABLED`, `state` renvoie un code de sortie non nul.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` exécute `SET anydb.org` dans la session actuelle, mais ce paramètre n'est pas conservé après la fermeture du processus ; les commandes ultérieures doivent explicitement passer `--org acme`.

Les paramètres de délai d'attente prennent en charge les suffixes `ms`, `s`, `m`, `h` et `d`, et génèrent `CREATE ORG ... WITH (...)` ou `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Lorsque `SET` dépasse le plafond actuel de l'organisation, ou lorsque le plafond interne d'une organisation est défini sur `0`, le serveur renvoie `42501` ; l'CLI affiche cette erreur telle quelle et recommande de réduire la valeur ou de contacter l'`OrgAdmin`. `RESET` fait en sorte que les sous-couches réintègrent le plafond de l'organisation.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Les rôles sont stockés dans `SYS_META_ROLE` (table physique 14) et isolés par organisation ; les rôles portant le même nom ne sont pas visibles dans d'autres organisations. `--conn-limit` et les plafonds de délai d'attente sont également soumis aux plafonds de l'organisation.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` effectue une pagination par ensemble de clés via `ORDER BY <pk>` (c'est-à-dire `WHERE (pk...) > (last_pk...)`), et calcule en flux, ligne par ligne et avec une mémoire O(1), un hachage XOF déterministe de 256 bits (`ihash`). Chaque bloc compare le nombre de lignes et la valeur du hachage ; dès qu'une différence est détectée, il affiche le nombre de lignes vérifiées et renvoie un code de sortie non nul. `--sslmode` / `--no-tls` s'appliquent aux deux extrémités.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Requêtes en lecture seule sur `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` et `pg_billing_usage_daily`. Lorsque le format global est `table`, `export` bascule automatiquement sur le CSV ; utilisez `--format json` pour exporter au format JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Vérifie successivement la version de PD, l'état de l'espace de clés de l'API v2, le nombre de régions, la liste des stores (ainsi que `slow_score` si fourni par PD), puis la connexion en clair sur le port PostgreSQL et la réponse à `SSLRequest`. Si une sonde de PD, de TiKV (nombre de régions ou état des stores) ou de PostgreSQL échoue, si l'espace de clés est absent/désactivé, si un store est hors ligne/tombé, ou si `slow_score` dépasse 1, le programme renvoie un code de sortie non nul ; la sortie de diagnostic complète est néanmoins générée.

## Remarques relatives au TLS

- `disable` : envoie uniquement un `StartupMessage` en clair.
- `allow` : envoie d'abord un `StartupMessage` en clair ; si le serveur refuse (par ex. en renvoyant `28000`), il rétablit la connexion et passe au TLS via `SSLRequest`. Comportement identique à libpq.
- `prefer` : envoie d'abord `SSLRequest` ; si le serveur accepte, il passe au TLS ; en cas de refus ou d'échec de la poignée de main, il retombe sur une connexion en clair.
- `require` : le passage au TLS est obligatoire, mais les certificats ne sont pas vérifiés (sémantique identique à libpq).
- `verify-ca` : vérifie la chaîne de certificats sans vérifier le nom d'hôte ; `verify-full` : vérifie à la fois la chaîne de certificats et le nom d'hôte. Les certificats racines sont d'abord lus depuis `SSL_CERT_FILE` ; s'ils ne sont pas trouvés, les dépôts de certificats système courants sont essayés successivement (Debian, RHEL, Alpine et autres chemins), avant de recourir en dernier recours au répertoire `SSL_CERT_DIR`.

## Limites connues

- `repl slot-status` affiche le LSN brut de `pg_replication_slots` ; mesurer la latence de bout en bout entre `pgoutput` et le `ResolvedTs` de TiKV nécessite une connexion directe au runtime TiKV/CDC, que cette CLI n'établit pas.
- `doctor` signale l'état de PD, de l'espace de clés, le nombre total de régions, l'état de santé des stores (y compris `slow_score` fourni par PD) et la joignabilité du port PG ; la répartition des régions par table et la détection des points chauds nécessitent des interfaces statistiques supplémentaires de PD.

## Tests

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Périmètre de couverture des tests :

- Analyse de `clap_args`, priorité de configuration `serde_nt`, `--sslmode` / `--no-tls` et format cible `role@org`.
- Génération SQL, analyse de durées, formatage JSON/CSV et logique de morcellement par hachage.
- Simulateur léger de réponses PG Wire construit sur l'écouteur `pg/net` : prend en charge l'authentification en clair et SCRAM-SHA-256, `shell -c`, `billing current`, la validation par pass-through des DDL `org create` ainsi que le pass-through du code `42501`.
- Avec `sslmode=allow`, si la connexion en clair est refusée en raison d'une erreur `28000`, une nouvelle connexion est établie et le passage au TLS est effectué ; même en cas d'erreur `hash_page`, la connexion reste réutilisable.
- Simule les points de terminaison PD et PG afin de vérifier que `doctor` renvoie un code de sortie non nul lorsqu'un store est hors ligne ou surchargé, que le compte de régions est absent ou que le TLS requis est refusé.
