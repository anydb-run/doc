# anydb_pg_net

Couche d'accès réseau d'anydb : chaque cœur de travail hio écoute indépendamment les sockets TCP et Unix domain, gère la négociation de démarrage de PostgreSQL et la montée en TLS, et fournit des flux encadrés réutilisables, une annulation de routage inter-cœurs ainsi qu'une capacité d'arrêt propre.

Exécuteur monocœur basé sur [hio](https://atomgit.com/net3/hio) ; le chemin critique ne partage aucun état entre les threads. L'arrêt est piloté par l'écoute des signaux et une diffusion de fermeture à tampon nul — sans nécessiter de sondage périodique.

## Fonctionnalités

- Chaque cœur écoute la même adresse TCP via `bind_reused` ; le noyau répartit les connexions entre les files d'attente des différents cœurs. La même interface prend également en charge les sockets locaux du type `/tmp/.s.PGSQL.<port>`.
- Le paquet de démarrage accepte n'importe quelle version mineure de la version majeure 3 ; les versions mineures supérieures à 3.2 sont renvoyées au serveur pour traitement, lequel enverra `NegotiateProtocolVersion`. La couche de transport ne les rejette pas par avance.
- `SSLRequest` est monté sur place vers [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ; la connexion partage le pool de tampons `NetCore::shared_pool()` de tous les cœurs.
- Lorsque le premier octet est `0x16`, il s'agit de TLS direct (`sslnegotiation=direct`) : on effectue d'abord une inspection (`peek`), de sorte que ces octets restent dans la file de réception du noyau ; la couche TLS lit directement le ClientHello, sans avoir à assembler un préfixe ni à attendre `SSLRequest`.
- Une fois la fonctionnalité `tls` de `hio` activée, le trafic passe par kTLS : dès la fin de la poignée de main, les clés de chiffrement du trafic sont remises au noyau et l'état TLS en espace utilisateur est vidé ; les `-EIO` signalés par le noyau aux limites d'enregistrement (sur le `close_notify` du pair) sont normalisés en un EOF propre.
- `NetCfg::tls_mode` propose `Disabled`, `Allow` et `Require` : en l'absence de certificat configuré, `Allow` est rétrogradé à `Disabled`, ce qui permet un démarrage sans certificat ; pour un `StartupMessage` en clair, `Require` renvoie l'état SQL `28000`.
- Les certificats TLS sont remplacés à chaud par cœur via `TlsAcceptorSlot` ; SIGHUP déclenche une relecture des fichiers, tandis que les poignées de main en cours continuent d'utiliser l'ancien certificat.
- `PgStream` n'emprunte un bloc de 4 KiB au pool de tampons qu'à la première lecture ; les trames ordinaires ne sont pas copiées. En état d'inactivité, il ne conserve aucun tampon de lecture ou d'écriture ; l'attente d'inactivité n'enveloppe que `AsyncReadable::readable()`, et l'expiration n'annule pas un `io.read` en cours.
- Les connexions en clair comme celles en kTLS peuvent être mises en veille via `into_idle` pour devenir `IdleState` et être placées dans `hio::idle::IdleTcpSet` ; `from_idle` reprend les lectures ultérieures et renvoie `WouldBlock` s'il reste des octets dans les tampons. La première lecture en clair passe par `recv_managed()`.
- `CancelHub` achemine les `CancelReq` vers le cœur de la session via `pid % core_cnt` ; `CancelRegistry` ne stocke qu'un MAC de 16 octets avec clé, tandis que `derive_cancel_secret` dérive sans état la clé à partir du `pid`, du numéro de génération de la connexion et de la version du protocole.
- `Shutdown` est réveillé par `watch_shutdown_with` ainsi que par la diffusion de fermeture de `hio::chan` ; `wait()` n'utilise aucun intervalle de sondage.
- Le client unifie la logique de connexion de `connect_tcp` (Happy Eyeballs v2) et de `connect_uds` ; `PgReplClient` fournit une connexion de réplication logique sortante.

## Utilisation

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Écho de chaque trame de protocole après le paquet de démarrage.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // En l'absence de données en attente de lecture, renvoyer immédiatement pour éviter les confirmations retardées.
    if conn.stream.buffered_in() == 0 {
      conn.flush().await?;
    }
  }
  conn.flush().await
}

