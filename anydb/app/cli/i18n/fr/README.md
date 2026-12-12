# anydb_cli

`anydb` est l'entrée de ligne de commande unifiée de anydb : à la fois un client PostgreSQL v3 interactif en pur Rust et un outil d'exploitation tout-en-un pour la gestion des locataires, des bases de données, des rôles, de la réplication et de la facturation. Le binaire s'appelle `anydb`, le crate s'appelle `anydb_cli`, et il est conçu pour ne pas dépendre de `app/embed`, ce qui permet une compilation parallèle avec le moteur embarqué.

La couche de protocole réutilise directement le tramage et la transmission TLS de [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), ainsi que les paquets de démarrage, SCRAM-SHA-256 et l'encodage/décodage de `RowDescription` et `DataRow` de [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Les commandes de keyspace et d'inspection accèdent à l'API HTTP v2 de PD, sans nécessiter le démarrage du runtime de client TiKV.

## Caractéristiques

- Runtime `hio` monocœur : les connexions, le TLS et les requêtes HTTP PD sont traités sur le cœur courant, sans état partagé interthreads.
- `clap_args` gère l'analyse de la ligne de commande et prend en charge `--version` / `--help` automatiques ; chaque sous-commande dispose d'une page d'aide dédiée.
- `serde_nt` lit la configuration NestedText ; la priorité est fixe : ligne de commande > variables d'environnement > `.nt` > valeurs par défaut.
- L'authentification prend en charge le texte en clair, MD5 et SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` et `--no-tls` contrôlent la sécurité de la transmission ; `--no-tls` a la priorité la plus élevée.
- Les résultats sont uniformément sortis au format tableau aligné, CSV ou JSON ; dans le JSON, les entiers, les nombres à virgule flottante et les booléens conservent leur type natif, les autres valeurs sont émises sous forme de chaînes.
- Lorsque le serveur retourne `42501`, le processus quitte avec un code non nul et affiche un HINT exploitable.

## Compilation et exécution

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

Il est également possible de l'exécuter directement :

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Options globales

| Option | Description |
| --- | --- |
| `--host <HOST>` | Adresse PostgreSQL / anydbd, par défaut `127.0.0.1` |
| `--port <PORT>` | Port, par défaut `5432` |
| `--user <USER>` | Rôle de connexion, peut s'écrire `role@tenant` |
| `--password <PASSWORD>` | Mot de passe ; s'il n'est pas fourni, `PGPASSWORD` est lu |
| `--database <DATABASE>` | Base de données cible |
| `--tenant <TENANT>` | Locataire de la session ; prioritaire sur le locataire indiqué dans `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Préfixe de keyspace pour l'API v2, par défaut `anydb` |
| `--pd <PD>` | Adresse HTTP de PD, par défaut `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Force le texte en clair, ignore `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, par défaut `table` |
| `--config <PATH>` | Lit un fichier de configuration `.nt` |

Un `--keyspace-prefix` explicitement fourni est transmis à anydbd en tant que paramètre de démarrage `keyspace` et est simultanément utilisé par les sous-commandes `keyspace` / `doctor` pour accéder à l'API v2 de PD.

L'acheminement de la connexion est aligné sur `pg/server` :

1. `--tenant` est transmis via le paramètre de démarrage `tenant` et `options=-c tenant=...`.
2. `--user role@tenant` transmet directement le nom de rôle composite au serveur pour qu'il en assure l'analyse.
3. TLS SNI utilise `--host` ; lorsque le certificat est remplacé selon la convention `<tenant>.domain`, le serveur détermine le locataire à partir de l'étiquette la plus à gauche.

## Fichier de configuration

Exemple de configuration NestedText :

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` ne sert de valeur de repli pour `statement_timeout` que lorsque `tenant create` / `tenant set-timeout` ne spécifie explicitement aucun paramètre de délai d'attente. L'CLI n'impose aucune limite globale stricte ; la limite effective est la plus petite valeur non nulle parmi les quatre niveaux : locataire, base de données, rôle et session.

## Sous-commandes

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` peut être répété. En mode interactif, les instructions se terminent par `;` ; `\q`, `quit` et `exit` permettent de quitter. `RowDescription` et `DataRow` sont analysés directement par la couche de protocole ; le mode tableau collecte les lignes pour calculer la largeur des colonnes. Les formats CSV / JSON sont également pris en charge.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` charge par défaut uniquement ; si la ressource est absente, ajoutez `--auto-create` pour passer par `POST /pd/api/v2/keyspaces`. `state` renvoie un code de sortie non nul lorsque l'état n'est pas `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` exécute `SET anydb.tenant` dans la session courante, mais ce changement n'est pas conservé après la fermeture du processus ; les commandes ultérieures doivent transmettre explicitement `--tenant acme`.

