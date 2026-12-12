# anydb_pg_net

anydb se netwerktoegangslaag: elke hio-werkkern luister onafhanklik na TCP- en Unix-domeinsokkels, voltooi PostgreSQL se aanvangsooreenkoms en TLS-opgradering, en verskaf herbruikbare geframeerde strome, kernoorskrydende kansellasieroetes en ordentlike afsluiting.

Die enkern-tydlopende omgewing gebaseer op [hio](https://atomgit.com/net3/hio) deel geen toestand oor draadjies in die warm pad nie. Afsluiting word deur sein-waarneming en ’n uitsending van ’n nulbuffer-afsluiting aangedryf, sonder tydsgebaseerde poling.

## Kenmerke

- Elke kern gebruik `bind_reused` om na dieselfde TCP-adres te luister, waarna die kernel die verbindings na die onderskeie kerne se wagterye verdeel; dieselfde koppelvlak ondersteun ook plaaslike sokkels in die vorm `/tmp/.s.PGSQL.<port>`.
- Aanvangspakkette aanvaar enige subweergawe van hoofweergawe 3; subweergawes hoër as 3.2 word aan die bediener oorgelaat vir terugval, waarna `NegotiateProtocolVersion` gestuur word, en die oordraglaag verwerp dit nie vooraf nie.
- `SSLRequest` word ter plekke opgegradeer na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), en die verbinding deel die kern se `NetCore::shared_pool()`-bufferpoel.
- Wanneer die eerste teken `0x16` is, word dit as direkte TLS (`sslnegotiation=direct`) verwerk: eers word ’n peek-ondersoek uitgevoer, waarna die teken in die kernel se ontvangswagtery bly; die TLS-laag lees ClientHello direk, sonder om ’n voorvoegsel saam te voeg of op `SSLRequest` te wag.
- Nadat `hio` se `tls`-kenmerk geaktiveer is, word kTLS gebruik: sodra die handskaking voltooi is, word die verkeerssleutel aan die kernel oorgedra en word die TLS-toestand in gebruikersruimte op nul gereset; `-EIO` wat die kernel by rekordgrense rapporteer (weens die ander kant se `close_notify`) word genormaliseer na ’n normale EOF.
- `NetCfg::tls_mode` bied `Disabled`, `Allow` en `Require`: wanneer geen sertifikaat gekonfigureer is nie, val `Allow` terug na `Disabled`, sodat die diens sonder sertifikaat gestart kan word; `Require` gee SQLSTATE `28000` terug vir onversifreerde `StartupMessage`.
- TLS-sertifikate kan met `TlsAcceptorSlot` op ’n enkern-warm manier vervang word; SIGHUP dryf die herlees van die lêer aan, terwyl lopende handskakings die ou sertifikaat bly gebruik.
- `PgStream` huur eers by die eerste lees ’n 4 KiB-blok uit die bufferpoel; normale rame word nie gekopieer nie. Wanneer dit ledig is, hou dit geen lees- of skryfbuffer nie; die ledige wag omvat slegs `AsyncReadable::readable()`, en ’n oortyd sal nie ’n lopende `io.read` kanselleer nie.
- Onversifreerde en kTLS-verbindings kan met `into_idle` na `IdleState` gedehidreer en in `hio::idle::IdleTcpSet` geparkeer word; `from_idle` hervat daaropvolgende leesoperasies, en as daar nog gebufferde teken is, word `WouldBlock` teruggegee. Die eerste lees van onversifreerde data gebruik `recv_managed()`.
- `CancelHub` roeteer `CancelReq` na die sessiekern volgens `pid % core_cnt`; `CancelRegistry` behou slegs ’n 16-tegen keyed MAC, en `derive_cancel_secret` kan sleutels toestandsvry aflei op grond van `pid`, die verbinding se generasie en die protokolweergawe.
- `Shutdown` word gewek deur `watch_shutdown_with` en die `hio::chan`-afsluitingsuitsending; `wait()` het geen polinginterval nie.
- Kliënte gebruik eenvormig `connect_tcp` (Happy Eyeballs v2) en `connect_uds` om te skakel; `PgReplClient` verskaf uitgaande logiese replikasieverbindings.

## Gebruik

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Gee elke protokolraam ná die aanvangspakket terug.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Skryf dit onmiddellik terug wanneer daar geen leesversoeke oop is nie, om vertraagde ACK’s te vermy.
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

In ’n meerkern-tydlopende omgewing gebruik `#[hio::main(core_cnt = 2, mode = "each")]`; elke kern voer dieselfde bindingslogika uit om dieselfde adres te hergebruik. Sien `examples/echo.rs` vir ’n volledige voorbeeld.

## Koppelvlakke

### Luister

- `Listener::bind_tcp`: bind TCP met `bind_reused`; verskeie kerne kan na dieselfde adres bind.
- `Listener::bind_uds`: bind ’n Unix-domeinsokkel; `uds_path(port)` lewer PostgreSQL se standaardpad.
- `Listener::accept`: aanvaar verbindings en voltooi, waar nodig, `SSLRequest`/TLS-ooreenkoms; gee `Incoming::Conn` of `Incoming::Cancel` terug.
- `Listener::serve`: verwerk elke sessie binne-in; gelyktydige sessies word eenvormig deur `anydb_net::CoreServer` geskeduleer.
- `NetCfg`: konfigureer ramekanale, TLS, `TlsMode`, kansellasieroetes, aanvangsoortyd en `TCP_NODELAY` (standaard aangeskakel); `tcp_defer_accept`, `keep_alive` en `tcp_user_timeout` stem onderskeidelik ooreen met `TCP_DEFER_ACCEPT`, `TCP_KEEP*` en `TCP_USER_TIMEOUT`. Hulle is standaard af; indien die agterkant die opsies nie ondersteun nie, word slegs ontledingslogboeke aangeteken en word aanvaarding nie onderbreek nie; `effective_tls_mode` gee die werklik toegepaste beleid aan.
- Die luisterstel nie `SO_RCVBUF`/`SO_SNDBUF` in nie, maar laat die kernel die ontvang- en sendbuffers outomaties optimaliseer.

