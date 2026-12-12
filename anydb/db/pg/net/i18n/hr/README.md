# anydb_pg_net

Mrežni pristupni sloj anydb-a: svako hio radno jezgro zasebno prati TCP i Unix domenske sokete, dovršava PostgreSQL pregovore o pokretanju i TLS nadogradnju, te pruža višekratno upotrebljive fragmentirane struje, prekoračnu otkaznu rutu između jezgara i elegantno gašenje.

Jednojezgreni runtime zasnovan na [hio](https://atomgit.com/net3/hio): vruće putanje ne dijele stanje između niti. Gašenje pokreću signalni watch i broadcast zatvaranja bez međuspremnika, bez vremenski periodičnog ispitivanja.

## Značajke

- Svako jezgro koristi `bind_reused` za praćenje iste TCP adrese, a kernel raspoređuje veze među redovima svakog jezgra; isto sučelje podržava i lokalne sokete u obliku `/tmp/.s.PGSQL.<port>`.
- Paket pokretanja prihvaća bilo koju podverziju glavne verzije 3; podverzije veće od 3.2 proslijeđuju se serveru radi povlačenja i slanja `NegotiateProtocolVersion`, a transportni sloj ih ne odbija unaprijed.
- `SSLRequest` se na licu mjesta nadograđuje na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); veza dijeli međuspremljeni bazen `NetCore::shared_pool()` tog jezgra.
- Kada je prvi bajt `0x16`, postupak se obavlja kao izravni TLS (`sslnegotiation=direct`): najprije se vrši peek detekcija, bajtovi ostaju u kernelovom redu za primanje, a TLS sloj izravno čita ClientHello bez spajanja prefiksa ili čekanja `SSLRequest`.
- Nakon uključivanja `tls` značajke u `hio` koristi se kTLS: čim se dovrši rukovanje, ključevi protoka predaju se kernelu, a TLS stanje u korisničkom prostoru vraća se na nulu; `-EIO` (udaljeni `close_notify`) koji kernel prijavljuje na granicama zapisa normalizira se u uobičajeni EOF.
- `NetCfg::tls_mode` podržava `Disabled`, `Allow` i `Require`: ako certifikat nije konfiguriran, `Allow` se degradira na `Disabled`, što omogućuje pokretanje bez certifikata; `Require` za nešifrirani `StartupMessage` vraća SQLSTATE `28000`.
- TLS certifikat se vruće zamjenjuje na jednoj jezgri putem `TlsAcceptorSlot`; SIGHUP pokreće ponovno učitavanje datoteke, a u tijeku rukovanja se nastavlja koristiti stari certifikat.
- `PgStream` tek pri prvom čitanju posuđuje blok od 4 KiB iz spremišta međuspremnika, a normalni okviri se ne kopiraju; u mirovanju ne zadržava međuspremnike za čitanje ni pisanje, a čekanje u mirovanju obuhvaća samo `AsyncReadable::readable()`, pri čemu istek vremena ne prekida u tijeku `io.read`.
- Nešifrirane i kTLS veze mogu se dehidrirati u `IdleState` putem `into_idle` te parkirati u `hio::idle::IdleTcpSet`; `from_idle` obnavlja naknadno čitanje, a ako još postoje bajtovi u međuspremniku, vraća `WouldBlock`. Prvo čitanje nešifrirane veze odvija se putem `recv_managed()`.
- `CancelHub` usmjerava `CancelReq` na jezgru na kojoj se nalazi sesija prema `pid % core_cnt`; `CancelRegistry` čuva samo 16-bajtni MAC s ključem, a `derive_cancel_secret` može bez stanja izvesti ključ na temelju `pid`-a, generacije veze i verzije protokola.
- `Shutdown` se otključava putem `watch_shutdown_with` i zaključnog šira `hio::chan`, a `wait()` ne postavlja interval izvida.
- Klijenti se jedinstveno povezjuju putem `connect_tcp` (Happy Eyeballs v2) i `connect_uds`; `PgReplClient` pruža izlaznu vezu za logičku replikaciju.

## Upotreba

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Odjekuje svaki protokolni okvir nakon početnog paketa.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Ako nema zahtjeva za čitanje, odmah se piše odgovor kako bi se izbjeglo kašnjenje ACK-a.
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

U višezjezgrenom načinu rada upotrijebite `#[hio::main(core_cnt = 2, mode = "each")]`; svaka jezgra izvršava isti dio logike veze čime se adresa može ponovno upotrijebiti. Potpuni primjer pogledajte u `examples/echo.rs`.

## Sučelje

### Praćenje

- `Listener::bind_tcp`: `bind_reused` veže TCP, a više jezgri može se vezati na istu adresu.
- `Listener::bind_uds`: veže Unix domenski utičnik; `uds_path(port)` daje zadanu stazu PostgreSQLa.
- `Listener::accept`: prihvaća veze i po potrebi dovršava `SSLRequest`/TLS pregovore, vraćajući `Incoming::Conn` ili `Incoming::Cancel`.
- `Listener::serve`: inline obrađuje svaku sesiju; istovremene sesije ujednačeno povjerava `anydb_net::CoreServer` za raspoređivanje.
- `NetCfg`: konfigurira kanale okvira, TLS, `TlsMode`, usmjeravanje otkazivanja, vremenski limit za pokretanje i `TCP_NODELAY` (zadano uključeno); `tcp_defer_accept`, `keep_alive` i `tcp_user_timeout` redom se preslikavaju na `TCP_DEFER_ACCEPT`, `TCP_KEEP*` i `TCP_USER_TIMEOUT`, zadano su isključeni, a ako ih pozadinski sustav ne podržava, bilježe se samo u dnevniku za otklanjanje pogrešaka bez prekida prihvaćanja; `effective_tls_mode` navodi stvarnu provedenu politiku.
- Praćenje ne postavlja `SO_RCVBUF`/`SO_SNDBUF`, već prepušta podešavanje međuspremnika za prijam i slanje automatskoj optimizaciji jezgre.

