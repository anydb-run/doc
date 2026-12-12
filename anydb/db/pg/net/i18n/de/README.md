# anydb_pg_net

Die Netzwerkschicht von anydb: Jeder hio-Arbeitskern überwacht unabhängig TCP- und Unix-Domain-Sockets, führt die PostgreSQL-Startverhandlung und das TLS-Upgrade durch und stellt wiederverwendbare gerahmte Streams, kernübergreifende Abbruchrouten sowie einen sauberen Herunterfahrmodus bereit.

Laufzeitumgebung auf Einzelkernbasis auf [hio](https://atomgit.com/net3/hio) – im Hotpath wird kein Zustand über Threads hinweg geteilt. Der Herunterfahrvorgang wird durch Signal-Watching und einen Nullpuffer-Schließ-Broadcast gesteuert, ohne zeitgesteuertes Polling.

## Funktionen

- Jeder Kern überwacht dieselbe TCP-Adresse mit `bind_reused`, wobei der Kernel die Verbindungen auf die jeweiligen Kernwarteschlangen verteilt; dieselbe Schnittstelle unterstützt auch lokale Sockets im Format `/tmp/.s.PGSQL.<port>`.
- Das Startpaket akzeptiert beliebige Subversionen der Hauptversion 3; Subversionen höher als 3.2 werden an den Server zur Fallback-Verarbeitung übergeben, der `NegotiateProtocolVersion` sendet – die Transportschicht lehnt dies nicht vorzeitig ab.
- `SSLRequest` wird in-place auf [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) hochgerüstet; die Verbindung teilt sich den Pufferpool `NetCore::shared_pool()` des jeweiligen Kerns.
- Ist das erste Byte `0x16`, wird dies als direktes TLS (`sslnegotiation=direct`) behandelt: Zuerst erfolgt eine Peek-Sondierung, wobei die Bytes in der Empfangswarteschlange des Kernels verbleiben; die TLS-Schicht liest ClientHello direkt, ohne ein Präfix zusammenzufügen oder auf `SSLRequest` zu warten.
- Nach Aktivierung der `tls`-Feature von `hio` wird kTLS verwendet: Nach Abschluss des Handshakes werden die Verkehrsverschlüsselungsschlüssel an den Kernel übergeben, sodass der TLS-Zustand im User-Space auf null gesetzt wird; vom Kernel an Record-Grenzen gemeldete `-EIO` (Remote-`close_notify`) wird als normales EOF normalisiert.
- `NetCfg::tls_mode` bietet `Disabled`, `Allow` und `Require`: Ohne konfiguriertes Zertifikat fällt `Allow` auf `Disabled` zurück, sodass ein Start ohne Zertifikate möglich ist; `Require` liefert für unverschlüsselte `StartupMessage` den SQLSTATE `28000` zurück.
- TLS-Zertifikate werden pro Kern per Hot-Swap über `TlsAcceptorSlot` ausgetauscht; SIGHUP löst ein erneutes Einlesen der Dateien aus, während laufende Handshakes das alte Zertifikat weiterhin verwenden.
- `PgStream` leiht sich erst beim ersten Lesen einen 4-KiB-Block aus dem Pufferpool; normale Frames werden nicht kopiert. Im Leerzustand werden keine Lese- oder Schreibpuffer gehalten. Die Leerlaufwartung kapselt ausschließlich `AsyncReadable::readable()`; ein Timeout bricht einen laufenden `io.read` nicht ab.
- Klartext- und kTLS-Verbindungen können per `into_idle` in den `IdleState` dehydriert und in `hio::idle::IdleTcpSet` eingeparkt werden. `from_idle` setzt das nachfolgende Lesen fort; solange noch Pufferbytes vorhanden sind, wird `WouldBlock` zurückgegeben. Das erste Lesen im Klartext erfolgt über `recv_managed()`.
- `CancelHub` leitet `CancelReq` anhand von `pid % core_cnt` an den Kern weiter, auf dem die Sitzung läuft. `CancelRegistry` speichert lediglich einen 16-Byte-Keyed-MAC; `derive_cancel_secret` kann den Schlüssel zustandslos anhand von `pid`, Verbindungsgeneration und Protokollversion ableiten.
- `Shutdown` wird durch `watch_shutdown_with` und den `hio::chan`-Shutdown-Broadcast geweckt; `wait()` verwendet kein Polling-Intervall.
- Der Client nutzt einheitlich `connect_tcp` (Happy Eyeballs v2) und `connect_uds` für den Verbindungsaufbau; `PgReplClient` stellt eine ausgehende logische Replikationsverbindung bereit.

## Verwendung

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Jede Protokollnachricht nach dem Startup-Paket zurückspiegeln.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Wenn keine ausstehende Leseanfrage vorliegt, sofort zurückschreiben, um verzögerte ACKs zu vermeiden.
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

Im Mehrkernbetrieb `#[hio::main(core_cnt = 2, mode = "each")]` verwenden; jeder Kern führt dieselbe Bindungslogik aus, sodass Adressen wiederverwendet werden können. Ein vollständiges Beispiel findet sich in `examples/echo.rs`.

## Schnittstellen

### Listener

- `Listener::bind_tcp`: `bind_reused` bindet TCP; mehrere Kerne können dieselbe Adresse binden.
- `Listener::bind_uds`: Bindet einen Unix-Domain-Socket; `uds_path(port)` liefert den Standardpfad von PostgreSQL.
- `Listener::accept`: Nimmt Verbindungen entgegen und führt bei Bedarf die `SSLRequest`-/TLS-Verhandlung durch; gibt `Incoming::Conn` oder `Incoming::Cancel` zurück.
- `Listener::serve`: Verarbeitet jede Sitzung inline; gleichzeitige Sitzungen werden einheitlich von `anydb_net::CoreServer` geplant.
- `NetCfg`: Konfiguriert den Frame-Kanal, TLS, `TlsMode`, Abbruch-Routing, Start-Timeout und `TCP_NODELAY` (standardmäßig aktiviert). `tcp_defer_accept`, `keep_alive` und `tcp_user_timeout` entsprechen jeweils `TCP_DEFER_ACCEPT`, `TCP_KEEP*` und `TCP_USER_TIMEOUT`; sie sind standardmäßig deaktiviert. Stützt das Backend die Option nicht, wird lediglich ein Debug-Protokoll geschrieben, ohne die Annahme abzubrechen. `effective_tls_mode` liefert die tatsächlich angewendete Strategie.
- Der Listener setzt weder `SO_RCVBUF` noch `SO_SNDBUF`; die Lese- und Schreibpuffer werden der automatischen Kernel-Optimierung überlassen.

### Sitzungen

- `Conn::read_startup`: Liest das Startup-Paket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: Typsichere Frame-Lese- und Schreibvorgänge.
- `PgStream::buffered_in`: Anzahl der gepufferten, aber noch nicht verarbeiteten Anfrage-Bytes.
- `PgStream::pending_out`: Anzahl der auf den Flush wartenden Antwort-Bytes.
- `Conn::into_idle` / `Conn::from_idle`: Dehydrieren und Wiederherstellen von Leerlauf-Verbindungen. `PgStream::into_idle` gibt `Error::IdleWouldBlock` zurück, solange noch Lese- oder Schreibpuffer belegt sind.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Klartext, gemischter Modus und erzwungenes TLS. `Require` lehnt Klartext-Starts ab und mappt `28000`.
- `TlsSource::pem` / `der`: Zertifikatsquelle, unterstützt PEM-Dateien oder zur Laufzeit generierte DER.
- `TlsAcceptorSlot::new` / `with_pool`: Einen Acceptor für diesen Kern erstellen und einen gemeinsamen Pufferpool verwenden.
- `TlsAcceptorSlot::reload` / `install`: Zertifikat erneut einlesen oder ersetzen.
- `TlsAcceptorSlot::arm_reload`: Automatischer Hotswap bei SIGHUP.

### Abbrechen und Herunterfahren

- `CancelReq`: POD mit fester Länge, enthält pid, Schlüssellänge und einen 256-Byte-Schlüsselbuffer; `new` validiert 4 bis 256 Bytes, `secret_slice` verwendet das gültige Präfix.
- `CancelHub::new`: Für jeden Kern eine sperrenfreie Eingangswarteschlange erstellen.
- `CancelHub::pid_for` / `owner_of` / `route`: `CancelReq` vollständig anhand der pid zuweisen, lokalisieren und routen; `route_u32` ist mit alten Aufrufen ohne Schlüssel kompatibel.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Registrierung der Sitzung auf diesem Kern und konstantzeitige Validierung; Einträge speichern nur einen 16-Byte-MAC; `register_u32` ist mit alten Aufrufen kompatibel.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Zustandslose Ableitung eines `CancelKey` anhand von `pid`, `conn_epoch` und Protokollversion; für inaktive Sitzungen müssen keine Schlüssel gespeichert werden.
- `is_ktls_close_notify`: Erkennt `EIO` an kTLS-Datensatzgrenzen.
- `serve_cancel`: Abbruchanfragen auf dem Kern der jeweiligen Sitzung verarbeiten; eine fehlgeschlagene Validierung löst keinen `AbortToken` aus.
- `Shutdown`: Klonen der gemeinsam genutzten SIGINT/SIGTERM-Sperren und des Schließ-Broadcasts; `wait` wartet ereignisgesteuert, `trigger` löst den Vorgang manuell aus.

### Client

- `connect_tcp`: Happy Eyeballs v2; der Name wird zunächst für beide IP-Stacks aufgelöst, anschließend erfolgt ein alternierender Wettlauf.
- `connect_uds`: Verbindungsaufbau über einen lokalen Socket.
- `dial`: Einheitliche Auswahl anhand von `Endpoint`.
- `ReplCfg`, `PgReplClient`: Mit `replication=database` starten und SCRAM-SHA-256 authentifizieren; optional TLS im Benutzermodus (ohne Schleüsselextraktion); `start_replication` sendet `START_REPLICATION` und verarbeitet bis zu `CopyBothResponse`, anschließend werden `XLogData`, `PrimaryKeepalive` und `StandbyStatusUpdate` gesendet und empfangen; `stream_mut` ermöglicht anderen Replikationsbefehlen, denselben Rahmenkanal wiederzuverwenden.

## Wichtige Designaspekte

Lesebuffer werden aus `BufPool` gemietet: Der erste Block ist fest 4 KiB groß; wenn ein Rahmen innerhalb eines oder zwei Lesevorgänge eintrifft, wird er direkt entlehnt, sodass keine rahmenweisen Kopien anfallen. Rahmen, die die Pool-Obergrenze von 64 KiB überschreiten, fallen auf einen Heap-Buffer zurück, dessen Kapazität entsprechend der aktuellen Größe verdoppelt wird; das Lesen erfolgt amortisiert in O(n). Nach vollständiger Verarbeitung werden Buffer, die mehr als vier Leseblöcke belegen, freigegeben; Schreibbuffer werden unmittelbar nach dem Flush zurückgegeben, und inaktive Verbindungen belegen keine Buffer im Benutzermodus.

Auf der Schreibseite werden Daten rahmenweise gesammelt. Überschreitet ein Batch die Kapazität des ersten Abschnitts, wird ein zweiter Abschnitt eröffnet, ohne den gesamten ersten Abschnitt in einen größeren Buffer zu kopieren; beim Flush übergibt `hio_buf::IoPair` beide Abschnitte in einem einzigen `writev`, sodass für Pipeline-Antworten üblicherweise nur ein Systemaufruf anfällt.

Die TLS-Konfiguration wird von rustls mittels `Arc` gehalten; dies ist die einzige gemeinsam genutzte Grenze dieses Crates. Nach der Verbindungsherstellung behält jeder Kern nur `Rc<TlsAcceptor>` und `Rc<BufPool>`.

Abbruchanfragen können auf beliebige Kerne treffen. `CancelHub` wählt die Eingangswarteschlange ausschließlich anhand der pid aus, ohne Sperren einzuführen. Der Zielkern validiert einen 16-Byte-MAC oder einen abgeleit

Direkter TLS-Einsatz mit `MSG_PEEK` sondert nur ein Byte, ohne die Empfangswarteschlange zu verbrauchen; Handshake, Authentifizierung und Replikationsframes nutzen alle denselben `PgStream` sowie den pro-Kern-Pufferpool.
