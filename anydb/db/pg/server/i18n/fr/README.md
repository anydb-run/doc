# anydb_pg_server

Machine à états des sessions PostgreSQL 19 d'anydb : authentification et connexion, routage des protocoles SQL et de réplication, cinq types d'expiration, mise en veille des connexions inactives.

## Problèmes résolus

`pg/net` se charge uniquement de l'envoi et de la réception d'octets ainsi que de la poignée de main TLS. Le moteur n'expose que des interfaces SQL et de réplication ; une couche de machine à états de protocole fait encore défaut entre les deux. Ce crate comble cette lacune : il analyse les `StartupMessage` en requêtes de connexion, effectue l'authentification SCRAM-SHA-256 après le routage par locataire, puis distribue les paquets suivants, selon leur syntaxe, à `SqlSessionSpi` ou `ReplHandlerSpi`.

La session reste toujours sur le cœur `hio` qui a accepté la connexion. En temps d'exécution, il n'y a ni verrouillage inter-cœurs, ni comptage atomique, ni état de session partagé ; les connexions inactives ne conservent ni tâche ni minuteur.

## Architecture

```text
pg/net Listener
      |
      v
  pg/server  -- EngineAuthSpi --> métadonnées des locataires, bases de données et rôles
      |
      +-- SqlSessionSpi      requêtes simples, requêtes étendues, exécution et annulation
      +-- ReplHandlerSpi     commandes replication=database et flux CopyBoth
```

`Server<S, R, A>` est paramétré sur trois SPI : `S` exécute le SQL, `R` traite la réplication, et `A` analyse les métadonnées de connexion et vérifie les quotas de connexion. `SessionOpenSpi` crée en outre les instances `S` et `R` après une authentification réussie.

`Server::stat()` renvoie le `ServerStat` de ce cœur, où `active()` indique le nombre de sessions enregistrées et `idle()` le nombre de connexions en veille ; ces deux valeurs sont des compteurs `Cell` que le composant de gestion du même reactor peut lire directement.

## Arrêt propre

Une fois que `stop` est déclenché, la tâche d'acceptation quitte et `Server::run` procède comme suit :

1. il extrait chaque connexion de la table des connexions inactives, envoie `FATAL 57P01` (`terminating connection due to administrator command`), puis ferme la connexion et libère le créneau ;
2. il attend jusqu'à l'expiration de `ServerCfg::shutdown_grace` (30 secondes par défaut) que les sessions actives terminent leurs opérations ;
3. en cas d'expiration, il appelle `CancelRegistry::abort_all` sur les sessions encore enregistrées pour forcer l'annulation par les exécuteurs ;
4. lorsqu'une session attend entre deux trames, elle écoute également le jeton d'annulation ; l'arrêt ou l'annulation peut donc la réveiller pour qu'elle effectue d'abord une annulation. Les sessions toujours bloquées sont ensuite interrompues par le gestionnaire de tâches, afin que l'arrêt n'attende pas indéfiniment.

## Utilisation

```rust
use anydb_pg_server::{Server, ServerCfg, SessionOpenSpi, TlsMode};

// À construire une fois par cœur ; CancelCfg est optionnel et sert aux CancelRequest inter-cœurs.
fn start<A, O>(auth: A, open: &mut O, listener: anydb_pg_net::Listener)
where
  A: anydb_engine_spi::EngineAuthSpi<Lookup = anydb_pg_proto::AuthLookup>,
  O: SessionOpenSpi,
{
  let cfg = ServerCfg {
    tls_mode: TlsMode::Allow,
    default_tenant: Some("acme".into()),
    ..ServerCfg::default()
  };
  let net = cfg.listener_cfg(anydb_pg_net::NetCfg::default());
  let mut server = Server::new(cfg, auth, None).expect("server");
  // Le listener est lié par l'appelant à l'aide de la configuration net ; voir examples et les tests d'intégration.
  let _ = (server, listener, open);
}
```

`ServerCfg::listener_cfg` transforme `Disabled` en « aucun certificat, réponse `N` à `SSLRequest` » ; pour `Require`, il reporte le refus à l'étape du paquet de démarrage, ce qui permet de renvoyer `28000` au client plutôt que de couper directement la connexion.

## Démarrage et connexion

`StartupMessage` prend en charge `user`, `database`, `options`, `tenant` et `replication=database`.

La version majeure doit être 3 ; si la version mineure est supérieure à 3.2, elle est ramenée à 3.2 et un `NegotiateProtocolVersion` est d'abord envoyé. Les paramètres de démarrage inconnus commençant par `_pq_.` sont également renvoyés via ce message, permettant au client de déterminer quelles extensions de protocole n'ont pas été acceptées.

