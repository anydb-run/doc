# anydb_pg_net

Mrežni pristupni sloj anydb-a: svako radno jezgro hio-a zasebno osluškuje TCP i Unix domenske sokete, dovršava pregovaranje o pokretanju PostgreSQL-a i TLS nadogradnju te pruža višekratno upotrebljive strujne tokove s okvirima, otkazivanje putem rutiranja između jezgara i sposobnost urednog gašenja.

Jednojezgreni runtime na bazi [hio](https://atomgit.com/net3/hio); na kritičnim putanjama se između niti ne dijeli nikakvo stanje. Gašenje pokreću osluškivanje signala i broadcast zatvaranja s nultim međuspremnicima — bez periodičnog izjašnjavanja.

## Značajke

- Svako jezgro putem `bind_reused` osluškuje istu TCP adresu; kernel raspoređuje veze među redovima čekanja pojedinačnih jezgara. Isti sučelje podržava i lokalne sokete poput `/tmp/.s.PGSQL.<port>`.
- Paket pokretanja prihvaća bilo koju podverziju glavne verzije 3; podverzije veće od 3.2 proslijeđuju se serveru radi povlačenja, koji zatim šalje `NegotiateProtocolVersion`. Prijenosni sloj ih ne odbija unaprijed.
- `SSLRequest` se na licu mjesta nadograđuje na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); veza dijeli međuspremnički bazen `NetCore::shared_pool()` svih jezgara.
- Kada je prvi bajt `0x16`, riječ je o izravnom TLS-u (`sslnegotiation=direct`): najprije se izvršava `peek` kako bi se ti bajtovi zadržali u kernelovu redu primanja; TLS sloj izravno čita ClientHello bez spajanja prefiksa ili čekanja `SSLRequest`.
- Nakon uključivanja značajke `tls` u `hio`, promet prolazi kroz kTLS: nakon završetka rukovanja ključevi za šifriranje prometa predaju se kernelu, a TLS stanje u korisničkom prostoru briše se; `-EIO` koji kernel prijavljuje na granicama zapisa (kod suprotne strane `close_notify`) standardizira se u uredan EOF.
- `NetCfg::tls_mode` nudi `Disabled`, `Allow` i `Require`: ako certifikat nije konfiguriran, `Allow` se povlači na `Disabled`, čime se omogućuje pokretanje bez certifikata; za nešifrirani `StartupMessage`, `Require` vraća SQLSTATE `28000`.
- TLS certifikati se vruće zamjenjuju po jezgru putem `TlsAcceptorSlot`; SIGHUP pokreće ponovno učitavanje datoteka, dok se aktivna rukovanja nastavljaju sa starim certifikatima.
- `PgStream` posuđuje blok od 4 KiB iz međuspremničkog bazena tek pri prvom čitanju; obični okviri se ne kopiraju. U stanju mirovanja ne zadržava nikakve međuspremnike za čitanje ni pisanje; čekanje mirovanja obuhvaća samo `AsyncReadable::readable()`, a istek vremena ne otkazuje tekući `io.read`.
- I nešifrirane i kTLS veze mogu se putem `into_idle` pretvoriti u `IdleState` i smjestiti u `hio::idle::IdleTcpSet`; `from_idle` nastavlja naknadno čitanje, a ako u međuspremnicima još ima bajtova, vraća `WouldBlock`. Prvo čitanje nešifriranog prometa prolazi kroz `recv_managed()`.
- `CancelHub` usmjerava `CancelReq` na jezgro sesije putem `pid % core_cnt`; `CancelRegistry` pohranjuje samo 16-bajtni MAC s ključem, dok `derive_cancel_secret` bez stanja izvlači ključ iz `pid`-a, broja generacije veze i verzije protokola.
- `Shutdown` se aktivira putem `watch_shutdown_with` i broadcasta zatvaranja iz `hio::chan`; `wait()` ne koristi razmake za izjašnjavanje.
- Klijent je ujednačio logiku uspostavljanja veze za `connect_tcp` (Happy Eyeballs v2) i `connect_uds`; `PgReplClient` pruža izlaznu logiku za replikacijske veze.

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
    // Kada nema podataka za čitanje, odmah se šalje povratni odgovor kako bi se izbjeglo odgođeno potvrđivanje.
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

Za višejozgrene runtimee upotrijebite `#[hio::main(core_cnt = 2, mode = "each")]`; svako jezgro izvršava istu logiku vezivanja kako bi dijelilo adresu. Potpuni primjer potražite u `examples/echo.rs`.

## API

### Slušanje

- `Listener::bind_tcp`: veže se na TCP putem `bind_reused`; više jezgara može se vezati na istu adresu.
- `Listener::bind_uds`: veže se na Unix domenski soket; `uds_path(port)` generira standardnu PostgreSQLovu putanju.
- `Listener::accept`: prihvaća vezu i po potrebi dovršava pregovaranje `SSLRequest`/TLS-a, vraćajući `Incoming::Conn` ili `Incoming::Cancel`.
- `Listener::serve`: redom obrađuje sesije; sve istodobne sesije raspoređuju se na `anydb_net::CoreServer`.
- `NetCfg`: konfigurira kanale s okvirima, TLS, `TlsMode`, otkazivanje putem rutiranja, vremenski limit za pokretanje i `TCP_NODELAY` (zadano uključen); `tcp_defer_accept`, `keep_alive` i `tcp_user_timeout` odgovaraju redom `TCP_DEFER_ACCEPT`, `TCP_KEEP*` i `TCP_USER_TIMEOUT` te su zadano isključeni — ako pozadinski sustav ne podržava neku opciju, bilježi se samo debugački zapis, bez prekida prihvaćanja veze; `effective_tls_mode` prijavljuje stvarno primijenjenu politiku.
- Osluškivač ne postavlja `SO_RCVBUF`/`SO_SNDBUF`; kernel automatski optimizira međuspremnike za primanje i slanje.

