# anydbd

`anydbd` est le démon de service d'anydb : il lie des écouteurs PostgreSQL sur `N` cœurs de travail, tandis qu'un cœur Infra dédié prend en charge le CDC du catalogue, le GC et la facturation, tout en fournissant simultanément un point de terminaison Prometheus.

Il s'adresse aux scénarios nécessitant l'exécution de services compatibles PostgreSQL multi-locataires sur une seule machine ou dans un conteneur. Chaque cœur de travail est lié à son propre écouteur `SO_REUSEPORT`, sans ordonnanceur central ; chaque session appartient à un seul cœur.

Dans un cluster réel, le démarrage s'effectue via `server::run_topology` : `anydb::run_topology` établit une topologie de liaison `N + 1` (cœur Infra + cœurs de travail), chaque cœur de travail étant lié à son propre écouteur, le premier cœur de travail hébergeant également le point de terminaison d'administration. La configuration `--mock` conserve un `serve` monothread, permettant un pilotage direct pour les tests déterministes.

Lorsque plusieurs fonctionnalités de moteur sont activées simultanément, un même cœur de travail, en plus de lier l'écouteur PostgreSQL, lie également les ports par défaut pour les autres moteurs selon les descripteurs `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`), tous les protocoles partageant le même boucle d'événements `hio`. Le traitement des protocoles des moteurs non PostgreSQL sera intégré ultérieurement par leurs propres crates de service ; l'assemblage actuel gère l'écoute, le nombre de cœurs de travail et l'arrêt propre.

La fonctionnalité `pg` active simultanément le service Wire et le point de terminaison d'administration ; lorsque seuls `mariadb`, `oracle` ou `valkey` sont activés, `serve` ne lie que le port par défaut du moteur correspondant, et le point de terminaison d'administration n'est pas disponible. Chaque fonctionnalité peut être compilée indépendamment, sans importer les piles de protocoles non pertinentes.

## Plugins personnalisés

`ServerApp` charge par défaut toutes les extensions intégrées activées par les fonctionnalités courantes, et permet d'y superposer des extensions personnalisées. Les plugins sans état sont installés automatiquement au démarrage via `with_auto_plugin`, tandis que `with_plugin` se contente d'enregistrer l'extension et d'attendre un `CREATE EXTENSION` :

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Exemple d'extension personnalisée")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Pour les plugins détenant un état interne tel que `Rc` ou `Cell`, utilisez `with_plugin_factory` ou `with_auto_plugin_factory` : la fermeture d'usine est transmise entre les cœurs, et l'instance du plugin elle-même n'a pas besoin d'être `Send`, car elle est recréée par chaque cœur de travail :

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Un exemple complet est disponible dans `examples/custom_plugin.rs`.

Les extensions intégrées non nécessaires peuvent être supprimées dans `Cargo.toml`, tout en conservant les fonctionnalités de moteur requises :

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Seules les extensions activées parmi `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` et `hstore` sont compilées ; les extensions non activées et leurs dépendances ne sont pas incluses dans le binaire.

## Construction et exécution

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` utilise un cluster déterministe en processus, adapté au développement et aux tests d'intégration. Sans cet argument, la valeur de `--pd-endpoint-li` est lue, puis le keyspace est résolu et les stores découverts via PD pour établir un client TiKV réel.

Pour arrêter le processus, utilisez `SIGTERM` ou `SIGINT` : le service cesse d'accepter de nouvelles connexions, et les connexions inactives sont fermées après avoir reçu un `FATAL 57P01` ; les sessions encore actives attendent au maximum `--shutdown-grace-ms`, puis sont annulées et libérées via un jeton d'interruption en cas de dépassement.

`anydb_conn{state="active"|"idle"}` sur `/metrics` provient de chaque `ServerStat` et reflète le nombre actuel de sessions et de connexions en attente, et non le nombre d'exécutions d'instructions.

## Ligne de commande

- `--config <PATH>` : lit le fichier de configuration `.nt`.
- `--keyspace <NAME>` : nom du keyspace pour l'API v2, par défaut `anydb`.
- `--keyspace-id <24-BIT>` : identifiant explicite du keyspace.
- `--auto-create-keyspace <true|false>` : crée le keyspace via l'API v2 de PD s'il n'existe pas, activé par défaut ; `false` explicite remplace la valeur par défaut.
- `--worker-core-cnt <N>` : nombre de cœurs de travail SQL ; un cœur Infra supplémentaire est alloué.
- `--pin-cpu-li <0,2,4>` : liste explicite des CPU à lier.
- `--default-tenant-timeout <MS>` : modèle de délai d'attente pour la création via `CREATE TENANT`, par défaut `0` (sans limite).
- `--tls-mode <disabled|allow|require>` : mode de sécurité du transport ; `disabled` explicite n'est pas converti en `allow` par les certificats.
- `--tls-cert <PATH>` / `--tls-key <PATH>` : certificat et clé privée du serveur.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>` : adresses d'écoute en clair et TLS séparé ; les deux peuvent être actives simultanément.
- `--admin-listen <ADDR>` : adresse du point de terminaison d'administration, par défaut `127.0.0.1:9187`.
- `--pg-port <PORT>` : port inclus dans le nom du socket local.
- `--uds-dir <DIR>` : répertoire des sockets locaux ; si défini, écoute également `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>` : délai de grâce pour l'arrêt, par défaut `30000`.
- `--grpc-compression <none|gzip>` ainsi que `--grpc-gzip-level`, `--grpc-compress-min-byte` et `--grpc-max-decode-byte` : compression gRPC de TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms` : cache AutoID.
- `--pd-endpoint-li <A,B>` : adresses PD séparées par des virgules.
- `--mock` : utilise un cluster déterministe en processus.

La priorité est fixée comme suit : ligne de commande > fichier `.nt` > valeurs par défaut intégrées。

## Fichier de configuration

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

`autoid.max_entries` et `autoid.max_entry` sont tous deux utilisables et équivalents。

`default_tenant_timeout` n'influence que le modèle de création lorsque `CREATE TENANT` ne spécifie pas explicitement de limite ; il ne s'agit pas d'une limite stricte en temps d'exécution。

## Interface d'administration

- `GET /healthz` : vérification de disponibilité, renvoie `ok`。
- `GET /livez` : vérification de l'état actif, renvoie `ok`。
- `GET /metrics` : texte Prometheus incluant le nombre de connexions, la latence TSO, le `slow_score` de TiKV, la latence CDC, l'écriture des données de facturation, le repli paging/bucket, l'analyse des verrous, les nouvelles tentatives de Region et la latence de réplication. Le nombre de connexions et le nombre de requêtes proviennent de compteurs en temps réel des cœurs de travail et évoluent immédiatement après la requête。

Chaque connexion à l'interface d'administration est traitée dans une tâche indépendante ; la lecture de l'en-tête est soumise à un délai d'attente et le nombre de requêtes simultanées est limité ; les clients lents ne bloquent pas `/metrics`, `/healthz` ni `/livez`。

## Réseau et noyau

L'écouteur active `SO_REUSEPORT` et `TCP_DEFER_ACCEPT`, et configure le keep-alive ainsi qu'un `TCP_USER_TIMEOUT` en mode best-effort pour les connexions. Il s'appuie uniquement sur l'optimisation automatique des sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, sans forcer `SO_RCVBUF`, afin d'éviter de désactiver l'optimisation automatique de la fenêtre de réception。
