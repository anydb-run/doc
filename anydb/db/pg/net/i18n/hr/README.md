# anydb_pg_net

Omrežni pristupni sloj sustava anydb: svaka jezgra radnika hio neovisno osluškuje TCP i Unix domenske utičnice, dovršava pregovore o pokretanju PostgreSQLa i nadogradnju TLS-a te pruža ponovno upotrebljive okvirirane tokove, međujezgarnu rutiranje prekida i postojano isključivanje.

Pokretanje na jednom jezgru temeljeno na [hio](https://atomgit.com/net3/hio); kritične putanje ne dijele stanje između niti. Isključivanje pokreću nadzori signala i emitiranje zatvaranja s nultim spremnikom—bez periodičnog ispitivanja.

## Značajke

- Svaka jezgra osluškuje na istoj TCP adresi putem `bind_reused`; kernel raspoređuje veze na redove za svako jezgro. Isti sučelje podržava i lokalne utičnice oblika `/tmp/.s.PGSQL.<port>`.
- Paket za pokretanje prihvaća bilo koju manju verziju glavne verzije 3; manje verzije iznad 3.2 proslijeđuju se poslužitelju radi povratnog pokušaja, koji šalje `NegotiateProtocolVersion`. Prijenosni sloj ih ne odbija rano.
- `SSLRequest` se na licu mjesta nadograđuje na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); veze dijele spremnik za međuspremnik `NetCore::shared_pool()` svakog jezgra.
- Kada je prvi bajt `0x16`, primjenjuje se izravni TLS (`sslnegotiation=direct`): najprije se izvršava provjera da se bajtovi zadrže u kernelovom redu primanja; TLS sloj izravno čita ClientHello bez spajanja prefiksa ili čekanja na `SSLRequest`.
- Kada je omogućena značajka `tls` sustava `hio`, promet prolazi kroz kTLS: nakon dovršetka rukovanja, ključevi prometa predaju se kernelu, a stanje TLS-a u korisničkom prostoru briše se na nulu; `-EIO` koji kernel prijavljuje na granicama zapisa (peer `close_notify`) normalizira se u uredan EOF.
- `NetCfg::tls_mode` nudi `Disabled`, `Allow` i `Require`: kada nije konfiguriran certifikat, `Allow` se degradira na `Disabled`, omogućujući pokretanje bez certifikata; `Require` vraća SQLSTATE `28000` za nešifrirani `StartupMessage`.
- TLS certifikati vruće se zamjenjuju po jezgru putem `TlsAcceptorSlot`; SIGHUP pokreće ponovno učitavanje datoteke, dok se započeta rukovanja nastavljaju sa starim certifikatom.
- `PgStream` posuđuje blok od 4 KiB iz spremnika za međuspremnik samo pri prvom čitanju; normalni okviri se ne kopiraju. U mirovanju se ne zadržavaju ni čitalački ni ispisni međuspremnici; čekanje u mirovanju obuhvaća samo `AsyncReadable::readable()`, a istek vremena ne prekida započeti `io.read`.
- I nešifrirane i kTLS veze mogu se dehidrirati u `IdleState` putem `into_idle` i parkirati u `hio::idle::IdleTcpSet`; `from_idle` nastavlja naknadna čitanja i vraća `WouldBlock` kada preostanu međuspremljeni bajtovi. Prvo nešifrirano čitanje prolazi kroz `recv_managed()`.
- `CancelHub` usmjerava `CancelReq` prema jezgri sesije putem `pid % core_cnt`; `CancelRegistry` pohranjuje samo 16-bajtni ključani MAC, a `derive_cancel_secret` bez stanja izvlači ključeve iz `pid`, generacije veze i verzije protokola.
- `Shutdown` se aktivira putem `watch_shutdown_with` i emitiranja zatvaranja kanala `hio::chan`; `wait()` ne koristi interval izviđanja.
- Klijent objedinjuje uspostavljanje veza putem `connect_tcp` (Happy Eyeballs v2) i `connect_uds`; `PgReplClient` osigurava odlazne veze za logičku replikaciju.

## Upotreba

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Ponavlja svaki okvir protokola nakon pokretačkog paketa.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Odmah upisuje povratni podatak kada nema zakašnjelih očitavanja, čime se izbjegava odgođeni ACK.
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

Za izvršne okvire s više jezgri upotrijebite `#[hio::main(core_cnt = 2, mode = "each")]`; svako jezgro pokreće istu logiku vezanja radi dijeljenja adrese. Za potpuni primjer pogledajte `examples/echo.rs`.

## API

### Slušanje

- `Listener::bind_tcp`: veže TCP putem `bind_reused`; više jezgri može vezati istu adresu.
- `Listener::bind_uds`: veže Unixovski domenski utičnic; `uds_path(port)` daje zadani put PostgreSQLa.
- `Listener::accept`: prihvaća vezu i po potrebi dovršava pregovaranje `SSLRequest`/TLS-a, vraćajući `Incoming::Conn` ili `Incoming::Cancel`.
- `Listener::serve`: obrađuje svaku sesiju izravno; istodobne sesije ravnomjerno se proslijeđuju `anydb_net::CoreServer`.
- `NetCfg`: konfigurira kanale okvira, TLS, `TlsMode`, usmjeravanje otkazivanja, vremensko ograničenje za pokretanje i `TCP_NODELAY` (zadano je omogućeno); `tcp_defer_accept`, `keep_alive` i `tcp_user_timeout` odgovaraju redom `TCP_DEFER_ACCEPT`, `TCP_KEEP*` i `TCP_USER_TIMEOUT`, a sve su zadano isključene — ako pozadinski sustav ne podržava neku opciju, bilježi se zapis u dnevnik na razini debug bez prekidanja prihvaćanja veza; `effective_tls_mode` navodi stvarnu politiku primjene.
- Slušatelji ne postavljaju `SO_RCVBUF`/`SO_SNDBUF`; prijemni i odašiljni međuspremici prepušteni su automatskom podešavanju jezgre.

