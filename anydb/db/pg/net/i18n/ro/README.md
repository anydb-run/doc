# anydb_pg_net

Stratul de acces la rețea al anydb: fiecare nucleu de lucru hio ascultă independent socket-uri TCP și de domeniu Unix, finalizează negocierea de pornire PostgreSQL și upgrade-ul TLS și oferă fluxuri cu cadre reutilizabile, rutarea anulării între nuclee și oprire graceful.

Rularea pe un singur nucleu bazată pe [hio](https://atomgit.com/net3/hio) nu partajează stare între fire pe calea fierbinte. Oprirea este declanșată de watch-ul de semnale și de difuzarea de închidere cu buffer zero, fără polling periodic.

## Caracteristici

- Fiecare nucleu ascultă aceeași adresă TCP cu `bind_reused`, iar kernelul distribuie conexiunile în cozile fiecărui nucleu; aceeași interfață suportă și socket-uri locale de forma `/tmp/.s.PGSQL.<port>`.
- Pachetul de pornire acceptă orice versiune minoră a versiunii majore 3; versiunile minore mai mari decât 3.2 sunt lăsate serverului pentru fallback, care trimite `NegotiateProtocolVersion`, iar stratul de transport nu respinge prematur.
- `SSLRequest` este upgradat pe loc la [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), iar conexiunea partajează pool-ul de buffere `NetCore::shared_pool()` al nucleului curent.
- Când primul octet este `0x16`, se tratează ca TLS direct (`sslnegotiation=direct`): mai întâi se sondează cu peek, octeții rămân în coada de recepție a kernelului, iar stratul TLS citește direct ClientHello, fără a concatena un prefix sau a aștepta `SSLRequest`.
- După activarea caracteristicii `tls` din `hio` se folosește kTLS: la finalizarea handshake-ului cheia de trafic este predată kernelului, iar starea TLS din userspace este resetată; `-EIO` raportat de kernel la limitele de înregistrare (`close_notify` de la peer) este normalizat ca EOF normal.
- `NetCfg::tls_mode` oferă `Disabled`, `Allow`, `Require`: fără certificate configurate, `Allow` degenerează în `Disabled`, permițând pornirea fără certificate; `Require` returnează SQLSTATE `28000` pentru `StartupMessage` în clar.
- Certificatele TLS sunt schimbate la cald pe un singur nucleu prin `TlsAcceptorSlot`; SIGHUP declanșează recitirea fișierelor, iar handshake-urile în curs continuă să folosească certificatele vechi.
- `PgStream` închiriază un bloc de 4 KiB din pool-ul de buffere abia la prima citire, iar cadrele normale nu sunt copiate; în repaus nu deține buffere de citire/scriere, iar așteptarea în repaus învelește doar `AsyncReadable::readable()`, timeout-ul nu anulează `io.read` în curs.
- Conexiunile în clar și kTLS pot fi deshidratate în `IdleState` prin `into_idle` și parcate în `hio::idle::IdleTcpSet`; `from_idle` reia citirile ulterioare, iar dacă mai există octeți în buffer returnează `WouldBlock`. Prima citire în clar trece prin `recv_managed()`.
- `CancelHub` rutează `CancelReq` către nucleul sesiunii după `pid % core_cnt`; `CancelRegistry` păstrează doar un MAC cu cheie de 16 octeți, iar `derive_cancel_secret` poate deriva cheia fără stare din `pid`, generația conexiunii și versiunea protocolului.
- `Shutdown` este trezit de `watch_shutdown_with` și de difuzarea de închidere a `hio::chan`, iar `wait()` nu are interval de polling.
- Clienții folosesc uniform `connect_tcp` (Happy Eyeballs v2) și `connect_uds` pentru conectare; `PgReplClient` oferă conexiuni de replicare logică în ieșire.

## Utilizare

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Ecou pentru fiecare cadru de protocol după pachetul de pornire.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Când nu există cereri de citit, scrie imediat înapoi pentru a evita ACK-urile întârziate.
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

În rularea multi-nucleu se folosește `#[hio::main(core_cnt = 2, mode = "each")]`, fiecare nucleu executând aceeași logică de legare, ceea ce permite reutilizarea adresei. Exemplu complet în `examples/echo.rs`.

## Interfețe

### Ascultare

- `Listener::bind_tcp`: leagă TCP cu `bind_reused`, mai multe nuclee pot lega aceeași adresă.
- `Listener::bind_uds`: leagă un socket de domeniu Unix; `uds_path(port)` oferă calea implicită PostgreSQL.
- `Listener::accept`: acceptă conexiuni și realizează la cerere negocierea `SSLRequest`/TLS, returnând `Incoming::Conn` sau `Incoming::Cancel`.
- `Listener::serve`: tratează inline fiecare sesiune; sesiunile concurente sunt încredințate uniform scheduler-ului `anydb_net::CoreServer`.
- `NetCfg`: configurează canalul de cadre, TLS, `TlsMode`, rutarea anulării, timeout-ul de pornire și `TCP_NODELAY` (activat implicit); `tcp_defer_accept`, `keep_alive` și `tcp_user_timeout` mapează respectiv `TCP_DEFER_ACCEPT`, `TCP_KEEP*` și `TCP_USER_TIMEOUT`, fiind dezactivate implicit; când backend-ul nu suportă opțiunea, se înregistrează doar un log de debug fără a întrerupe acceptarea; `effective_tls_mode` indică politica efectiv aplicată.
- Ascultarea nu setează `SO_RCVBUF`/`SO_SNDBUF`, lăsând bufferele de trimitere și recepție în seama auto-tuning-ului kernelului.

### Sesiuni

- `Conn::read_startup`: citește pachetul de pornire.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: citire/scriere de cadre tipizate.
- `PgStream::buffered_in`: numărul de octeți de cerere bufferați dar neconsumați.
- `PgStream::pending_out`: numărul de octeți de răspuns care așteaptă flush.
- `Conn::into_idle` / `Conn::from_idle`: deshidratarea și reluarea conexiunilor idle; `PgStream::into_idle` returnează `Error::IdleWouldBlock` când mai există buffere de trimitere/recepție.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: TLS în clar, mixt și obligatoriu; `Require` respinge pornirea în clar și mapează la `28000`.
- `TlsSource::pem` / `der`: Sursa certificatului; acceptă fișiere PEM sau DER generate la rulare.
- `TlsAcceptorSlot::new` / `with_pool`: Creează acceptorul pentru nucleul curent, cu grup de buffer-e partajat.
- `TlsAcceptorSlot::reload` / `install`: Reîncarcă sau înlocuiește certificatul.
- `TlsAcceptorSlot::arm_reload`: Schimbare la cald automată la SIGHUP.

### Anulare și oprire

- `CancelReq`: POD de lungime fixă, care conține pid, lungimea cheii și un buffer de cheie de 256 de octeți; `new` validează între 4 și 256 de octeți, iar `secret_slice` preia prefixul valid.
- `CancelHub::new`: Creează o cutie poștală fără blocare pentru fiecare nucleu.
- `CancelHub::pid_for` / `owner_of` / `route`: Alocă, localizează și direcționează `CancelReq` complet pe baza pid-ului; `route_u32` este compatibil cu vechile apeluri cu cheie nulă.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Înregistrarea sesiunii pe nucleul curent și validare pe timp constant; intrările stochează doar un MAC de 16 octeți; `register_u32` este compatibil cu vechile apeluri.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Derivează fără stare un `CancelKey` pe baza `pid`, `conn_epoch` și a versiunii protocolului; sesiunile inactive nu trebuie să stocheze chei.
- `is_ktls_close_notify`: Identifică `EIO` la limitele înregistrărilor kTLS.
- `serve_cancel`: Procesează cererea de anulare pe nucleul pe care se află sesiunea; validarea eșuată nu declanșează `AbortToken`.
- `Shutdown`: Clonează zăvorul partajat SIGINT/SIGTERM și difuzarea de închidere; `wait` așteaptă în mod evenimental, iar `trigger` declanșează manual.

### Client

- `connect_tcp`: Happy Eyeballs v2; numele se rezolvă mai întâi în ambele stive, apoi se concurează alternativ.
- `connect_uds`: Comutare către un socket local.
- `dial`: Selectează în mod unificat pe baza `Endpoint`.
- `ReplCfg`, `PgReplClient`: Pornește cu `replication=database` și se autentifică prin SCRAM-SHA-256; TLS în spațiul utilizatorului este opțional (fără activarea extragerii de chei); `start_replication` trimite `START_REPLICATION` și consumă până la `CopyBothResponse`, apoi trimite și primește `XLogData`, `PrimaryKeepalive` și `StandbyStatusUpdate`; `stream_mut` permite altor comenzi de replicare să reutilizeze același canal de cadre.

## Puncte cheie de design

Buffer-ele de citire sunt închiriate din `BufPool`: primul bloc are o dimensiune fixă de 4 KiB; când un cadru ajunge în una sau două operații de citire, este împrumutat direct, fără copiere cadru cu cadru. Cadrele care depășesc limita de 64 KiB a grupului revin la un buffer de heap, a cărui capacitate se dublează față de dimensiunea curentă, iar citirea are o complexitate amortizată O(n); după consumarea completă, buffer-ele care depășesc 4 blocuri de citire sunt eliberate; buffer-ele de scriere sunt returnate imediat după flush, iar conexiunile inative nu ocupă buffer-e în spațiul utilizatorului.

Latura de scriere acumulează în loturi pe cadre. Când un lot depășește capacitatea primei secțiuni, se deschide o a doua secțiune, fără a mai copia întreaga primă secțiune într-un buffer mai mare; la flush, `hio_buf::IoPair` transmite ambele secțiuni către o singură `writev`, iar răspunsul în linie pipe generează de obicei o singură apelare de sistem.

Configurația TLS este deținută de rustls printr-un `Arc`, fiind singura frontieră de partajare din acest crate; după stabilirea conexiunii, fiecare nucleu păstrează doar `Rc<TlsAcceptor>` și `Rc<BufPool>`.

Cererile de anulare pot ajunge pe orice nucleu; `CancelHub` selectează cutia poștală doar pe baza pid-ului, fără a introduce blocări; nucleul țintă validează prin comparație pe timp constant un MAC de 16 octeți sau o cheie derivată, iar după succes, `AbortSource` de pe nucleul curent notifică sesiunea.

TLS direct folosește `MSG_PEEK` pentru a sonda un singur octet, fără a consuma coada de primire; negocierea, autentificarea și cadrele de replicare reutilizează același set `PgStream` și grupul de buffer-e pe nucleu.
