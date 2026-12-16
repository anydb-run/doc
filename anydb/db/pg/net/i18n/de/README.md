# anydb_pg_net

Die Netzwerkzugriffsschicht von anydb: Jeder hio-Worker-Kern lauscht unabhängig über TCP- und Unix-Domain-Sockets, schließt die PostgreSQL-Startverhandlung sowie das TLS-Upgrade ab und stellt wiederverwendbare, gerahmte Streams, kernübergreifende Abbruchweiterleitung sowie einen sanften Herunterfahrmechanismus bereit.

Eine Single-Core-Laufzeitumgebung, die auf [hio](https://atomgit.com/net3/hio) basiert; Hot-Pfade teilen keinen Zustand zwischen Threads. Der Herunterfahrvorgang wird durch Signalüberwachung und eine Nullpuffer-Broadcast-Schließung gesteuert – ohne periodisches Polling.

## Funktionen

- Jeder Kern lauscht über dieselbe TCP-Adresse mittels `bind_reused`; der Kernel verteilt eingehende Verbindungen auf die kernspezifischen Warteschlangen. Dieselbe Schnittstelle unterstützt auch lokale Sockets im Format `/tmp/.s.PGSQL.<port>`.
- Das Startpaket akzeptiert jede Minor-Version der Major-Version 3; Minor-Versionen über 3.2 werden zur Fallback-Verhandlung an den Server weitergeleitet, der `NegotiateProtocolVersion` sendet. Die Transportschicht lehnt frühe Versionen nicht ab.
- `SSLRequest` wird in-place auf [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) hochgerüstet; Verbindungen teilen sich den pro-Kern-Pufferpool `NetCore::shared_pool()`.
- Wenn das erste Byte `0x16` ist, ist direktes TLS (`sslnegotiation=direct`) aktiv: Zuerst wird ein Blick in den Puffer geworfen, damit die Bytes in der Kernel-Empfangswarteschlange verbleiben; die TLS-Schicht liest ClientHello direkt, ohne Präfix-Zusammenfügen oder Warten auf `SSLRequest`.
- Bei aktivierter `tls`-Funktion von `hio` läuft der Datenverkehr über kTLS: Nach Abschluss des Handshakes werden die Verkehrsschlüssel an den Kernel übergeben und der TLS-Zustand im Benutzerbereich auf Null gesetzt; vom Kernel an Record-Grenzen (Peer-`close_notify`) gemeldete `-EIO`-Fehler werden zu einem sauberen EOF normalisiert.
- `NetCfg::tls_mode` bietet `Disabled`, `Allow` und `Require`: Ist kein Zertifikat konfiguriert, wird `Allow` auf `Disabled` herabgestuft, wodurch ein Start ohne Zertifikat ermöglicht wird; `Require` gibt bei einer Klartext-`StartupMessage` den SQLSTATE `28000` zurück.
- TLS-Zertifikate können pro Kern über `TlsAcceptorSlot` hot-swapped werden; SIGHUP löst ein erneutes Einlesen der Datei aus, während laufende Handshakes mit dem alten Zertifikat fortgesetzt werden.
- `PgStream` entleiht bei der ersten Leseoperation einen 4-KiB-Block aus dem Pufferpool; normale Frames werden nicht kopiert. Im Leerlauf werden keine Lese- oder Schreibpuffer gehalten; die Leerlaufwarteschlange umschließt lediglich `AsyncReadable::readable()`, und ein Timeout bricht einen laufenden `io.read` nicht ab.
- Sowohl Klartext- als auch kTLS-Verbindungen können über `into_idle` in den `IdleState` überführt und in `hio::idle::IdleTcpSet` geparkt werden; `from_idle` setzt nachfolgende Lesevorgänge fort und gibt `WouldBlock` zurück, sofern noch gepufferte Bytes vorhanden sind. Die erste Klartext-Leseoperation läuft über `recv_managed()`.
- `CancelHub` leitet `CancelReq` an den Core der Sitzung über `pid % core_cnt` weiter; `CancelRegistry` speichert lediglich eine 16-Byte-Schlüssel-MAC, und `derive_cancel_secret` leitet Schlüssel zustandslos aus `pid`, Verbindungs-Generation und Protokollversion ab.
- `Shutdown` wird durch `watch_shutdown_with` und den `hio::chan`-Schließ-Broadcast geweckt; `wait()` verwendet kein Polling-Intervall.
- Der Client vereinheitlicht das Dialen von `connect_tcp` (Happy Eyeballs v2) und `connect_uds`; `PgReplClient` stellt ausgehende logische Replikationsverbindungen bereit.

## Verwendung

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Gibt jeden Protokollrahmen nach dem Startup-Paket per Echo zurück.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Schreibt sofort zurück, wenn keine Lesevorgänge anstehen, um verzögerte ACKs zu vermeiden.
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

Für Multi-Core-Runtimes verwenden Sie `#[hio::main(core_cnt = 2, mode = "each")]`; jeder Core führt dieselbe Bind-Logik aus, um die Adresse zu teilen. Siehe `examples/echo.rs` für ein vollständiges Beispiel.

## API

### Lauschen

- `Listener::bind_tcp`: bindet TCP über `bind_reused` ein; mehrere Cores können dieselbe Adresse belegen.
- `Listener::bind_uds`: bindet einen Unix-Domain-Socket; `uds_path(port)` liefert den PostgreSQL-Standardpfad.
- `Listener::accept`: nimmt eine Verbindung an und schließt bei Bedarf die `SSLRequest`/TLS-Verhandlung ab; gibt `Incoming::Conn` oder `Incoming::Cancel` zurück.
- `Listener::serve`: verarbeitet jede Sitzung inline; gleichzeitige Sitzungen werden einheitlich an `anydb_net::CoreServer` weitergeleitet.
- `NetCfg`: konfiguriert Frame-Kanäle, TLS, `TlsMode`, Cancel-Routing, Startup-Timeout und `TCP_NODELAY` (standardmäßig aktiviert); `tcp_defer_accept`, `keep_alive` und `tcp_user_timeout` werden auf `TCP_DEFER_ACCEPT`, `TCP_KEEP*` bzw. `TCP_USER_TIMEOUT` abgebildet, alle standardmäßig deaktiviert – unterstützt das Backend eine Option nicht, wird ein Debug-Protolleintrag geschrieben, ohne die Annahme von Verbindungen zu unterbrechen; `effective_tls_mode` berichtet über die tatsächlich geltende Erzwingungsrichtlinie.
- Listener setzen `SO_RCVBUF`/`SO_SNDBUF` nicht; die Empfangs- und Sendepuffer werden der automatischen Anpassung durch den Kernel überlassen.

### Sitzungen

- `Conn::read_startup`: liest das Startpaket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: typisierte Frame-E/A.
- `PgStream::buffered_in`: Anzahl der gepufferten, aber noch nicht verarbeiteten Anfragebytes.
- `PgStream::pending_out`: Anzahl der auf das Leeren wartenden Antwortbytes.
- `Conn::into_idle` / `Conn::from_idle`: Deshydratisierung und Wiederherstellung inaktiver Verbindungen; `PgStream::into_idle` gibt `Error::IdleWouldBlock` zurück, wenn sich noch Send- oder Empfangspuffer befinden.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Klartext, gemischter Modus und erzwungenes TLS; `Require` lehnt Klartext-Starts ab und wird auf `28000` abgebildet.
- `TlsSource::pem` / `der`: Zertifikatsquelle, unterstützt PEM-Dateien oder zur Laufzeit generierte DER-Dateien.
- `TlsAcceptorSlot::new` / `with_pool`: erstellt einen Akzeptor für diesen Core unter gemeinsamer Nutzung eines Pufferpools.
- `TlsAcceptorSlot::reload` / `install`: lädt das Zertifikat neu oder ersetzt es.
- `TlsAcceptorSlot::arm_reload`: automatische Hot-Erschließung bei SIGHUP.

### Abbruch und Herunterfahren

- `CancelReq`: ein POD fester Größe, das eine PID, die Schlüssellänge und einen 256-Byte-Schlüsselbuffer enthält; `new` validiert 4 bis 256 Bytes, `secret_slice` gibt das gültige Präfix zurück.
- `CancelHub::new`: erstellt für jeden Core eine sperrenfreie Eingangswarteschlange.
- `CancelHub::pid_for` / `owner_of` / `route`: weist eine vollständige `CancelReq` anhand der PID zu, lokalisiert sie und leitet sie weiter; `route_u32` ist mit älteren Aufrufen ohne Schlüssel kompatibel.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registriert eine Sitzung auf diesem Core mit zeitkonstanter Validierung; Einträge speichern nur einen 16-Byte-MAC; `register_u32` ist mit älteren Aufrufen kompatibel.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: leitet zustandslos einen `CancelKey` aus `pid`, `conn_epoch` und der Protokollversion ab; inaktive Sitzungen müssen keine Schlüssel speichern.
- `is_ktls_close_notify`: erkennt `EIO` an den Grenzen von kTLS-Datensätzen.
- `serve_cancel`: verarbeitet Abbruchanfragen auf dem Core, auf dem die Sitzung residiert; Validierungsfehler lösen keinen `AbortToken` aus.
- `Shutdown`: dupliziert die gemeinsame SIGINT/SIGTERM-Sperre und den Shutdown-Broadcast; `wait` blockiert ereignisgesteuert, `trigger` initiiert manuell.

### Client

- `connect_tcp`: Happy Eyeballs v2, löst zuerst den Hostnamen für Dual-Stack auf und schaltet dann Verbindungen abwechselnd ein.
- `connect_uds`: verbindet sich mit einem lokalen Socket.
- `dial`: wählt gleichmäßig basierend auf `Endpoint` aus.
- `ReplCfg`, `PgReplClient`: Startet mit `replication=database`, SCRAM-SHA-256-Authentifizierung, optionalem TLS im Benutzerbereich (ohne Schlüsselableitung); `start_replication` sendet `START_REPLICATION` und verarbeitet bis zu `CopyBothResponse`, anschließend werden `XLogData`, `PrimaryKeepalive` und `StandbyStatusUpdate` ausgetauscht; `stream_mut` ermöglicht anderen Replikationsbefehlen, denselben Frame-Kanal wiederzuverwenden.

## Design-Highlights

Lese-Puffer werden aus `BufPool` geliehen: Der erste Block ist auf 4 KiB festgelegt, und wenn ein Frame innerhalb eines oder zweier Lesevorgänge eintrifft, wird er direkt entlehnt, ohne pro Frame kopiert zu werden. Frames, die das 64-KiB-Limit des Pools überschreiten, greifen auf einen Heap-Puffer zurück, dessen Kapazität sich basierend auf der aktuellen Größe verdoppelt und bei dem Lesevorgänge amortisiert O(n) in Anspruch nehmen; nach vollständiger Verarbeitung werden Puffer mit mehr als 4 Leseblöcken freigegeben. Schreib-Puffer werden unmittelbar nach dem Flush zurückgegeben, und inaktive Verbindungen halten keine Puffer im Benutzerbereich.

Schreibvorgänge werden pro Frame gebündelt. Überschreitet ein Batch die Kapazität des ersten Segments, wird ein zweites Segment geöffnet, anstatt das gesamte erste Segment in einen größeren Puffer zu kopieren; der Flush übergibt beide Segmente über `hio_buf::IoPair` an einen einzigen `writev`, sodass gepipelinede Antworten in der Regel zu einem einzigen Systemaufruf führen.

TLS-Konfigurationen werden von rustls hinter einem `Arc` gehalten – die einzige gemeinsame Grenze in diesem Crate; nach der Verbindungsherstellung behält jeder Kern nur `Rc<TlsAcceptor>` und `Rc<BufPool>`.

Abbruchanfragen können auf beliebigem Kern eintreffen; `CancelHub` wählt eine Inbox allein anhand der PID aus, ohne Sperren einzuführen. Der Zielkern validiert einen 16-Byte-MAC oder abgeleiteten Schlüssel mittels konstantzeitiger Vergleichsoperation, und erst nach erfolgreicher Validierung benachrichtigt der `AbortSource` dieses Kerns die Sitzung.

Direktes TLS verwendet `MSG_PEEK`, um ein einzelnes Byte zu untersuchen, ohne die Empfangswarteschlange zu verbrauchen; Handshakes, Authentifizierung und Replikations-Frames nutzen alle denselben `PgStream` sowie den pro Kern zugewiesenen Pufferpool.