La source du locataire est analysée selon la priorité suivante :

1. `<tenant>.domain` extrait du SNI TLS ;
2. `options -c tenant=...` ou `-c anydb.tenant=...` ;
3. nom de rôle composé `<role>@<tenant>` ;
4. locataire par défaut configuré pour un déploiement monolocataire ou embarqué.

`EngineAuthSpi` renvoie, selon `(tenant_id, name)`, le locataire isolé, la base de données et les plafonds d'expiration associés ; il vérifie ensuite `min_nonzero(tenant.max_conn, database.max_conn, role.conn_limit)` et renvoie `53300` en cas de dépassement.

L'authentification utilise systématiquement SCRAM-SHA-256 ; le vérificateur provient de `TenantRole.credential` du rôle. Si `rolvaliduntil` (`TenantRole.valid_until_us`) du rôle est expiré, la connexion est également refusée avec `28P01` ; le client ne peut pas distinguer une erreur de mot de passe d'une expiration d'identifiants. En cas de succès, les valeurs sont renvoyées dans l'ordre défini par PG 19 : `server_version=19.0`, `server_version_num=190000`, le codage, `DateStyle`, `TimeZone`, `integer_datetimes`, `standard_conforming_strings` et `is_superuser`, puis `BackendKeyData` et le premier `ReadyForQuery`.

`SessionIdentity` est écrit une seule fois lors de l'authentification, puis partagé entre les sessions actives et en veille sous forme de `Rc<SessionIdentity>` ; le nom de la base de données qu'il contient est un nom nu, identique à `pg_database.datname` dans le répertoire.

## Protocole de requête

Les requêtes simples sont divisées aux points-virgules du niveau supérieur à l'aide du lexicologue de `anydb_parser` ; ainsi, les points-virgules contenus dans des guillemets, des références dollar, des commentaires ou des chaînes échappées ne sont pas mal interprétés. La moindre erreur entraîne l'arrêt de l'exécution des instructions suivantes.

Les requêtes étendues prennent en charge `Parse`, `Bind`, `Describe`, `Execute`, `Close`, `Flush` et `Sync`. En cas d'erreur, les paquets sont ignorés jusqu'à `Sync` ; si `Execute` atteint `max_row`, il renvoie `PortalSuspended`.

`SET TRANSACTION SNAPSHOT '<id>'` renvoie `25001` en dehors d'un bloc transactionnel, et transmet la requête à l'exécuteur pour associer un instantané à l'ensemble du cluster lorsqu'il est exécuté dans un bloc transactionnel.

## Routage de la réplication

Une connexion `replication=database` n'est pas intégralement transférée à la couche de réplication. Chaque fragment de requête simple est d'abord vérifié pour déterminer s'il s'agit d'une commande de réplication : `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `START_REPLICATION`, etc. sont acheminés vers `ReplHandlerSpi`, les autres demeurent du SQL. Une même connexion peut exécuter successivement `BEGIN`, `COPY ... TO STDOUT` et `START_REPLICATION`, afin de prendre en charge `CreateSubscription` et tablesync dans PG 19.

Le flux retourné par `START_REPLICATION` est encodé selon `CopyBothResponse`, `CopyData`, `CopyDone` et `CommandComplete`, tout en lisant les `StandbyStatusUpdate` émis par le côté abonné.

## Délais d'attente

Les cinq GUC sont calculés par `EffectiveTimeout::resolve(session, tenant, database, role)` ; chaque couche retient la valeur minimale non nulle. `0` signifie uniquement que cette couche n'est pas configurée et ne peut pas désactiver la limite d'une couche parente ; il n'existe pas de plafond global en temps d'exécution.

| GUC | SQLSTATE | Niveau |
| --- | --- | --- |
| `statement_timeout` | `57014` | ERROR |
| `lock_timeout` | `55P03` | ERROR, le délai n'est compté que pendant l'attente effective d'un verrou ; en cas d'expiration simultanée avec la requête, il est prioritaire |
| `transaction_timeout` | `25P04` | FATAL |
| `idle_in_transaction_session_timeout` | `25P03` | FATAL |
| `idle_session_timeout` | `57P05` | FATAL |

Le dépassement du délai, l'annulation et la déconnexion déclenchent d'abord `AbortToken`, puis appellent `abort_and_rollback()` pour libérer les verrous pessimistes et les transactions non validées.