#[hio::main]
async fn main() -> io::Result<()> {
  let listener = Listener::bind_tcp(
    current_net_core(),
    (Ipv4Addr::LOCALHOST, 5432),
    NetCfg::default(),
  )?;
  let stop = Shutdown::new();
  let _ = stop.arm();
  listener.serve(stop, async |conn| echo(conn).await).await?;
  Ok(())
}
```

Pour un exécuteur multicœur, utilisez `#[hio::main(core_cnt = 2, mode = "each")]` ; chaque cœur exécute la même logique de liaison afin de partager l'adresse. Consultez `examples/echo.rs` pour un exemple complet.

## API

### Écoute

- `Listener::bind_tcp` : lie TCP via `bind_reused` ; plusieurs cœurs peuvent se lier à la même adresse.
- `Listener::bind_uds` : lie un socket Unix domain ; `uds_path(port)` génère le chemin par défaut de PostgreSQL.
- `Listener::accept` : accepte une connexion et finalise la négociation `SSLRequest`/TLS si nécessaire, en renvoyant `Incoming::Conn` ou `Incoming::Cancel`.
- `Listener::serve` : traite les sessions les unes après les autres ; les sessions simultanées sont toutes distribuées à `anydb_net::CoreServer`.
- `NetCfg` : configure le canal de trames, TLS, `TlsMode`, le routage d'annulation, le délai d'attente de démarrage ainsi que `TCP_NODELAY` (activé par défaut) ; `tcp_defer_accept`, `keep_alive` et `tcp_user_timeout` correspondent respectivement à `TCP_DEFER_ACCEPT`, `TCP_KEEP*` et `TCP_USER_TIMEOUT`, et sont tous désactivés par défaut — si le backend ne prend pas en charge une option, seul un message de débogage est enregistré, sans interrompre l'acceptation des connexions ; `effective_tls_mode` indique la politique réellement appliquée.
- Le listener ne définit ni `SO_RCVBUF` ni `SO_SNDBUF` ; les tampons de réception et d'envoi sont laissés à l'ajustement automatique du noyau.

### Sessions

- `Conn::read_startup` : lit le paquet de démarrage.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown` : E/S pour les trames avec type.
- `PgStream::buffered_in` : nombre d'octets de requête mis en tampon mais pas encore traités.
- `PgStream::pending_out` : nombre d'octets de réponse en attente d'envoi.
- `Conn::into_idle` / `Conn::from_idle` : extraient et restaurent l'état d'une connexion inactive ; si des données subsistent dans les tampons d'envoi ou de réception, `PgStream::into_idle` renvoie `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}` : mode clair, mixte et TLS obligatoire ; `Require` refuse le démarrage en clair et le traduit en `28000`.
- `TlsSource::pem` / `der` : source du certificat, prenant en charge les fichiers PEM ou les DER générés à l'exécution.
- `TlsAcceptorSlot::new` / `with_pool` : Crée un accepteur TLS pour ce cœur, en partageant un pool de tampons.
- `TlsAcceptorSlot::reload` / `install` : Recharge ou remplace les certificats.
- `TlsAcceptorSlot::arm_reload` : Effectue automatiquement un remplacement à chaud lors de la réception de SIGHUP.

### Annulation et fermeture

- `CancelReq` : POD de taille fixe contenant le pid, la longueur de la clé et un tampon de clé de 256 octets ; `new` valide une taille comprise entre 4 et 256 octets, et `secret_slice` renvoie le préfixe valide.
- `CancelHub::new` : Crée une boîte de réception sans verrou pour chaque cœur.
- `CancelHub::pid_for` / `owner_of` / `route` : Alloue, localise et route un `CancelReq` complet en fonction du pid ; `route_u32` est compatible avec les anciens appels sans clé.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)` : Enregistre une session sur le cœur actuel, avec une vérification en temps constant ; les entrées ne stockent qu'un MAC de 16 octets ; `register_u32` est compatible avec les anciens appels.
- `CancelRegistry::register_derived` / `derive_cancel_secret` : Dérive sans état un `CancelKey` à partir du `pid`, de `conn_epoch` et de la version du protocole ; les sessions inactives n'ont pas besoin de stocker de clé.
- `is_ktls_close_notify` : Détecte `EIO` aux limites des enregistrements kTLS.
- `serve_cancel` : Traite les requêtes d'annulation sur le cœur où se trouve la session ; une vérification échouée ne déclenche pas d'`AbortToken`.
- `Shutdown` : Clone le loquet partagé SIGINT/SIGTERM et la diffusion de fermeture ; `wait` bloque de manière pilotée par événements, tandis que `trigger` déclenche manuellement l'action.