### Sesije

- `Conn::read_startup`: čita paket podataka za pokretanje.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O za okvire s tipom.
- `PgStream::buffered_in`: broj bajtova zahtjeva koji su pohranjeni u međuspremnik, ali još nisu obrađeni.
- `PgStream::pending_out`: broj bajtova odgovora koji čekaju na ispis.
- `Conn::into_idle` / `Conn::from_idle`: izdvaja i obnavlja stanje veze u mirovanju; ako u međuspremnicima za slanje ili primanje još ima preostalih podataka, `PgStream::into_idle` vraća `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrirani, mješoviti i obvezni TLS; `Require` odbija nešifrirano pokretanje i preslikava ga na `28000`.
- `TlsSource::pem` / `der`: izvor certifikata, uz podršku za datoteke PEM ili DER generirane u vrijeme izvršavanja.
- `TlsAcceptorSlot::new` / `with_pool`: Stvara TLS akcepter za ovo jezgro, dijeli bazen međusporne memorije.
- `TlsAcceptorSlot::reload` / `install`: Ponovno učitava ili zamjenjuje certifikate.
- `TlsAcceptorSlot::arm_reload`: Automatska vruća zamjena primanjem SIGHUP.

### Poništavanje i zatvaranje

- `CancelReq`: POD fiksne veličine, sadrži pid, duljinu ključa i 256-bajtni spremnik ključa; `new` provjerava 4 do 256 bajtova, `secret_slice` vraća valjani prefiks.
- `CancelHub::new`: Stvara sanduku bez blokade za svako jezgro.
- `CancelHub::pid_for` / `owner_of` / `route`: Dodjeljuje, locira i usmjerava kompletan `CancelReq` prema pid-u; `route_u32` kompatibilan s pozivima stare verzije s nultim ključem.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Registrira sesiju na ovom jezgru, koristi provjeru u konstantnom vremenu; stavka pohranjuje samo 16-bajtne MAC; `register_u32` kompatibilan s pozivima stare verzije.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Bez stanja, iz `pid`, `conn_epoch` i verzije protokola izvede `CancelKey`; neaktivne sesije ne zahtijevaju pohranu ključa.
- `is_ktls_close_notify`: Otkriva `EIO` na granici kTLS zapisa.
- `serve_cancel`: Prerađuje zahtjev za poništavanje na jezgru na kojoj se sesija nalazi; neuspjela provjera ne pokreće `AbortToken`.
- `Shutdown`: Klonira zajednički SIGINT/SIGTERM ključavni mehanizam i najavu zatvaranja; `wait` blokira na temelju događaja, `trigger` ručno aktivira.

### Klijent

- `connect_tcp`: Happy Eyeballs v2, prvo rešava naziv domene radi podrške dvostakane upotrebe, zatim naizmjenično uspostavlja veze.
- `connect_uds`: Povezuje lokalni soket.
- `dial`: Jednoliko bira na temelju `Endpoint`.
- `ReplCfg`, `PgReplClient`: Pokreće se s `replication=database`, koristi SCRAM-SHA-256 autenticaciju, opcionalni TLS u korisničkom prostoru (bez izdvajanja ključa); `start_replication` šalje `START_REPLICATION` i troši do `CopyBothResponse`, zatim razmjenjuje `XLogData`, `PrimaryKeepalive` i `StandbyStatusUpdate`; `stream_mut` omogućuje drugim replikacijskim naredbama da ponovno koriste isti okvirni kanal.

## Istaknute značajke dizajna

Spremnik za čitanje iznajmljuje se iz `BufPool`: prvi blok fiksne je veličine 4 KiB, ako okvir stigne u jedno-dva čitanja koristi se direktno bez kopiranja po okvirima. Okviri koji premašuju gornju granicu bazena od 64 KiB vraćaju se na spremnik u klupku, kapacitet raste udvostrukavanjem na temelju trenutne veličine, amortizirana složenost čitanja iznosi O(n); nakon potpunog trošenja, spremnici s više od 4 blokova za čitanje oslobađaju se. Spremnik za pisanje vraća se odmah nakon osvježavanja, neaktivne veze ne zadržavaju nijedan korisnički spremnik.

Pisanje se obrađuje po okvirima u partijama. Kada partija premaši kapacitet prvog segmenta, otvara se drugi segment umjesto kopiranja prvog u cijelosti u veći spremnik; operacija osvježavanja putem `hio_buf::IoPair` predaje obje segmente jedinstvenom `writev`, pa pipeline odziv obično zahtijeva samo jedan sustavski poziv.

TLS konfiguraciju rustls drži putem `Arc` — to je jedina zajednička granica u ovom crateu; nakon uspostave veze, svako jezgro zadržava samo `Rc<TlsAcceptor>` i `Rc<BufPool>`.

Zahtjev za poništavanje može pasti na bilo koje jezgro; `CancelHub` odabire sanduku isključivo na temelju pid-a, bez uvodenja bilo koje blokade. Ciljno jezgro provjerava 16-bajtne MAC ili izvedeni ključ usporedbom u konstantnom vremenu, i tek nakon uspješne provjere `AbortSource` tog jezgra obavješćuje sesiju.

Direktni TLS koristi `MSG_PEEK` za otkrivanje jednog bajta bez potrošnje primalnog reda; rukoprezivanje, autenticiranje i replikacijski okviri svi ponovno koriste isti `PgStream` i bazen međusporne memorije po jezgru.