Les limites supérieures du locataire, de la base de données et du rôle sont écrites dans un `SessionIdentity` immuable lors de l'authentification ; après chaque `SET`, elles sont recalculées selon ces limites. Une connexion déjà authentifiée doit se reconnecter pour prendre en compte une réduction ultérieure des limites métadonnées.

La session expose également `anydb.on_conflict_defer_autoid` (par défaut `on`), dont la valeur est renvoyée directement par `SET`, `SHOW` et `RESET`.

## Connexions inactives

Une session est déshydratée lorsqu'elle est en `ReadyForQuery('I')` et que ses tampons de lecture/écriture sont vides :

- le socket ainsi qu'un `PgIdleSession` compact sont placés dans `anydb_net::IdleConnPool` ; cette structure est limitée à 112 octets, les informations d'authentification sont partagées via `Rc<SessionIdentity>` sans duplication d'identité ;
- une connexion en veille ne conserve ni tâches d'exécuteur, ni temporisateurs, ni enregistrements d'annulation actifs ; seule la source d'annulation et une clé de longueur fixe sont conservées dans `IdleCancel` ;
- `GucDelta` et `PrepTable` sont détenus à la demande via `Box` ; en veille profonde, ils sont sérialisés en `DehydratedOverlay` et déserialisés lors de la reprise ;
- une fois par seconde, un balayage grossier exécute `idle_session_timeout` ; en cas de correspondance, la connexion est récupérée et un message `FATAL 57P05` est envoyé ;
- quand la connexion redevient lisible, elle est retirée de la collection des connexions inactives, l'exécuteur est rouvert, les GUC et les requêtes préparées nommées sont restaurés, puis le traitement des messages reprend. Les chemins de récupération et de fermeture réutilisent le `StreamCfg` du moniteur, sans revenir à la configuration par défaut.

Les sockets locaux ne disposent pas de chemin de mise en veille ; `ServerCfg.idle_park` est donc automatiquement désactivé pour eux, et les sessions restent actives.

## Annulation

Les connexions actives conservent dans `CancelRegistry` un MAC de longueur fixe dérivé de la clé. Le protocole 3.0 utilise une clé de 4 octets, le protocole 3.2 une clé dérivée de 16 octets ; les vérifications s'exécutent toutes en temps constant.

Les connexions inactives ne conservent pas d'entrée dans `CancelRegistry`, mais uniquement une entrée de veille contenant la source d'annulation et la clé de longueur fixe : lorsqu'un `CancelRequest` arrive, la clé est re-dérivée et comparée selon le `pid`, `conn_epoch` et la version du protocole. L'annulation est acheminée via `CancelHub` vers le cœur auquel appartient la connexion, réveillant la requête en attente ; les connexions en veille reçoivent `57014` lors du balayage suivant et sont fermées.

## Sécurité de la transmission

- `Disabled` : aucun certificat ; `SSLRequest` répond par `N` et le texte clair est accepté.
- `Allow` : le même moniteur accepte à la fois le texte clair et TLS, en prenant en charge le démarrage par `0x16` de TLS direct dans PG 17 ainsi que le déchargement TLS par le noyau.
- `Require` : une connexion démarrée en texte clair renvoie `28000` ; le paramètre `require_tls` du locataire renvoie également `28000`.

Le SNI est transmis par l'intégration de transport lors de `serve_conn`. Le moniteur actuel de `pg/net` n'expose pas le SNI ; les points d'entrée de production effectuent le routage via le locataire par défaut ou le nom `options`/rôle composé ; les tests transmettent directement le SNI pour écraser la priorité.

## Tests

Les tests d'intégration utilisent de véritables connexions TCP et TLS en boucle locale, et implémentent des exécuteurs simulés pour les trois SPI :

- démarrage, rafales de paramètres, `user@tenant`, `options`, SNI, SCRAM et `28P01` ;
- arrêt en cas d'erreur sur plusieurs requêtes, champs complets d'`ErrorResponse`, état d'extension de requête `'E'` et reprise via `Sync`, `PortalSuspended` ;
- mélange de SQL et de commandes de réplication sur la même connexion avec `replication=database` ;
- les cinq délais d'attente, les limites par locataire, le contournement par valeur nulle et la fermeture sur FATAL ;
- les deux chemins de `CancelRequest` — actif et en veille —, les clés erronées, ainsi que les protocoles 3.0 et 3.2 ;
- mise en veille et récupération par `IdleTcpSet`, restauration des GUC et des requêtes préparées, sérialisation de la page en veille profonde ;
- mise à niveau TLS, TLS direct et réponse `N` pour `Disabled`.

Exécution :

```text
cargo nextest run -p anydb_pg_server
```
