# anydb_pg_net

Stratul de acces la rețea al anydb: fiecare nucleu de lucru hio ascultă independent socket-uri TCP și de domeniu Unix, finalizează negocierea de pornire PostgreSQL și actualizarea TLS și oferă fluxuri de cadre reutilizabile, rutare a anulării între nuclee și capacitate de închidere elegantă.

Rulător mononucleu bazat pe [hio](https://atomgit.com/net3/hio); calea fierbinte nu partajează nicio stare între fire. Închiderea este declanșată de ascultarea semnalelor și de difuzarea de închidere cu buffer zero — fără interogare periodică.

## Caracteristici

- Fiecare nucleu ascultă aceeași adresă TCP prin `bind_reused`; nucleul distribuie conexiunile către cozile fiecărui nucleu. Aceeași interfață suportă și socket-uri locale de tipul `/tmp/.s.PGSQL.<port>`.
- Pachetul de pornire acceptă orice subversiune a versiunii principale 3; subversiunile mai mari de 3.2 sunt preluate de server pentru retrogradare, serverul trimițând `NegotiateProtocolVersion`. Stratul de transport nu respinge în prealabil.
- `SSLRequest` este actualizat pe loc la [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); conexiunea partajează pool-ul de buffer-uri `NetCore::shared_pool()` al fiecărui nucleu.
- Când primul octet este `0x16`, este vorba de TLS direct (`sslnegotiation=direct`): se face mai întâi o inspecție (peek), astfel încât acești octeți să rămână în coza de recepție a nucleului; stratul TLS citește direct ClientHello, fără a concatena prefixe sau a aștepta `SSLRequest`.
- După activarea funcționalității `tls` din `hio`, traficul trece prin kTLS: odată finalizată negocierea, cheia de trafic este predată nucleului, iar starea TLS din spațiul utilizatorului este ștearsă la zero; `-EIO` raportat de nucleu la limitele de înregistrare (`close_notify` de la celălalt capăt) este normalizat într-un EOF curat.
- `NetCfg::tls_mode` oferă `Disabled`, `Allow` și `Require`: atunci când nu este configurat niciun certificat, `Allow` este retrogradat la `Disabled`, permițând pornirea fără certificate; pentru `StartupMessage` în clar, `Require` returnează SQLSTATE `28000`.
- Certificatele TLS sunt înlocuite la cald pe nucleu prin `TlsAcceptorSlot`; SIGHUP declanșează reîncărcarea fișierelor, în timp ce negocierile în curs continuă să folosească certificatele vechi.
- `PgStream` împrumută un bloc de 4 KiB din pool-ul de buffer-uri doar la prima citire; cadrele obișnuite nu sunt copiate. În stare de inactivitate nu deține niciun buffer de citire sau scriere; așteptarea în inactivitate este învelită doar în `AsyncReadable::readable()`, iar expirarea timpului nu anulează `io.read` în curs.
- Atât conexiunile în clar, cât și cele kTLS pot fi deshidratate în `IdleState` prin `into_idle` și oprite în `hio::idle::IdleTcpSet`; `from_idle` reluează citirile ulterioare și, dacă mai există octeți în buffer, returnează `WouldBlock`. Prima citire în clar trece prin `recv_managed()`.
- `CancelHub` routează `CancelReq` către nucleul sesiunii prin `pid % core_cnt`; `CancelRegistry` stochează doar un MAC de 16 octeți cu cheie, iar `derive_cancel_secret` derivă fără stare cheia din `pid`, generația conexiunii și versiunea protocolului.
- `Shutdown` este declanșat de `watch_shutdown_with` și de difuzarea de închidere din `hio::chan`; `wait()` nu folosește intervale de interogare.
- Clientul unifică logica de dial-up pentru `connect_tcp` (Happy Eyeballs v2) și `connect_uds`; `PgReplClient` oferă o conexiune de replicare logică de ieșire.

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
    // Când nu există date de citit, se scrie imediat înapoi pentru a evita confirmările întârziate.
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

Pentru un rulător multinucleu, utilizați `#[hio::main(core_cnt = 2, mode = "each")]`; fiecare nucleu execută aceeași logică de legare pentru a partaja adresa. Pentru un exemplu complet, consultați `examples/echo.rs`.

## API

### Ascultare

- `Listener::bind_tcp`: leagă TCP prin `bind_reused`; mai multe nuclee pot lega aceeași adresă.
- `Listener::bind_uds`: leagă un socket de domeniu Unix; `uds_path(port)` generează calea implicită PostgreSQL.
- `Listener::accept`: acceptă o conexiune și finalizează negocierea `SSLRequest`/TLS după caz, returnând `Incoming::Conn` sau `Incoming::Cancel`.
- `Listener::serve`: procesează sesiunile în ordine; sesiunile concurente sunt distribuite uniform către `anydb_net::CoreServer`.
- `NetCfg`: configurează canalul de cadre, TLS, `TlsMode`, rutarea anulării, timeout-ul de pornire și `TCP_NODELAY` (activat implicit); `tcp_defer_accept`, `keep_alive` și `tcp_user_timeout` corespund respectiv `TCP_DEFER_ACCEPT`, `TCP_KEEP*` și `TCP_USER_TIMEOUT`, toate fiind dezactivate implicit — dacă backend-ul nu suportă o anumită opțiune, se înregistrează doar un log de depanare, fără a întrerupe acceptarea conexiunilor; `effective_tls_mode` raportează politica efectivă.
- Ascultătorul nu setează `SO_RCVBUF`/`SO_SNDBUF`; buffer-urile de recepție și transmitere sunt lăsate la optimizarea automată a nucleului.

### Sesiuni

- `Conn::read_startup`: citește pachetul de pornire.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O pentru cadre cu tip.
- `PgStream::buffered_in`: numărul de octeți de cerere bufferizați, dar neîncă procesați.
- `PgStream::pending_out`: numărul de octeți de răspuns care așteaptă să fie trimiși.
- `Conn::into_idle` / `Conn::from_idle`: extrag și restaurează starea conexiunii inactive; dacă mai există date reziduale în buffer-urile de trimitere sau recepție, `PgStream::into_idle` returnează `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: clar, mixt și TLS forțat; `Require` refuză pornirea în clar și o mapează la `28000`.
- `TlsSource::pem` / `der`: sursa certificatelor, cu suport pentru fișiere PEM sau DER generate la rulare.
- `TlsAcceptorSlot::new` / `with_pool`: creează un acceptor TLS pentru acest nucleu, partajând un grup de buffere.
- `TlsAcceptorSlot::reload` / `install`: reîncarcă sau înlocuiește certificatele.
- `TlsAcceptorSlot::arm_reload`: efectuează automat o înlocuire la cald la primirea semnalului SIGHUP.

### Anulare și închidere

- Un POD de dimensiune fixă care conține pid-ul, lungimea cheii și un buffer de 256 de octeți pentru cheie; `new` validează între 4 și 256 de octeți, iar `secret_slice` returnează prefixul valid.
- `CancelHub::new`: creează o cutie poștală fără blocare pentru fiecare nucleu.
- `CancelHub::pid_for` / `owner_of` / `route`: alocă, localizează și direcționează un `CancelReq` complet pe baza pid-ului; `route_u32` este compatibil cu apelurile vechi fără cheie.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: înregistrează o sesiune pe nucleul curent, folosind o verificare în timp constant; intrările stochează doar un MAC de 16 octeți; `register_u32` este compatibil cu apelurile vechi.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: derivă fără stare un `CancelKey` din `pid`, `conn_epoch` și versiunea protocolului; sesiunile inactive nu trebuie să stocheze nicio cheie.
- `is_ktls_close_notify`: detectează `EIO` la limitele înregistrărilor kTLS.
- `serve_cancel`: procesează cererile de anulare pe nucleul unde se află sesiunea; o verificare eșuată nu declanșează `AbortToken`.
- Clonează zăvorul partajat SIGINT/SIGTERM și difuzarea de închidere; `wait` blochează în mod orientat pe evenimente, iar `trigger` îl activează manual.

### Client

- `connect_tcp`: Happy Eyeballs v2, rezolvă mai întâi numele de gazdă pentru a suporta ambele stive, apoi stabilește conexiunile în mod intercalat.
- `connect_uds`: se conectează la un socket local.
- Alege uniform pe baza `Endpoint`.
- Se pornește cu `replication=database`, folosind autentificare SCRAM-SHA-256 și, opțional, TLS în spațiul utilizatorului (fără extragerea cheilor); `start_replication` trimite `START_REPLICATION` și consumă până la `CopyBothResponse`, apoi schimbă `XLogData`, `PrimaryKeepalive` și `StandbyStatusUpdate`; `stream_mut` permite altor comenzi de replicare să reutilizeze același canal de cadre.

## Puncte forte ale designului

Bufferele de citire sunt închiriate din `BufPool`: primul bloc este fix de 4 KiB; dacă un cadru sosește în una sau două operații de citire, este împrumutat direct, fără a necesita copierea cadru cu cadru. Cadrele care depășesc limita de 64 KiB a grupului revin la un buffer de heap, a cărui capacitate se dublează în funcție de dimensiunea curentă, complexitatea amortizată a citirii fiind O(n); după consumarea completă, bufferele care depășesc 4 blocuri de citire sunt eliberate. Bufferele de scriere sunt returnate imediat după golire, iar conexiunile inactive nu păstrează niciun buffer în spațiul utilizatorului.

Scrierea este procesată în loturi pe cadre. Când un lot depășește capacitatea primului segment, se alocă un al doilea segment, în loc să se copieze întregul prim segment într-un buffer mai mare; operația de golire transmite ambele segmente către un singur `writev` prin `hio_buf::IoPair`, astfel încât răspunsurile pipelined necesită de obicei o singură apelare de sistem.

Configurația TLS este deținută de rustls printr-un `Arc` — aceasta este singura frontieră partajată din acest crate; după stabilirea conexiunii, fiecare nucleu păstrează doar `Rc<TlsAcceptor>` și `Rc<BufPool>`.

Cererile de anulare pot ajunge pe orice nucleu; `CancelHub` alege cutia poștală doar pe baza pid-ului, fără a introduce nicio blocare. Nucleul țintă validează MAC-ul de 16 octeți sau cheia derivată printr-o comparație în timp constant și notifică sesiunea prin `AbortSource`-ul acelui nucleu doar dacă verificarea reușește.

TLS direct folosește `MSG_PEEK` pentru a sonda un singur octet fără a consuma coada de primire; handshake-ul, autentificarea și cadrele de replicare reutilizează același `PgStream` și același grup de buffere per nucleu.