### Sessies

- `Conn::read_startup`: lees die aanvangspakket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: getipeerde lees- en skryfoperasies vir rame.
- `PgStream::buffered_in`: die aantal reeds gebufferde maar onbenutte versoekte teken.
- `PgStream::pending_out`: die aantal respons teken wat op flush wag.
- `Conn::into_idle` / `Conn::from_idle`: dehidreer en herstel ledige verbindings; `PgStream::into_idle` gee `Error::IdleWouldBlock` terug as daar nog ontvang- of sendbuffers oop is.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: onversifreer, gemengde en verpligte TLS; `Require` verwerp onversifreerde aanvang en map dit na `28000`.
- `TlsSource::pem` / `der`: Sertifikaatbron; ondersteun PEM-lêers of tydens uitvoering gegenereerde DER.
- `TlsAcceptorSlot::new` / `with_pool`: Stel die acceptor vir hierdie kern op en deel 'n bufferpoel.
- `TlsAcceptorSlot::reload` / `install`: Herlaai of vervang die sertifikaat.
- `TlsAcceptorSlot::arm_reload`: Outomatiese warmvervanging met SIGHUP.

### Kansellasie en afsluiting

- `CancelReq`: 'n POD met vaste lengte wat pid, sleutellengte en 'n 256-greep-sleutelbuffer bevat; `new` valideer 4 tot 256 grepe, en `secret_slice` neem die geldige voorvoegsel.
- `CancelHub::new`: Stel vir elke kern 'n slotvrye inkassie op.
- `CancelHub::pid_for` / `owner_of` / `route`: Ken 'n volledige `CancelReq` toe, lokaliseer dit en roeteer dit volgens pid; `route_u32` is versoenbaar met die ou oproep sonder sleutel.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Registreer sessies op hierdie kern en voer konstantetydvalidering uit; inskrywings bevat slegs 'n 16-greep-MAC; `register_u32` is versoenbaar met die ou oproep.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Genereer sonder toestand 'n `CancelKey` op grond van `pid`, `conn_epoch` en die protokolweergawe; leë sessies hoef nie sleutels te bewaar nie.
- `is_ktls_close_notify`: Identifiseer `EIO` aan kTLS-rekordgrense.
- `serve_cancel`: Verwerk kansellasieverzoeken op die kern waar die sessie geleë is; 'n mislukte validering aktiveer nie `AbortToken` nie.
- `Shutdown`: Kloon die gedeelde SIGINT/SIGTERM-slot en die afsluitingsuitsending; `wait` wag gebeurtenisgedrewe, terwyl `trigger` dit handmatig aktiveer.

### Kliënt

- `connect_tcp`: Happy Eyeballs v2; die naam word eers met dubbelstap-opsplitsing opgelos, waarna die verbindings oorvleuelend probeer word.
- `connect_uds`: Skakel 'n plaaslike sokkel aan.
- `dial`: Kies saamgestel volgens die `Endpoint`.
- `ReplCfg`, `PgReplClient`: Begin met `replication=database` en gebruik SCRAM-SHA-256-autentisering; gebruikersruimte-TLS is opsioneel (sleutelonttrekking word nie geaktiveer nie). `start_replication` stuur `START_REPLICATION` en verwerk invoer tot `CopyBothResponse`, waarna `XLogData`, `PrimaryKeepalive` en `StandbyStatusUpdate` uitgeruil word; `stream_mut` laat ander replikasieopdragte dieselfde raamkanaal hergebruik.

## Ontwerppunte

Leesbuffers word by `BufPool` gehuur: die eerste blok is 'n vaste 4 KiB. Wanneer 'n raam binne een of twee leesaksies aankom, word dit direk gehuur sonder raam-vir-raam-kopieë. Raams groter as die poel se lim

Die skryfkant versamel per raam in batch-eenhede. As 'n batch die kapasiteit van die eerste segment oorskry, word 'n tweede segment geopen; die eerste segment word nie meer heel na 'n groter buffer gekopieer nie; flush gebruik `hio_buf::IoPair` om albei segmente aan 'n enkele `writev` oor te dra, en die pyplynresponse produseer gewoonlik slegs een stelseloproep.

Die TLS-konfigurasie word deur rustls via `Arc` gehou; dit is die enigste gedeelde grens in hierdie crate. Nadat 'n verbinding tot stand gekom het, behou elke kern slegs `Rc<TlsAcceptor>` en `Rc<BufPool>`.

'n Kansellasieverzoek kan op enige kern terechtkom; `CancelHub` kies die ingaanskantel uitsluitlik volgens pid en voer geen slotte in nie; die teikenkern verifieer 'n 16-byte-MAC of afgeleide sleutel deur 'n konstantetydvergeliking, en slegs nadat dit geslaag het, word die sessie deur hierdie kern se `AbortSource` in kennis gestel.

Direkte TLS gebruik `MSG_PEEK` om slegs een byte te peep, sonder om die ontvangskoe te verbruik; handskakeling, outentikasie en replicasierame hergebruik almal dieselfde `PgStream` en per-kern bufferpoel.
