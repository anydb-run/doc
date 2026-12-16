# anydb_pg_net

Couche d'accès réseau d'anydb : chaque cœur de travail hio écoute indépendamment sur les sockets TCP et de domaine Unix, finalise la négociation de démarrage de PostgreSQL et la mise à niveau TLS, et fournit des flux encadrés réutilisables, un routage d'annulation inter-cœurs ainsi qu'une fermeture progressive.

Environnement d'exécution monocœur basé sur [hio](https://atomgit.com/net3/hio) ; les chemins critiques ne partagent aucun état entre les threads. La fermeture est pilotée par des surveillances de signaux et une diffusion de fermeture à tampon nul — sans sondage périodique.

## Fonctionnalités

- Chaque cœur écoute sur la même adresse TCP via `bind_reused` ; le noyau répartit les connexions entre les files d'attente propres à chaque cœur. La même interface prend également en charge les sockets locaux au format `/tmp/.s.PGSQL.<port>`.
- Le paquet de démarrage accepte toute version mineure de la version majeure 3 ; les versions mineures supérieures à 3.2 sont transmises au serveur pour une tentative de repli, qui envoie `NegotiateProtocolVersion`. La couche de transport ne rejette pas prématurément.
- `SSLRequest` est mis à niveau sur place vers [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ; les connexions partagent le pool de tampons `NetCore::shared_pool()` propre à chaque cœur.
- Lorsque le premier octet est `0x16`, le TLS direct (`sslnegotiation=direct`) est actif : on effectue d'abord une inspection pour que les octets restent dans la file de réception du noyau ; la couche TLS lit directement le ClientHello sans concaténation de préfixe ni attente de `SSLRequest`.
- Avec la fonctionnalité `tls` de `hio` activée, le trafic passe par kTLS : une fois la poignée de main terminée, les clés de trafic sont transmises au noyau et l'état TLS en espace utilisateur est remis à zéro ; les erreurs `-EIO` signalées par le noyau aux limites d'enregistrements (`close_notify` du pair) sont normalisées en un EOF propre.
- `NetCfg::tls_mode` propose `Disabled`, `Allow` et `Require` : lorsqu'aucun certificat n'est configuré, `Allow` rétrograde en `Disabled`, permettant un démarrage sans certificat ; `Require` renvoie l'état SQL `28000` pour un `StartupMessage` en clair.
- Les certificats TLS sont échangés à chaud par cœur via `TlsAcceptorSlot` ; SIGHUP déclenche une relecture des fichiers, tandis que les poignées de main en cours se poursuivent avec l'ancien certificat.
- `PgStream` n'emprunte un bloc de 4 Ko au pool de tampons que lors de la première lecture ; les trames normales ne sont pas copiées. Aucun tampon de lecture/écriture n'est conservé en mode inactif ; l'attente inactive n'enveloppe que `AsyncReadable::readable()`, et un dépassement de délai n'annule pas une opération `io.read` en cours.
- Les connexions en clair comme celles via kTLS peuvent être déshydratées vers `IdleState` via `into_idle` et mises en veille dans `hio::idle::IdleTcpSet` ; `from_idle` reprend les lectures ultérieures et renvoie `WouldBlock` lorsqu'il reste des octets en mémoire tampon. La première lecture en clair passe par `recv_managed()`.
- `CancelHub` achemine `CancelReq` vers le cœur de la session via `pid % core_cnt` ; `CancelRegistry` ne stocke qu'un MAC à clé de 16 octets, et `derive_cancel_secret` dérive les clés sans état à partir de `pid`, de la génération de connexion et de la version du protocole.
- `Shutdown` est réveillé par `watch_shutdown_with` et la diffusion de fermeture de `hio::chan` ; `wait()` n'utilise aucun intervalle de sondage.
- Le client unifie les appels de connexion `connect_tcp` (Happy Eyeballs v2) et `connect_uds` ; `PgReplClient` fournit des connexions de réplication logique sortantes.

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
    // Réécrit immédiatement lorsqu'aucune lecture n'est en attente, évitant ainsi un ACK retardé.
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

Pour les environnements d'exécution multicœurs, utilisez `#[hio::main(core_cnt = 2, mode = "each")]` ; chaque cœur exécute la même logique de liaison pour partager l'adresse. Consultez `examples/echo.rs` pour un exemple complet.

## API

### Écoute

- `Listener::bind_tcp` : lie TCP via `bind_reused` ; plusieurs cœurs peuvent lier la même adresse.
- `Listener::bind_uds` : lie un socket de domaine Unix ; `uds_path(port)` renvoie le chemin par défaut de PostgreSQL.
- `Listener::accept` : accepte une connexion et finalise la négociation `SSLRequest`/TLS si nécessaire, en renvoyant `Incoming::Conn` ou `Incoming::Cancel`.
- `Listener::serve` : traite chaque session en ligne ; les sessions simultanées sont uniformément dispatchées vers `anydb_net::CoreServer`.
- `NetCfg` : configure les canaux de trames, TLS, `TlsMode`, l'acheminement des annulations, le délai d'attente du démarrage et `TCP_NODELAY` (activé par défaut) ; `tcp_defer_accept`, `keep_alive` et `tcp_user_timeout` correspondent respectivement à `TCP_DEFER_ACCEPT`, `TCP_KEEP*` et `TCP_USER_TIMEOUT`, tous désactivés par défaut — si le backend ne prend pas en charge une option, un message de débogage est enregistré sans interrompre les acceptations ; `effective_tls_mode` indique la politique d'application effective.
- Les écouteurs ne définissent pas `SO_RCVBUF`/`SO_SNDBUF` ; les tampons de réception et d'envoi sont laissés au réglage automatique du noyau.

### Sessions

- `Conn::read_startup` : lit le paquet de démarrage.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown` : E/S de trames typées.
- `PgStream::buffered_in` : nombre d'octets de requête mis en tampon mais non encore consommés.
- `PgStream::pending_out` : nombre d'octets de réponse en attente de vidage.
- `Conn::into_idle` / `Conn::from_idle` : déshydratation et restauration des connexions inactives ; `PgStream::into_idle` renvoie `Error::IdleWouldBlock` lorsque des tampons d'envoi ou de réception sont encore présents.

### TLS

- `TlsMode::{Disabled, Allow, Require}` : TLS en texte clair, mixte et imposé ; `Require` rejette le démarrage en texte clair et se traduit par `28000`.
- `TlsSource::pem` / `der` : source du certificat, prenant en charge les fichiers PEM ou les DER générés à l'exécution.
- `TlsAcceptorSlot::new` / `with_pool` : crée un accepteur pour ce cœur, en partageant un pool de tampons.
- `TlsAcceptorSlot::reload` / `install` : recharge ou remplace le certificat.
- `TlsAcceptorSlot::arm_reload` : remplacement à chaud automatique sur SIGHUP.

### Annulation et arrêt

- `CancelReq` : un POD de taille fixe transportant un pid, la longueur de la clé et un tampon de clé de 256 octets ; `new` valide de 4 à 256 octets, `secret_slice` renvoie le préfixe valide.
- `CancelHub::new` : crée une boîte de réception sans verrouillage pour chaque cœur.
- `CancelHub::pid_for` / `owner_of` / `route` : alloue, localise et achemine une `CancelReq` complète par pid ; `route_u32` est compatible avec les anciens appels à clé nulle.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)` : enregistre une session sur ce cœur avec une validation en temps constant ; les entrées ne stockent qu'un MAC de 16 octets ; `register_u32` est compatible avec les anciens appels.
- `CancelRegistry::register_derived` / `derive_cancel_secret` : dérive sans état une `CancelKey` à partir de `pid`, `conn_epoch` et de la version du protocole ; les sessions inactives n'ont pas besoin de stocker de clés.
- `is_ktls_close_notify` : détecte `EIO` aux limites des enregistrements kTLS.
- `serve_cancel` : traite les requêtes d'annulation sur le cœur où réside la session ; les échecs de validation ne déclenchent pas `AbortToken`.
- `Shutdown` : clone le verrou partagé SIGINT/SIGTERM et la diffusion d'arrêt ; `wait` bloque de manière événementielle, `trigger` l'initie manuellement.

### Client

- `connect_tcp` : Happy Eyeballs v2, résout d'abord le nom d'hôte pour la double pile, puis intercale les connexions.
- `connect_uds` : se connecte à un socket local.
- `dial` : sélectionne uniformément en fonction de `Endpoint`.
- `ReplCfg`, `PgReplClient` : démarrer avec `replication=database`, authentification SCRAM-SHA-256, TLS optionnel en espace utilisateur (sans extraction de clés) ; `start_replication` envoie `START_REPLICATION` et consomme jusqu'à `CopyBothResponse`, puis échange `XLogData`, `PrimaryKeepalive` et `StandbyStatusUpdate` ; `stream_mut` permet à d'autres commandes de réplication de réutiliser le même canal de trames.

## Points clés de la conception

Les tampons de lecture sont loués auprès de `BufPool` : le premier bloc est fixé à 4 KiB, et lorsqu'une trame arrive en une ou deux lectures, elle est empruntée directement sans copie par trame. Les trames dépassant la limite de 64 KiB du pool basculent vers un tampon sur le tas, dont la capacité double en fonction de la taille actuelle, les lectures étant effectuées en O(n) amorti ; une fois la consommation complète, les tampons dépassant 4 blocs de lecture sont libérés. Les tampons d'écriture sont restitués immédiatement après vidage, et les connexions inactives ne conservent aucun tampon en espace utilisateur.

Les écritures sont groupées par trame. Lorsqu'un lot dépasse la capacité du premier segment, un second segment est ouvert au lieu de copier l'intégralité du premier dans un tampon plus grand ; le vidage transmet les deux segments à un unique `writev` via `hio_buf::IoPair`, de sorte que les réponses pipelinées aboutissent généralement à un seul appel système.

Les configurations TLS sont conservées par rustls derrière un `Arc` — seule frontière partagée dans cette crate ; une fois la connexion établie, chaque cœur ne conserve que `Rc<TlsAcceptor>` et `Rc<BufPool>`.

Les requêtes d'annulation peuvent tomber sur n'importe quel cœur ; `CancelHub` sélectionne une boîte de réception uniquement par pid, sans introduire de verrous. Le cœur cible valide un MAC de 16 octets ou une clé dérivée par comparaison à temps constant, et ce n'est qu'après validation que l'`AbortSource` de ce cœur notifie la session.

Le TLS direct utilise `MSG_PEEK` pour sonder un seul octet sans consommer la file de réception ; les négociations, l'authentification et les trames de réplication réutilisent toutes le même `PgStream` et le même pool de tampons par cœur.
