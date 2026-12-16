# anydb_cli

`anydb` est le point d'entrée unifié en ligne de commande pour anydb : il s'agit à la fois d'un client interactif en Rust pur pour PostgreSQL v3 et d'un outil opérationnel complet pour les organisations, les bases de données, les rôles, la réplication et la facturation. Le binaire s'appelle `anydb`, la crate s'appelle `anydb_cli`, et elle évite délibérément de dépendre de `app/embed` afin de pouvoir être compilée en parallèle du moteur embarqué.

La couche de protocole réutilise directement le cadrage et le transport TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), ainsi que les paquets de démarrage, SCRAM-SHA-256, `RowDescription` et l'encodage/décodage de `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Les commandes relatives à l'espace de noms et aux vérifications d'état de santé sont accessibles via l'API HTTP PD v2 et ne nécessitent pas de démarrer le temps d'exécution du client TiKV.

## Fonctionnalités

- Sur un temps d'exécution `hio` monocœur, les connexions, le TLS et les requêtes HTTP PD sont tous gérés sur le cœur courant, sans état partagé entre les threads.
- `clap_args` gère l'analyse de la ligne de commande et prend en charge automatiquement `--version` / `--help` ; chaque sous-commande dispose de sa propre page d'aide dédiée.
- `serde_nt` lit la configuration NestedText ; la priorité est fixée comme suit : ligne de commande > variables d'environnement > `.nt` > valeurs par défaut.
- L'authentification prend en charge le texte clair, MD5 et SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` et `--no-tls` contrôlent la sécurité du transport ; `--no-tls` a la priorité la plus élevée.
- Les résultats sont uniformément affichés sous forme de tableaux alignés, de CSV ou de JSON ; en JSON, les entiers, les nombres à virgule flottante et les booléens conservent leurs types natifs, tandis que toutes les autres valeurs sont émises sous forme de chaînes.
- Lorsque le serveur renvoie `42501`, le processus se termine avec un code non nul et affiche un HINT exploitable.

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
| `--user <USER>` | Rôle de connexion, pouvant être écrit sous la forme `role@org` |
| `--password <PASSWORD>` | Mot de passe ; s'il n'est pas fourni, lit `PGPASSWORD` |
| `--database <DATABASE>` | Base de données cible |
| `--org <ORG>` | Organisation de la session ; prime sur l'organisation contenue dans `role@org` |
| `--keyspace-prefix <PREFIX>` | Préfixe de l'espace de noms de l'API v2, par défaut `anydb` |
| `--pd <PD>` | Adresse HTTP PD, par défaut `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Forcer le texte clair, en ignorant `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv` ; par défaut `table` |
| `--config <PATH>` | Lit un fichier de configuration `.nt` |

Un `--keyspace-prefix` spécifié explicitement est transmis à anydbd en tant que paramètre de démarrage `keyspace` et est simultanément utilisé par les sous-commandes `keyspace` / `doctor` pour accéder à l'API PD v2.

Le routage de connexion est aligné sur `pg/server` :

1. `--org` est transmis via le paramètre de démarrage `org` et `options=-c org=...`.
2. `--user role@org` transmet directement le nom de rôle composite au serveur pour résolution.
3. Le SNI TLS utilise `--host` ; lorsqu'un certificat remplace la convention `<org>.domain`, le serveur résout l'org à partir de l'étiquette la plus à gauche.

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

`default_org_timeout` sert de valeur de repli pour `statement_timeout` uniquement lorsqu'aucun paramètre de délai d'attente n'est explicitement spécifié dans `org create` / `org set-timeout`. L'interface en ligne de commande n'impose aucune limite globale stricte ; la limite effective est la plus petite valeur non nulle parmi les couches org, base de données, rôle et session.

## Sous-commandes

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` est répétable. En mode interactif, les instructions se terminent par `;`, et `\q`, `quit` ou `exit` mettent fin à la session. `RowDescription` et `DataRow` sont analysés directement par la couche de protocole ; le mode tableau collecte les lignes pour calculer les largeurs de colonne ; les formats CSV / JSON sont également pris en charge.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` effectue par défaut un chargement uniquement ; si l'espace de clés est absent, ajoutez `--auto-create` pour émettre une requête `POST /pd/api/v2/keyspaces`. `state` renvoie un code de sortie non nul lorsque l'état n'est pas `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` exécute `SET anydb.org` dans la session actuelle et ne persiste pas après la fermeture du processus ; les commandes ultérieures doivent explicitement passer `--org acme`.

Les paramètres de délai d'attente prennent en charge les suffixes `ms`, `s`, `m`, `h` et `d`, et génèrent `CREATE ORG ... WITH (...)` ou `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Lorsque `SET` dépasse le plafond actuel de l'organisation ou définit un plafond intra-organisation à `0`, le serveur renvoie `42501` ; le CLI l'affiche tel quel et suggère de réduire la valeur ou de contacter `OrgAdmin`. `RESET` entraîne la réinclusion du plafond de l'organisation par la couche enfant.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Les rôles sont stockés dans `SYS_META_ROLE` (table physique 14) et sont isolés par organisation ; un rôle portant le même nom est invisible dans les autres organisations. `--conn-limit` et les plafonds de délai d'attente sont également contraints par le plafond de l'organisation.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` effectue une pagination par ensemble de clés via `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), en calculant un flux de hachage XOF déterministe de 256 bits (`ihash`) ligne par ligne avec une mémoire constante. Chaque bloc compare le nombre de lignes et le hachage ; la première divergence affiche le nombre de lignes vérifiées et renvoie un code de sortie non nul. `--sslmode` / `--no-tls` s'appliquent simultanément aux deux extrémités.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Requêtes en lecture seule contre `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` et `pg_billing_usage_daily`. `export` revient automatiquement au format CSV lorsque le format global est `table` ; utilisez `--format json` pour exporter au format JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Vérifie séquentiellement la version de PD, l'état de l'espace de clés de l'API v2, le nombre de régions, la liste des stores (y compris `slow_score` si fourni par PD), ainsi que la connectivité en clair et la réponse `SSLRequest` sur le port PostgreSQL. Un code de sortie non nul est renvoyé si les sondages PD, TiKV (nombre de régions ou état des stores) ou PostgreSQL échouent, ou si un espace de clés est manquant ou désactivé, qu'un store est hors ligne ou tombé, ou que `slow_score` dépasse 1 ; l'intégralité de la sortie diagnostique est néanmoins produite.

