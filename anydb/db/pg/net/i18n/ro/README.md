# anydb_pg_net

Stratul de acces la rețea al anydb: fiecare nucleu de lucru hio ascultă independent pe socket-uri TCP și de domeniu Unix, finalizează negocierea de pornire PostgreSQL și upgrade-ul TLS și oferă fluxuri reutilizabile cu cadru, rutare încrucișată a anulărilor între nuclee și închidere elegantă.

Un mediu de rulare cu un singur nucleu bazat pe [hio](https://atomgit.com/net3/hio); căile critice nu partajează nicio stare între fire. Închiderea este declanșată de monitorizarea semnalelor și de o difuzare de închidere cu buffer zero — fără interogări periodice.

## Caracteristici

- Fiecare nucleu ascultă pe aceeași adresă TCP prin `bind_reused`; nucleul distribuie conexiunile către cozile per-nucleu. Aceeași interfață suportă și socket-uri locale de forma `/tmp/.s.PGSQL.<port>`.
- Pachetul de pornire acceptă orice versiune minoră a versiunii majore 3; versiunile minore superioare lui 3.2 sunt transmise serverului pentru fallback, care trimite `NegotiateProtocolVersion`. Stratul de transport nu respinge conexiunile prematur.
- `SSLRequest` efectuează upgrade in-place la [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); conexiunile partajează grupul de buffer-uri `NetCore::shared_pool()` per-nucleu.
- Când primul octet este `0x16`, TLS direct (`sslnegotiation=direct`) este activ: se face o anticipare pentru ca octeții să rămână în coada de primire a nucleului; stratul TLS citește ClientHello direct, fără concatenarea prefixului sau așteptarea `SSLRequest`.
- Când funcția `tls` din `hio` este activată, traficul trece prin kTLS: odată finalizat handshake-ul, cheile de trafic sunt transmise nucleului, iar starea TLS din spațiul utilizatorului este setată la zero; `-EIO` raportat de nucleu la limitele de înregistrări (`close_notify` de la partener) este normalizat într-un EOF curat.
- `NetCfg::tls_mode` oferă `Disabled`, `Allow` și `Require`: când nu este configurat niciun certificat, `Allow` se degradează la `Disabled`, permițând pornirea fără certificate; `Require` returnează SQLSTATE `28000` pentru un `StartupMessage` în text clar.
- Certificatele TLS sunt înlocuite dinamic per-nucleu prin `TlsAcceptorSlot`; SIGHUP declanșează reîncărcarea fișierului, în timp ce handshake-urile în curs continuă cu vechiul certificat.
- `PgStream` împrumută un bloc de 4 KiB din grupul de buffer-uri doar la prima citire; cadrele normale nu sunt copiate. Nu se păstrează buffer-uri de citire/scriere în stare de inactivitate; așteptarea în inactivitate înconjoară doar `AsyncReadable::readable()`, iar un timeout nu anulează un `io.read` în curs.
- Atât conexiunile în text clar, cât și cele kTLS pot fi deshidratate la `IdleState` prin `into_idle` și parcate în `hio::idle::IdleTcpSet`; `from_idle` reia citirile ulterioare și returnează `WouldBlock` când rămân octeți în buffer. Prima citire în text clar trece prin `recv_managed()`.
- `CancelHub` direcționează `CancelReq` către nucleul sesiunii prin `pid % core_cnt`; `CancelRegistry` stochează doar un MAC cu cheie de 16 octeți, iar `derive_cancel_secret` derivă cheile fără a păstra stare, pe baza `pid`, a generației de conexiune și a versiunii de protocol.
- `Shutdown` este activat de `watch_shutdown_with` și de difuzarea de închidere a `hio::chan`; `wait()` nu utilizează niciun interval de interogare.
- Clientul unifică dialing-ul `connect_tcp` (Happy Eyeballs v2) și `connect_uds`; `PgReplClient` oferă conexiuni de replicare logică în ieșire.

## Utilizare

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Răspunde cu fiecare cadru de protocol după pachetul de pornire.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Scrie înapoi imediat când nu există citiri în așteptare, evitând confirmarea (ACK) întârziată.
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

Pentru medii de rulare multi-core, utilizați `#[hio::main(core_cnt = 2, mode = "each")]`; fiecare nucleu execută aceeași logică de legare pentru a partaja adresa. Consultați `examples/echo.rs` pentru un exemplu complet.

## API

### Ascultare

- `Listener::bind_tcp`: leagă TCP prin `bind_reused`; mai multe nuclee pot lega aceeași adresă.
- `Listener::bind_uds`: leagă un socket de domeniu Unix; `uds_path(port)` returnează calea implicită PostgreSQL.
- `Listener::accept`: acceptă o conexiune și finalizează negocierea `SSLRequest`/TLS după caz, returnând `Incoming::Conn` sau `Incoming::Cancel`.
- `Listener::serve`: gestionează fiecare sesiune în mod inline; sesiunile concurente sunt distribuite uniform către `anydb_net::CoreServer`.
- `NetCfg`: configurează canalele de cadre, TLS, `TlsMode`, rutarea anulărilor, timeout-ul de pornire și `TCP_NODELAY` (activat implicit); `tcp_defer_accept`, `keep_alive` și `tcp_user_timeout` se mapează la `TCP_DEFER_ACCEPT`, `TCP_KEEP*` și, respectiv, `TCP_USER_TIMEOUT`, toate fiind dezactivate implicit — dacă backend-ul nu suportă o opțiune, se înregistrează un log de depanare fără a întrerupe acceptările; `effective_tls_mode` raportează politica efectivă de aplicare.
- Ascultătorii nu setează `SO_RCVBUF`/`SO_SNDBUF`; bufferele de primire și trimitere sunt lăsate la ajustarea automată a nucleului.

### Sesiuni

- `Conn::read_startup`: citește pachetul de pornire.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O pe cadre cu tipizare.
- `PgStream::buffered_in`: numărul de octeți de cerere bufferizați, dar neconsumați încă.
- `PgStream::pending_out`: numărul de octeți de răspuns care așteaptă flush.
- `Conn::into_idle` / `Conn::from_idle`: dezhidratează și restaurează conexiunile inactive; `PgStream::into_idle` returnează `Error::IdleWouldBlock` dacă bufferele de trimitere sau primire sunt încă prezente.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: text în clar, mixt și TLS impus; `Require` respinge pornirea în text clar și se mapează pe `28000`.
- `TlsSource::pem` / `der`: sursa certificatelor, cu suport pentru fișiere PEM sau DER generate la rulare.
- `TlsAcceptorSlot::new` / `with_pool`: creează un acceptor pentru acest nucleu, partajând un pool de buffere.
- `TlsAcceptorSlot::reload` / `install`: reîncarcă sau înlocuiește certificatul.
- `TlsAcceptorSlot::arm_reload`: înlocuire automată la cald la SIGHUP.

### Anulare și închidere

- `CancelReq`: un POD de dimensiune fixă care conține un pid, lungimea cheii și un buffer de cheie de 256 de octeți; `new` validează între 4 și 256 de octeți, `secret_slice` returnează prefixul valid.
- `CancelHub::new`: creează o căsuță poștală fără blocare pentru fiecare nucleu.
- `CancelHub::pid_for` / `owner_of` / `route`: alocă, localizează și direcționează un `CancelReq` complet pe baza pid-ului; `route_u32` este compatibil cu apelurile mai vechi cu cheie zero.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: înregistrează o sesiune pe acest nucleu cu validare în timp constant; intrările stochează doar un MAC de 16 octeți; `register_u32` este compatibil cu apelurile mai vechi.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: derivă fără stare un `CancelKey` din `pid`, `conn_epoch` și versiunea protocolului; sesiunile inactive nu necesită stocarea cheilor.
- `is_ktls_close_notify`: detectează `EIO` la limitele înregistrărilor kTLS.
- `serve_cancel`: procesează cererile de anulare pe nucleul unde se află sesiunea; eșecurile de validare nu declanșează `AbortToken`.
- `Shutdown`: clonează indicatorul partajat SIGINT/SIGTERM și difuzarea de închidere; `wait` blochează pe bază de evenimente, `trigger` inițiază manual.

### Client

- `connect_tcp`: Happy Eyeballs v2, rezolvă mai întâi numele de gazdă pentru stivă duală, apoi intercalează conexiunile.
- `connect_uds`: se conectează la un socket local.
- `dial`: selectează uniform pe baza `Endpoint`.
- `ReplCfg`, `PgReplClient`: pornește cu `replication=database`, autentificare SCRAM-SHA-256, TLS opțional în spațiul utilizatorului (fără extragerea cheii); `start_replication` trimite `START_REPLICATION` și consumă până la `CopyBothResponse`, apoi schimbă `XLogData`, `PrimaryKeepalive` și `StandbyStatusUpdate`; `stream_mut` permite altor comenzi de replicare să reutilizeze același canal de cadre.

## Puncte cheie de design

Buferii de citire sunt împrumutați din `BufPool`: primul bloc este fixat la 4 KiB, iar când o cadru ajunge într-una sau două citiri, este împrumutată direct, fără copiere pe cadru. Cadrele care depășesc limita de 64 KiB a pool-ului revin la un bufer de heap, cu capacitate dublată în funcție de dimensiunea curentă, iar citirile au complexitate amortizată O(n); după consumare completă, buferii care depășesc 4 blocuri de citire sunt eliberate. Buferii de scriere sunt returnați imediat după flush, iar conexiunile inactive nu păstrează buferii în spațiul utilizatorului.

Scrierile sunt grupate pe cadru. Când un lot depășește capacitatea primului segment, se deschide un al doilea segment în loc să se copieze întregul prim segment într-un bufer mai mare; flush-ul transmite ambele segmente către un singur apel `writev` prin `hio_buf::IoPair`, astfel încât răspunsurile în lanț produc de obicei o singură apelare de sistem.

Configurațiile TLS sunt ținute de rustls în spatele unui `Arc` – singura limită partajată din acest crate; după stabilirea unei conexiuni, fiecare fir de execuție reține doar `Rc<TlsAcceptor>` și `Rc<BufPool>`.

Cererile de anulare pot ajunge pe orice fir de execuție; `CancelHub` alege o cutie poștală exclusiv după pid, fără a introduce blocaje. Firul Țintă validează un MAC de 16 octeți sau cheia derivată prin comparație în timp constant, iar abia după validare `AbortSource` din acest fir notifică sesiunea.

TLS direct folosește `MSG_PEEK` pentru a examina un singur octet fără a consuma coada de primire; negocierile, autentificarea și cadrele de replicare reutilizează toate același `PgStream` și pool-ul de buferi per fir de execuție.