### Sesije

- `Conn::read_startup`: čita početni paket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipizirano čitanje i pisanje okvira.
- `PgStream::buffered_in`: broj bajtova zahtjeva koji su u međuspremniku, ali još nisu potrošeni.
- `PgStream::pending_out`: broj bajtova odgovora koji čekaju na ispis.
- `Conn::into_idle` / `Conn::from_idle`: dehidracija i obnova veze u mirovanju; `PgStream::into_idle` vraća `Error::IdleWouldBlock` ako još postoje međuspremnici za prijam ili slanje.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrirana, mješovita i prisilna TLS; `Require` odbija nešifrirano pokretanje i preslikava ga na `28000`.
- `TlsSource::pem` / `der`：Izvor certifikata; podržani su PEM datoteke ili DER generiran tijekom izvršavanja.
- `TlsAcceptorSlot::new` / `with_pool`：Izrada akceptora za ovu jezgru uz dijeljenje spremišta za međuspreme.
- `TlsAcceptorSlot::reload` / `install`：Ponovno učitavanje ili zamjena certifikata.
- `TlsAcceptorSlot::arm_reload`：Automatska vruća zamjena na SIGHUP.

### Otkazivanje i gašenje

- `CancelReq`：POD fiksne duljine koji sadržava pid, duljinu ključa i međuspremište ključa od 256 bajtova; `new` provjerava duljinu od 4 do 256 bajtova, a `secret_slice` uzima valjani prefiks.
- `CancelHub::new`：Izrada neblokirane ulazne pošte za svaku jezgru.
- `CancelHub::pid_for` / `owner_of` / `route`：Dodjeljivanje, lociranje i usmjeravanje cjelovitog `CancelReq` prema pidu; `route_u32` kompatibilan je sa starim pozivima bez ključa.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：Registracija sesije na ovoj jezgri i provjera u konstantnom vremenu; stavka sprema samo 16-bajtovni MAC; `register_u32` kompatibilan je sa starim pozivima.
- `CancelRegistry::register_derived` / `derive_cancel_secret`：Bez stanja izvođenje `CancelKey` na temelju `pid`, `conn_epoch` i verzije protokola; neaktivnim sesijama nije potrebno spremanje ključa.
- `is_ktls_close_notify`：Prepoznavanje `EIO` na granici zapisa kTLS-a.
- `serve_cancel`：Obrada zahtjeva za otkazivanje na jezgri na kojoj se nalazi sesija; neuspjela provjera neće pokrenuti `AbortToken`.
- `Shutdown`：Kloniranje dijeljenih zasuna SIGINT/SIGTERM i signala za gašenje; `wait` čeka u načinu vođenom događajima, a `trigger` ručno aktivira gašenje.

### Klijent

- `connect_tcp`：Happy Eyeballs v2; naziv se najprije razrješava u oba steka, a zatim se izvodi izmjenjivano natjecanje.
- `connect_uds`：Pozivanje lokalne utičnice.
- `dial`：Jedinstveni odabir prema `Endpoint`.
- `ReplCfg`, `PgReplClient`：Pokretanje s `replication=database` i autentifikacijom SCRAM-SHA-256; opcionalno TLS u korisničkom prostoru (bez izvlačenja ključeva); `start_replication` šalje `START_REPLICATION` i prima podatke do `CopyBothResponse`, a zatim razmjenjuje `XLogData`, `PrimaryKeepalive` i `StandbyStatusUpdate`; `stream_mut` omogućuje drugim naredbama replikacije ponovnu uporabu istog kanala okvira.

## Ključne točke dizajna

Međuspremište za čitanje unajmljuje se iz `BufPool`: prvi blok fiksne je veličine 4 KiB, a kada okvir stigne u jednom ili dva čitanja, izravno se posuđuje bez kopiranja po okvirima. Okviri koji premašuju gornju granicu spremišta od 64 KiB vraćaju se na međuspremište na hrpi, pri čemu se kapacitet udvostručuje prema trenutačnoj veličini, a čitanje ima amortizirani trošak O(n); nakon potpunog trošenja, međuspremišta koja sadržavaju više od 4 bloka za čitanje oslobađaju se, a međuspremišta za pisanje vraćaju se odmah nakon flusha; neaktivne veze ne zauzimaju međuspremišta u korisničkom prostoru.

Na strani pisanja podaci se grupiraju po okvirima. Kada paket premaši kapacitet prvog dijela, otvara se drugi dio, pri čemu se prvi dio više ne kopira u veće međuspremište; flush pomoću `hio_buf::IoPair` predaje oba dijela jednom pozivu `writev`, pa odziv u struji obično generira samo jedan sistemski poziv.

TLS konfiguraciju drži rustls putem `Arc`, što je jedina granica dijeljenja u ovom crateu; nakon uspostave veze svaka jezgra zadržava samo `Rc<TlsAcceptor>` i `Rc<BufPool>`.

Zahtjevi za otkazivanje mogu dospjeti na bilo koju jezgru; `CancelHub` bira ulaznu poštu samo na temelju pid-a i ne uvodi zaključavanja; ciljna jezgra provjerava 16-bajtovni MAC ili izvedeni ključ usporedbom u konstantnom vremenu, a tek nakon uspješne provjere `AbortSource` na toj jezgri obavještava sesiju.

Izravni TLS koristi `MSG_PEEK` za detekciju samo jednog bajta, ne trošeći red za primanje; rukovanje, autentifikacija i okviri replikacije koriste isti `PgStream` i spremište za međuspremišta po jezgri.