## Notes sur TLS

- `disable` : n'envoie qu'un `StartupMessage` en clair.
- `allow` : envoie d'abord un `StartupMessage` en clair ; si le serveur le rejette (par ex. `28000`), se reconnecte et passe à TLS via `SSLRequest`. Conforme à libpq.
- `prefer` : envoie d'abord `SSLRequest` ; passe à TLS si le serveur l'accepte, et revient au mode clair si le rejet survient ou si la négociation échoue.
- `require` : la montée en TLS est obligatoire, mais le certificat n'est pas validé (conforme à la sémantique de libpq).
- `verify-ca` : valide la chaîne de certificats mais pas le nom d'hôte ; `verify-full` : valide à la fois la chaîne et le nom d'hôte. Le certificat racine est d'abord lu depuis `SSL_CERT_FILE` ; à défaut, les magasins système courants (Debian, RHEL, Alpine et autres chemins) sont sondés successivement, avec un dernier recours au répertoire `SSL_CERT_DIR`.

## Limitations connues

- `repl slot-status` renvoie le LSN brut de `pg_replication_slots` ; la latence de bout en bout pour `pgoutput` et `ResolvedTs` de TiKV nécessite une connexion directe au runtime TiKV/CDC, que cette CLI n'établit pas.
- `doctor` signale l'état de PD, des espaces de clés, le nombre total de régions, la santé des stores (y compris `slow_score` exposé par PD) et la joignabilité du port PG ; la distribution des régions par table et la détection des points chauds requièrent des interfaces statistiques supplémentaires de PD.

## Tests

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Couverture des tests :

- Analyse des `clap_args`, priorité de configuration de `serde_nt`, `--sslmode` / `--no-tls` et formatage des cibles `role@org`.
- Génération SQL, analyse de la durée, formatage JSON/CSV et logique de découpage en blocs hachés.
- Répondeur léger de protocole PG Wire basé sur un écouteur `pg/net` : authentification en clair et SCRAM-SHA-256, `shell -c`, validation par transfert des DDL `billing current` et `org create`, ainsi que transfert transparent du code `42501`.
- `sslmode=allow` se reconnecte et passe à TLS après le rejet du mode clair avec `28000` ; la connexion reste réutilisable après une erreur `hash_page`.
- Simule les points de terminaison PD et PG pour vérifier que `doctor` renvoie un code de sortie non nul lorsqu'un Store est hors ligne ou surchargé, que le nombre de régions est manquant, ou que le TLS requis est rejeté.