### Sesije

- `Conn::read_startup`: čita paket pokretanja.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipizirani ulazno-izlazni rad s okvirima.
- `PgStream::buffered_in`: broj bajtova zahtjeva pohranjenih u međuspremniku, ali još neobrađenih.
- `PgStream::pending_out`: broj bajtova odgovora koji čekaju ispraznjenje.
- `Conn::into_idle` / `Conn::from_idle`: dehidriraju i obnavljaju neaktivne veze; `PgStream::into_idle` vraća `Error::IdleWouldBlock` kada odašiljni ili prijemni međuspremnik još sadrže podatke.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrirana komunikacija, mješoviti način i prisiljeni TLS; `Require` odbija nešifrirano pokretanje i preslikava se na `28000`.
- `TlsSource::pem` / `der`: izvor certifikata, uz podršku za datoteke PEM ili DER generirane u vrijeme izvršavanja.
- `TlsAcceptorSlot::new` / `with_pool`: stvara prihvatnik za ovo jezgro, dijeleći međuspremnički bazen.
- `TlsAcceptorSlot::reload` / `install`: ponovno učitava ili zamjenjuje certifikat.
- `TlsAcceptorSlot::arm_reload`: automatska vruća zamjena na signal SIGHUP.

### Otkazivanje i gašenje

- `CancelReq`: POD fiksne veličine koji sadrži pid, duljinu ključa i međuspremnik ključa od 256 bajtova; `new` provjerava valjanzu od 4 do 256 bajtova, a `secret_slice` vraća valjani prefiks.
- `CancelHub::new`: stvara sandučić bez zaključavanja za svako jezgro.
- `CancelHub::pid_for` / `owner_of` / `route`: dodjeljuje, pronalazi i usmjerava cjelovit `CancelReq` prema pidu; `route_u32` kompatibilan je sa starijim pozivima s nul-ključem.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registrira sesiju na ovom jezgru uz provjeru u konstantnom vremenu; unosi pohranjuju samo 16-bajtni MAC; `register_u32` kompatibilan je sa starijim pozivima.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: bez stanja izvodí `CancelKey` iz `pid`, `conn_epoch` i verzije protokola; neaktivne sesije ne moraju pohranjivati ključeve.
- `is_ktls_close_notify`: prepoznaje `EIO` na granicama zapisa kTLS-a.
- `serve_cancel`: obrađuje zahtjeve za otkazivanje na jezgru na kojem se sesija nalazi; neuspjeli provjere ne pokreću `AbortToken`.
- `Shutdown`: klonira zajedničku zaključanu zastavicu za SIGINT/SIGTERM i signal gašenja; `wait` blokira vođen događajima, a `trigger` pokreće ručno.

### Klijent

- `connect_tcp`: Happy Eyeballs v2, prvo razrješava naziv domene za dvostruki stek, a zatim isprepleće veze.
- `connect_uds`: povezuje se s lokalnim umetnutim soketom.
- `dial`: odabire ravnomjerno na temelju `Endpoint`.
- `ReplCfg`, `PgReplClient`: započinju s `replication=database`, SCRAM-SHA-256 autentikacijom i opcionalnim TLS-om u korisničkom prostoru (bez izdvajanja ključeva); `start_replication` šalje `START_REPLICATION` i potroši do `CopyBothResponse`, zatim razmjenjuje `XLogData`, `PrimaryKeepalive` i `StandbyStatusUpdate`; `stream_mut` omogućuje drugim komandama za replikaciju da ponovno koriste isti kanal okvira.

## Glavne značajke dizajna

Čitalački međuspremnici unajmljuju se iz `BufPool`: prvi blok fiksiran je na 4 KiB, a kada okvir stigne unutar jednog ili dva čitanja, posuđuje se izravno bez kopiranja po okviru. Okviri koji premašuju granicu spremnika od 64 KiB prelaze na međuspremnik na hrpi, pri čemu se kapacitet udvostručuje ovisno o trenutačnoj veličini, a čitanja imaju amortiziranu složenost O(n); nakon potpunog trošenja, međuspremnici koji sadrže više od 4 čitalačkih bloka oslobađaju se. Pišući međuspremnici vraćaju se odmah nakon ispuštanja, a neaktivne veze ne zadržavaju međuspremnike u korisničkom prostoru.

Pisanja se grupiraju po okviru. Kada grupa premaši kapacitet prvog segmenta, otvara se drugi segment umjesto da se cijeli prvi segment kopira u veći međuspremnik; ispuštanje oba segmenta predaje u jedan `writev` putem `hio_buf::IoPair`, pa pipelinirani odgovori obično rezultiraju jednim sistemskim pozivom.

TLS konfiguracije rustls pohranjuje iza `Arc`—jedine zajedničke granice u ovom krate; nakon uspostavljanja veze svako jezgro zadržava samo `Rc<TlsAcceptor>` i `Rc<BufPool>`.

Zahtjevi za otkazivanje mogu stići na bilo koje jezgro; `CancelHub` bira ulazni sandučić isključivo na temelju pid-a, bez ikakvih zaključavanja. Ciljno jezgro provjerava 16-bajtni MAC ili izvedeni ključ konstantno-vremenskom usporedbom, a tek nakon provjere `AbortSource` tog jezgra obavještava sesiju.

Izravni TLS koristi `MSG_PEEK` za ispitivanje jednog bajta bez trošenja reda za primanje; rukovanja, autentikacija i okviri replikacije svi ponovno koriste isti `PgStream` i spremnik međuspremnika po jezgri.