### Client

- `connect_tcp` : Happy Eyeballs v2, résout d'abord le nom d'hôte pour prendre en charge la double pile, puis établit les connexions de manière entrelacée.
- `connect_uds` : Se connecte à un socket local.
- `dial` : Sélectionne uniformément en fonction de `Endpoint`.
- `ReplCfg`, `PgReplClient` : Démarré avec `replication=database`, utilise l'authentification SCRAM-SHA-256 et prend en charge optionnellement TLS dans l'espace utilisateur (sans extraction de clé) ; `start_replication` envoie `START_REPLICATION` et consomme jusqu'à `CopyBothResponse`, puis échange `XLogData`, `PrimaryKeepalive` et `StandbyStatusUpdate` ; `stream_mut` permet à d'autres commandes de réplication de réutiliser le même canal de trames.

## Points forts de la conception

Le tampon de lecture est emprunté à `BufPool` : le premier bloc est fixé à 4 Ko ; si la trame arrive en une ou deux lectures, elle est empruntée directement, sans copie par trame. Les trames dépassant la limite de 64 Ko du pool basculent vers un tampon de tas, dont la capacité double à chaque dépassement ; la complexité amortie de la lecture est O(n) ; une fois entièrement consommé, tout tampon comptant plus de 4 blocs de lecture est libéré. Le tampon d'écriture est rendu immédiatement après le rafraîchissement, et les connexions inactives ne conservent aucun tampon en espace utilisateur.

L'écriture est traitée par trames groupées. Lorsque le lot dépasse la capacité du premier segment, un second segment est alloué, plutôt que de copier l'ensemble du premier vers un tampon plus grand ; l'opération de rafraîchissement transmet les deux segments d'un seul coup via `hio_buf::IoPair` à un unique appel `writev`, si bien qu'une réponse en pipeline ne requiert généralement qu'un seul appel système.

La configuration TLS est détenue par rustls via `Arc` — c'est l'unique frontière de partage dans ce crate ; après l'établissement de la connexion, chaque noyau ne conserve que `Rc<TlsAcceptor>` et `Rc<BufPool>`.

Une demande d'annulation peut atterrir sur n'importe quel noyau ; `CancelHub` sélectionne la boîte de réception uniquement à partir du pid, sans introduire aucun verrou. Le noyau cible vérifie en temps constant le MAC de 16 octets ou la clé dérivée par comparaison, et ne notifie la session via l'`AbortSource` de ce noyau qu'après validation réussie.

Le TLS direct utilise `MSG_PEEK` pour sonder un octet sans consommer la file de réception ; la poignée de main, l'authentification et la copie des trames réutilisent tous le même `PgStream` ainsi que le pool de tampons par noyau.
