# anydb_pg_net

Netzwerkzugriffsebene von anydb: Jeder hio-Worker-Kern lauscht unabhängig auf TCP- und Unix-Domain-Sockets, vollendet die PostgreSQL-Startverhandlung und das TLS-Upgrading und stellt wiederverwendbare gerahmte Streams, Abbruchroutings zwischen Kernen sowie einen Graceful Shutdown bereit.

Single-Core-Runtime auf Basis von [hio](https://atomgit.com/net3/hio); der Hot-Pfad teilt keinen Zustand zwischen Threads. Das Herunterfahren wird durch Signal-Abhörung und einen Nullpuffer-Schließungsbroadcast gesteuert – ohne periodisches Polling.

## Funktionen

- Jeder Kern lauscht über `bind_reused` auf dieselbe TCP-Adresse; der Kernel verteilt Verbindungen auf die Warteschlangen der jeweiligen Kerne. Dasselbe Interface unterstützt auch lokale Sockets der Form `/tmp/.s.PGSQL.<port>`.
- Das Startpaket akzeptiert jede Minor-Version der Major-Version 3; Minor-Versionen über 3.2 werden an den Server zur Rückfallsbehandlung übergeben, der anschließend `NegotiateProtocolVersion` sendet. Die Transportschicht lehnt nicht vorzeitig ab.
- `SSLRequest` löst ein In-Place-Upgrade zu [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) aus; Verbindungen teilen den Pufferpool `NetCore::shared_pool()` des jeweiligen Kernes.
- Beginnt der erste Byte mit `0x16`, handelt es sich um direktes TLS (`sslnegotiation=direct`): Zuerst per Peek lesen, damit diese Bytes im Kernel-Empfangspuffer verbleiben; die TLS-Ebene liest das ClientHello direkt, ohne Präfix-Konkattenierung oder Warten auf `SSLRequest`.
- Ist das `tls`-Feature von `hio` aktiviert, läuft der Traffic über kTLS: Nach Abschluss des Handshakes werden die Traffic-Keys an den Kernel übergeben und der User-Space-TLS-Zustand nullgesetzt; ein vom Kernel an Record-Grenzen (Peer `close_notify`) gemeldetes `-EIO` wird zu einem sauberen EOF normalisiert.
- `NetCfg::tls_mode` bietet `Disabled`, `Allow` und `Require`: Ohne konfiguriertes Zertifikat degradiert `Allow` zu `Disabled`, was einen Zero-Cert-Start ermöglicht; für eine Klartext-`StartupMessage` liefert `Require` SQLSTATE `28000`.
- TLS-Zertifikate werden pro Kern über `TlsAcceptorSlot` per Hot-Swap ausgetauscht; SIGHUP löst ein erneutes Einlesen der Dateien aus, während laufende Handshakes weiterhin das alte Zertifikat verwenden.
- `PgStream` leiht sich erst beim ersten Lesen einen 4-KiB-Block aus dem Pufferpool; gewöhnliche Frames werden nicht kopiert. Im Leerlauf werden keine Lese- oder Schreibpuffer gehalten; das Leerlauf-Warten kapselt lediglich `AsyncReadable::readable()`, und ein Timeout hebt ein laufendes `io.read` nicht auf.
- Sowohl Klartext- als auch kTLS-Verbindungen können über `into_idle` in einen `IdleState` überführt und in `hio::idle::IdleTcpSet` abgestellt werden; `from_idle` setzt nachfolgende Lesezugriffe fort und liefert `WouldBlock`, solange Bytes im Puffer verbleiben. Das erste Klartext-Lesen läuft über `recv_managed()`.
- `CancelHub` routet `CancelReq` über `pid % core_cnt` an den Sitzungskern; `CancelRegistry` speichert nur einen 16-Byte-Keyed-MAC, und `derive_cancel_secret` leitet den Schlüssel zustandslos aus `pid`, Verbindungsgeneration und Protokollversion ab.
- `Shutdown` wird durch `watch_shutdown_with` und den `hio::chan`-Schließungsbroadcast geweckt; `wait()` verwendet kein Polling-Intervall.
- Der Client vereinheitlicht die Dial-Logik für `connect_tcp` (Happy Eyeballs v2) und `connect_uds`; `PgReplClient` bereitstellt ausgehende logische Replikationsverbindungen.

## Nutzung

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
    // Unmittelbar zurückschreiben, wenn keine Daten zum Lesen anstehen, um verzögerte ACKs zu vermeiden.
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

Für eine Multi-Core-Runtime verwenden Sie `#[hio::main(core_cnt = 2, mode = "each")]`; jeder Kern führt dieselbe Bindungslogik aus, um die Adresse zu teilen. Ein vollständiges Beispiel finden Sie in `examples/echo.rs`.

## API

### Lauschen

- `Listener::bind_tcp`: Bindet TCP über `bind_reused`; mehrere Kerne können dieselbe Adresse binden.
- `Listener::bind_uds`: Bindet einen Unix-Domain-Socket; `uds_path(port)` erzeugt den PostgreSQL-Standardpfad.
- `Listener::accept`: nimmt eine Verbindung an und schließt bei Bedarf die `SSLRequest`/TLS-Verhandlung ab; gibt `Incoming::Conn` oder `Incoming::Cancel` zurück.
- `Listener::serve`: Bearbeitet Sitzungen sequenziell; parallele Sitzungen werden einheitlich an `anydb_net::CoreServer` delegiert.
- `NetCfg`: Konfiguration des Frame-Kanals, TLS, `TlsMode`, Abbruchroutings, Start-Timeout und `TCP_NODELAY` (standardmäßig aktiviert); `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` entsprechen `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT` und sind standardmäßig alle deaktiviert – unterstützt der Backend-Modus eine Option nicht, wird lediglich ein Debug-Log geschrieben, ohne die Annahme von Verbindungen zu unterbrechen; `effective_tls_mode` meldet die tatsächlich wirksame Strategie.
- Das Listener setzt keine `SO_RCVBUF`/`SO_SNDBUF`; Empfangs- und Sendepuffer werden der Kernel-Autotuning überlassen.

### Sitzungen

- `Conn::read_startup`: Liest das Startpaket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O mit typisierten Frames.
- `PgStream::buffered_in`: Anzahl der gepufferten, aber noch nicht verarbeiteten Request-Bytes.
- `PgStream::pending_out`: Anzahl der auf ein Flush wartenden Response-Bytes.
- `Conn::into_idle` / `Conn::from_idle`: Extrahiert und stellt den Leerlaufzustand einer Verbindung wieder her; wenn in den Send- oder Empfangspuffer noch Restdaten verbleiben, liefert `PgStream::into_idle` `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: Klartext, gemischt und erzwungenes TLS; `Require` lehnt einen Klartext-Start ab und wird auf `28000` abgebildet.
- `TlsSource::pem` / `der`: Zertifikatsquelle, unterstützt PEM-Dateien oder zur Laufzeit generierte DER-Dateien.
- `TlsAcceptorSlot::new` / `with_pool`: Erzeugt einen TLS-Akzeptor für diesen Kern und teilt die Pufferpools.
- `TlsAcceptorSlot::reload` / `install`: Lädt Zertifikate neu oder ersetzt sie.
- `TlsAcceptorSlot::arm_reload`: Führt bei SIGHUP automatisch einen Heißwechsel durch.

### Abbrechen und Schließen

- `CancelReq`: POD fester Größe mit pid, Schlüsselänge und 256-Byte-Schlüsselbuffer; `new` validiert 4 bis 256 Byte, `secret_slice` liefert das gültige Präfix.
- `CancelHub::new`: Erzeugt einen lockfreien Posteingang pro Kern.
- `CancelHub::pid_for` / `owner_of` / `route`: Weist per pid zu, lokalisiert und routet vollständige `CancelReq`-Instanzen; `route_u32` ist abwärtskompatibel mit älteren Nullschlüssel-Aufrufen.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Registriert die Sitzung auf diesem Kern mit konstanter Zeitprüfung; Einträge speichern nur einen 16-Byte-MAC; `register_u32` ist abwärtskompatibel mit älteren Aufrufen.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: leitet zustandslos einen `CancelKey` aus `pid`, `conn_epoch` und Protokollversion ab; inaktive Sitzungen erfordern keine Schlüsselablage.
- `is_ktls_close_notify`: Erkennt `EIO` an kTLS-Aufzeichnungsgrenzen.
- `serve_cancel`: Bearbeitet Abbruchanfragen auf dem Kern der betreffenden Sitzung; ein fehlgeschlagener Check löst keinen `AbortToken` aus.
- `Shutdown`: Klonen des gemeinsamen SIGINT/SIGTERM-Latches und des Shutdown-Broadcasts; `wait` blockiert ereignisgesteuert, `trigger` löst manuell aus.

### Client

- `connect_tcp`: Happy Eybballs v2 – zuerst werden Hostnamen aufgelöst (Dual-Stack-Unterstützung), dann werden Verbindungen abwechselnd aufgebaut.
- `connect_uds`: Verbindung zu einem lokalen Socket.
- `dial`: Gleichmäßige Auswahl auf Basis von `Endpoint`.
- `ReplCfg`, `PgReplClient`: Start mit `replication=database`, SCRAM-SHA-256-Authentifizierung, optionales User-Space-TLS (ohne Key-Extraction); `start_replication` sendet `START_REPLICATION` und konsumiert bis `CopyBothResponse`, danach werden `XLogData`, `PrimaryKeepalive` und `StandbyStatusUpdate` ausgetauscht; `stream_mut` ermöglicht es anderen Replikationsbefehlen, denselben Frame-Kanal zu wiederverwenden.

## Design-Highlights

Lesepuffer werden aus `BufPool` geliehen: Der erste Block ist fest auf 4 KiB; erreicht ein Frame innerhalb von ein bis zwei Lesevorgängen den Puffer, wird er direkt ausgeliehen, ohne pro-Frame-Kopieren. Frames, die die 64-KiB-Poolgrenze überschreiten, fallen auf Heap-Puffer zurück; die Kapazität verdoppelt sich basierend auf der aktuellen Größe, die amortisierte Lese-Komplexität beträgt O(n); nach vollständiger Konsumierung werden Puffer mit mehr als 4 Leseblöcken freigegeben. Schreibpuffer werden unmittelbar nach dem Flush zurückgegeben; inaktive Verbindungen halten keine User-Space-Puffer.

Schreiben erfolgt in Frame-Batches. Überschreitet ein Batch die Kapazität des ersten Segments, wird ein zweites Segment geöffnet, statt das erste Segment in einen größeren Puffer zu kopieren; der Flush übergibt beide Segmente über `hio_buf::IoPair` an einen einzelnen `writev`-Aufruf, sodass Pipeline-Antworten in der Regel nur einen Systemaufruf benötigen.

Die TLS-Konfiguration wird von rustls per `Arc` gehalten – die einzige geteilte Grenze in diesem crate; nach dem Verbindungsaufbau hält jeder Kern nur `Rc<TlsAcceptor>` und `Rc<BufPool>`.

Abbruchanfragen können auf beliebigen Kernen eintreffen; `CancelHub` wählt den Posteingang allein anhand der pid und führt keine Sperrmechanismen ein. Der Zielkern validiert den 16-Byte-MAC oder den abgeleiteten Schlüssel per konstantem Zeitvergleich und benachrichtigt die Sitzung ausschließlich über dessen `AbortSource` nach erfolgreicher Validierung.

Direktes TLS nutzt `MSG_PEEK`, um ein einzelnes Byte zu sondieren, ohne die Empfangsqueue zu verbrauchen; Handshake, Authentifizierung und Replikationsframes verwenden denselben `PgStream` sowie den pro-Kern-Pufferpool.