Les paramètres de délai d'attente acceptent les suffixes `ms`, `s`, `m`, `h`, `d` et génèrent `CREATE TENANT ... WITH (...)` ou `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Si `SET` dépasse la limite du locataire actuel ou fixe la limite interne du locataire à `0`, le serveur renvoie `42501` ; l'CLI l'affiche tel quel et recommande de réduire la valeur ou de contacter `TenantAdmin`. `RESET` permet aux sous-niveaux de réhériter la limite du locataire.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

Les rôles sont stockés dans `SYS_META_ROLE` (table physique 14), isolés par locataire ; un rôle portant le même nom est invisible dans les autres locataires. `--conn-limit` et les limites de délai d'attente sont également soumis au plafond du locataire.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` effectue une pagination par keyset selon `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calcule en flux un hachage XOF déterministe de 256 bits (`ihash`), avec une consommation mémoire de O(1). Pour chaque bloc, il compare le nombre de lignes et le hachage ; à la première divergence, il affiche le nombre de lignes vérifiées et renvoie un code de sortie non nul. `--sslmode` / `--no-tls` s'appliquent simultanément aux deux extrémités.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Requêtes en lecture seule sur `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` et `pg_billing_usage_daily`. Lors de l'exportation, si le format global est `table`, il passe automatiquement au CSV ; utilisez `--format json` pour exporter en JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Vérifie successivement la version de PD, l'état du keyspace de l'API v2, le nombre de régions, la liste des stores (y compris `slow_score`, si PD le fournit), ainsi que la connectivité en clair et la réponse `SSLRequest` sur le port PostgreSQL. Un échec de la détection de PD, TiKV (nombre de régions ou état des stores) ou PostgreSQL, ou encore un keyspace manquant, désactivé, un store hors ligne, en état de tombeau ou dont `slow_score` dépasse 1, entraîne un code de sortie non nul ; les résultats du diagnostic sont toutefois intégralement affichés.

## Notes sur le TLS

- `disable` : n'envoie que le `StartupMessage` en clair.
- `allow` : envoie d'abord un `StartupMessage` en clair ; si le serveur refuse (par ex. `28000`), il se reconnecte et met à niveau vers TLS via `SSLRequest`. Comportement identique à libpq.
- `prefer` : envoie d'abord `SSLRequest` ; si le serveur accepte, il met à niveau vers TLS, sinon (refus ou échec de la poignée de main), il revient au mode clair.
- `require` : la mise à niveau vers TLS est obligatoire, mais les certificats ne sont pas vérifiés (sémantique identique à libpq).
- `verify-ca` : vérifie la chaîne de certificats mais pas le nom d'hôte ; `verify-full` : vérifie à la fois la chaîne de certificats et le nom d'hôte. Le certificat racine est d'abord lu depuis `SSL_CERT_FILE`, puis les bundles système courants sont sondés (chemins Debian, RHEL, Alpine, etc.), avant de recourir au répertoire `SSL_CERT_DIR`.

## Limites connues

- `repl slot-status` affiche le LSN brut de `pg_replication_slots` ; la latence de bout en bout de `pgoutput` et le `ResolvedTs` de TiKV nécessitent une connexion directe à l'exécution TiKV/CDC, que cette CLI n'établit pas.
- `doctor` renseigne sur PD, le keyspace, le nombre total de régions, l'état de santé des stores (y compris `slow_score` exposé par PD) et la joignabilité du port PG ; la distribution des régions par table et la détection des points chauds requièrent des interfaces statistiques supplémentaires de PD.

## Tests

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Couverture des tests :

- Analyse de `clap_args`, priorité des configurations `serde_nt`, et formatage des cibles `--sslmode` / `--no-tls` et `role@tenant`.
- Génération SQL, analyse des durées, formatage JSON/CSV et logique de fragmentation des hachages.
- Répondeur mock PG Wire léger mis en place avec l'écouteur `pg/net` : authentification en clair et SCRAM-SHA-256, `shell -c`, vérification intacte des DDL `billing current` et `tenant create`, ainsi que transparence du code `42501`.
- `sslmode=allow` se reconnecte et met à niveau vers TLS après le refus en clair avec `28000` ; la connexion peut être réutilisée même en cas d'erreur dans `hash_page`.
- Simulation des points de terminaison PD et PG pour vérifier que `doctor` renvoie un code de sortie non nul en cas de store hors ligne ou surchargé, de nombre de régions manquant, ou de refus du TLS obligatoire.
