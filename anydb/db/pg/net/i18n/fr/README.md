# anydb_pg_net

Couche d'accès réseau d'anydb : chaque cœur de travail hio écoute indépendamment les sockets TCP et Unix domain, effectue la négociation de démarrage PostgreSQL et la mise à niveau TLS, et fournit des flux segmentés réutilisables, un routage d'annulation inter-cœurs et un arrêt élégant.

Temps d'exécution monocœur basé sur [hio](https://atomgit.com/net3/hio), le chemin critique ne partage aucun état entre les threads. L'arrêt est piloté par un watch de signaux et une diffusion de fermeture à zéro tampon, sans sondage périodique.

## Fonctionnalités

- Chaque cœur écoute la même adresse TCP via `bind_reused`, le noyau répartit les connexions entre les files d'attente de chaque cœur ; la même interface prend également en charge les sockets locaux au format `/tmp/.s.PGSQL.<port>`.
- Le paquet de démarrage accepte toute version mineure de la version majeure 3 ; les versions mineures supérieures à 3.2 sont renvoyées au serveur pour rétrogradation, qui émet alors `NegotiateProtocolVersion`, sans rejet anticipé par la couche de transport.
- `SSLRequest` est mis à niveau sur place vers [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), la connexion partageant le pool de tampons `NetCore::shared_pool()` du cœur courant.
- Lorsque le premier octet est `0x16`, le traitement se fait en TLS direct (`sslnegotiation=direct`) : on effectue d'abord une inspection par peek, les octets restant dans la file de réception du noyau, la couche TLS lit directement le ClientHello, sans concaténation de préfixe ni attente de `SSLRequest`.
- Une fois la fonctionnalité `tls` de `hio` activée, le trafic passe par kTLS : dès la fin de la poignée de main, les clés de flux sont transmises au noyau et l'état TLS en espace utilisateur est remis à zéro ; les `-EIO` signalés par le noyau aux limites d'enregistrement (correspondant à un `close_notify` distant) sont normalisés en EOF.
- `NetCfg::tls_mode` propose `Disabled`, `Allow` et `Require` : en l'absence de certificat, `Allow` rétrograde à `Disabled`, permettant un démarrage sans certificat ; `Require` renvoie l'état SQL `28000` pour les `StartupMessage` en clair.
- Les certificats TLS sont remplacés à chaud sur un seul cœur via `TlsAcceptorSlot` ; un SIGHUP déclenche la relecture des fichiers, tandis que les poignées de main en cours continuent d'utiliser l'ancien certificat.
- `PgStream` ne loue un bloc de 4 KiB dans le pool de tampons qu'à la première lecture ; les trames normales ne sont pas copiées. En état d'inactivité, aucun tampon de lecture ou d'écriture n'est conservé ; l'attente d'inactivité ne recouvre que `AsyncReadable::readable()`, et un délai d'attente n'annule pas un `io.read` en cours.
- Les connexions en clair et kTLS peuvent être mises en veille via `into_idle` pour passer à `IdleState`, puis parkées dans `hio::idle::IdleTcpSet` ; `from_idle` reprend les lectures ultérieures et renvoie `WouldBlock` s'il reste des octets en tampon. La première lecture d'une connexion en clair passe par `recv_managed()`.
- `CancelHub` achemine les `CancelReq` vers le cœur de la session selon `pid % core_cnt` ; `CancelRegistry` ne conserve qu'un MAC à clé de 16 octets, et `derive_cancel_secret` peut dériver de manière sans état une clé à partir du `pid`, de la génération de la connexion et de la version du protocole.
- `Shutdown` est réveillé par `watch_shutdown_with` et la diffusion de fermeture de `hio::chan` ; `wait()` ne définit aucun intervalle de sondage.
- Les clients utilisent uniformément `connect_tcp` (Happy Eyeballs v2) et `connect_uds` pour l'établissement de la connexion ; `PgReplClient` fournit des connexions de réplication logique sortantes.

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
    // En l'absence de requête en attente, l'écriture est renvoyée immédiatement pour éviter les ACK retardés.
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

En mode multicœur, utilisez `#[hio::main(core_cnt = 2, mode = "each")]` ; chaque cœur exécute le même bloc de liaison, ce qui permet de réutiliser l'adresse. Voir `examples/echo.rs` pour un exemple complet.

## Interfaces

### Écoute

- `Listener::bind_tcp` : lie une adresse TCP avec `bind_reused`, permettant à plusieurs cœurs de se lier à la même adresse.
- `Listener::bind_uds` : lie un socket Unix domain ; `uds_path(port)` fournit le chemin par défaut de PostgreSQL.
- `Listener::accept` : accepte une connexion et effectue, si nécessaire, la négociation `SSLRequest`/TLS, renvoyant `Incoming::Conn` ou `Incoming::Cancel`.
- `Listener::serve` : traite chaque session en ligne ; les sessions concurrentes sont toutes gérées par `anydb_net::CoreServer`.
- `NetCfg` : configure le canal de trames, TLS, `TlsMode`, le routage d'annulation, le délai d'attente de démarrage et `TCP_NODELAY` (activé par défaut) ; `tcp_defer_accept`, `keep_alive` et `tcp_user_timeout` mappent respectivement à `TCP_DEFER_ACCEPT`, `TCP_KEEP*` et `TCP_USER_TIMEOUT`, et sont désactivés par défaut ; si le backend ne prend pas en charge une option, un simple message de débogage est enregistré sans interrompre l'acceptation ; `effective_tls_mode` indique la politique réellement appliquée.
- L'écoute ne définit ni `SO_RCVBUF` ni `SO_SNDBUF`, laissant le noyau ajuster automatiquement les tampons de réception et d'envoi.

### Sessions

- `Conn::read_startup` : lit le paquet de démarrage.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown` : opérations de lecture/écriture de trames typées.
- `PgStream::buffered_in` : nombre d'octets de requête mis en tampon mais non consommés.
- `PgStream::pending_out` : nombre d'octets de réponse en attente de flush.
- `Conn::into_idle` / `Conn::from_idle` : mise en veille et reprise de connexions inactives ; `PgStream::into_idle` renvoie `Error::IdleWouldBlock` s'il reste des tampons d'envoi ou de réception.

### TLS

- `TlsMode::{Disabled, Allow, Require}` : modes sans TLS, mixte et TLS obligatoire ; `Require` refuse les démarrages en clair et renvoie `28000`.
- `TlsSource::pem` / `der`：source du certificat, prend en charge les fichiers PEM ou les DER générés à l'exécution.
- `TlsAcceptorSlot::new` / `with_pool`：crée un accepteur pour ce cœur, en partageant le pool de tampons.
- `TlsAcceptorSlot::reload` / `install`：recharge ou remplace le certificat.
- `TlsAcceptorSlot::arm_reload`：remplacement à chaud automatique via SIGHUP.

### Annulation et arrêt

- `CancelReq`：POD de taille fixe transportant le pid, la longueur de la clé et un tampon de clé de 256 octets ; `new` valide une longueur de 4 à 256 octets, et `secret_slice` renvoie le préfixe valide.
- `CancelHub::new`：crée une boîte de réception sans verrou pour chaque cœur.
- `CancelHub::pid_for` / `owner_of` / `route`：alloue, localise et achemine un `CancelReq` complet en fonction du pid ; `route_u32` est compatible avec les anciens appels sans clé.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：enregistrement de la session sur ce cœur et vérification à temps constant ; les entrées ne conservent qu'un MAC de 16 octets ; `register_u32` est compatible avec les anciens appels.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：génère sans état un `CancelKey` à partir du `pid`, de `conn_epoch` et de la version du protocole ; les sessions inactives n'ont pas besoin de conserver la clé.
- `is_ktls_close_notify`：identifie l'`EIO` aux limites des enregistrements kTLS.
- `serve_cancel`：traite les requêtes d'annulation sur le cœur où se trouve la session ; une vérification échouée ne déclenche pas d'`AbortToken`.
- `Shutdown`：clone le loquet partagé SIGINT/SIGTERM et la diffusion de fermeture ; `wait` attend de manière événementielle, tandis que `trigger` déclenche manuellement l'arrêt.

### Client

- `connect_tcp`：Happy Eyeballs v2, qui résout d'abord le nom en double pile, puis lance les connexions en alternance.
- `connect_uds`：connexion à un socket local.
- `dial`：sélection unifiée selon l'`Endpoint`.
- `ReplCfg`、`PgReplClient`：démarre avec `replication=database` et s'authentifie via SCRAM-SHA-256 ; TLS en espace utilisateur optionnel (sans activation de l'extraction de clés) ; `start_replication` envoie `START_REPLICATION` et traite jusqu'à `CopyBothResponse`, puis envoie et reçoit `XLogData`, `PrimaryKeepalive` et `StandbyStatusUpdate` ; `stream_mut` permet à d'autres commandes de réplication de réutiliser le même canal de trames.

## Points clés de la conception

Les tampons de lecture sont empruntés au `BufPool` : le premier bloc est fixe à 4 KiB ; lorsqu'une trame arrive en une ou deux lectures, elle est empruntée directement, sans copie par trame. Les trames dépassant la limite du pool de 64 KiB basculent sur un tampon tas, dont la capacité est doublée par rapport à la taille courante, le coût de lecture étant amorti en O(n) ; après consommation complète, un tampon dépassant 4 blocs de lecture est libéré, les tampons d'écriture sont restitués immédiatement après le flush, et les connexions inactives n'occupent aucun tampon en espace utilisateur.

Le côté écriture accumule par lots de trames. Lorsque le lot dépasse la capacité du premier segment, un second segment est ouvert, sans recopier le premier dans un tampon plus grand ; le flush passe les deux segments à un `writev` unique via `hio_buf::IoPair`, si bien qu'une réponse en pipeline ne produit en général qu'un seul appel système.

La configuration TLS est détenue par rustls via un `Arc`, qui constitue la seule frontière de partage de ce crate ; après établissement de la connexion, chaque cœur ne conserve que `Rc<TlsAcceptor>` et `Rc<BufPool>`.

Une demande d'annulation peut atterrir sur n'importe quel cœur ; le `CancelHub` sélectionne la boîte de réception uniquement par pid, sans introduire de verrou ; le cœur cible effectue une comparaison en temps constant pour valider le MAC de 16 octets ou la clé dérivée, et ce n'est qu'après validation que l'`AbortSource` du cœur concerné notifie la session.

Le TLS direct utilise `MSG_PEEK` pour sonder un seul octet, sans consommer la file de réception ; la poignée de main, l'authentification et la copie des trames partagent tous le même ensemble de `PgStream` et le pool de tampons par cœur.
