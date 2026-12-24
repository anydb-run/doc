# anydb_pg_net

Mrežna dostopna plast anydb: vsako hio delovno jedro samostojno posluša na TCP in vtiče v Unix domeni, izvede začetno pogajanje za zagon PostgreSQL in TLS nadgradnjo ter ponuja ponovno uporabljive okvirne tokove, usmerjanje preklica med jedri in urejen izklop.

Enojederni delovni cikel, ki temelji na [hio](https://atomgit.com/net3/hio); na toplotni poti ni skupnega stanja med nitmi. Izklop poganjajo spremljanje signala in razglas izklopa z ničelnim puščevom — brez občasnega kroženja.

## Funkcije

- Vsako jedro prek `bind_reused` posluša na isti TCP naslov; operacijsko jedro povezave razdeli v vrste posameznih jedrov. Enak vmesnik podpira tudi lokalne vtiče, na primer `/tmp/.s.PGSQL.<port>`.
- Začetni paket sprejme poljubno podverzijo glavne različice 3; podverzije nad 3.2 preusmeri strežniku, ki nato pošlje `NegotiateProtocolVersion`. Prenosna plast ne zavrže vnaprej.
- `SSLRequest` se na mestu nadgradi na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); povezave delijo bazene puščevov `NetCore::shared_pool()` na posameznih jedrih.
- Če je prva vrstica `0x16`, gre za neposreden TLS (`sslnegotiation=direct`): najprej se ogleda (peek), da te vrstice ostanejo v sprejemski vrsti jedra; TLS plast neposredno prebere ClientHello brez lepljenja predponke ali čakanja na `SSLRequest`.
- Če je omogočena značilnost `tls` v `hio`, promek potuje prek kTLS: takoj, ko se usklajevanje zaključi, se ključi za promek predajo jedru, uporabniško stanje TLS pa se izniči; `-EIO`, ki ga operacijsko jedro poroči na meji zapisov (proti `close_notify`), se normalizira v čist EOF.
- `NetCfg::tls_mode` ponuja `Disabled`, `Allow` in `Require`: če certifikati niso konfigurirani, se `Allow` zniža v `Disabled`, zato je mogoč zagon brez certifikatov; za nešifriran `StartupMessage` vrne `Require` SQLSTATE `28000`.
- TLS certifikati se na posameznih jedrih toplotno nadomestijo prek `TlsAcceptorSlot`; SIGHUP sproži ponovno branje datotek, medtem ko tekoče usklajevanje nadaljuje z uporabo starega certifikata.
- `PgStream` na prvem branju iz bazena puščevov izposodi samo blok 4 KiB; običajni okviri se ne kopirajo. V mirovanju ne drži bralnih ali pisalnih puščevov; mirujoče čakanje opore le `AsyncReadable::readable()`, potek časa pa ne prekine `io.read`, ki je v teku.
- Nešifrirane povezave in kTLS povezave lahko z `into_idle` preidejo v `IdleState` in se postavijo v `hio::idle::IdleTcpSet`; `from_idle` ponovno vzpostavi nadaljnje branje in vrne `WouldBlock`, če v puščevu še ostanejo vrstice. Prvo nešifrirano branje poteka prek `recv_managed()`.
- `CancelHub` s `pid % core_cnt` usmeri `CancelReq` na jedro seje; `CancelRegistry` hrani samo 16-bajtno MAC s ključem, medtem ko `derive_cancel_secret` brez stanja izpelje ključ iz `pid`, generacije povezave in verzije protokola.
- `Shutdown` zbudita `watch_shutdown_with` in izklopijni razglas `hio::chan`; `wait()` ne uporablja intervalov za kroženje.
- Odjemalec združi logiko vzpostavljanja `connect_tcp` (Happy Eyeballs v2) in `connect_uds`; `PgReplClient` zagotavlja izhodne povezave za logično replikacijo.

## Uporaba

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Po začetnem paketu odraža vsak okvir protokola.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Če ni podatkov za branje, takoj vrzi pisanje nazaj, da se izogne zamudi potrjevanja.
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

Za večjedrni delovni cikel uporabite `#[hio::main(core_cnt = 2, mode = "each")]`; vsako jedro izvede enako logiko vezi za skupno rabo naslova. Celoten primer glejte v `examples/echo.rs`.

## API

### Sledenje

- `Listener::bind_tcp`: veže TCP prek `bind_reused`; več jedrov lahko veže isti naslov.
- `Listener::bind_uds`: veže vtič v Unix domeni; `uds_path(port)` ustvari privzeto pot PostgreSQL.
- `Listener::accept`: sprejme povezavo in po potrebi zaključi pogajanja `SSLRequest`/TLS ter vrne `Incoming::Conn` ali `Incoming::Cancel`.
- `Listener::serve`: obravnava seje po vrsti; sočasi seje enotno usmeri v `anydb_net::CoreServer`.
- `NetCfg`: konfigurira okvirne kanale, TLS, `TlsMode`, usmerjanje preklica, časovno omejitev zagona in `TCP_NODELAY` (privzeto omogočeno); `tcp_defer_accept`, `keep_alive` in `tcp_user_timeout` ustrezajo `TCP_DEFER_ACCEPT`, `TCP_KEEP*` in `TCP_USER_TIMEOUT`, privzeto so izklopljeni — če strežniško ozadje ne podpira nekatere možnosti, se samo zapiše log za odpravo in sprejemanje povezav ni prekinjeno; `effective_tls_mode` poroči dejansko veljavno pravilo.
- Poslušalnik ne nastavi `SO_RCVBUF`/`SO_SNDBUF`; sprejemne in pošiljkovne puščeve operacijsko jedro samodejno prilagaja.

### Seje

- `Conn::read_startup`: prebere začetni podatkovni paket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O s tipiziranimi okviri.
- `PgStream::buffered_in`: število vrstic zahtevk, ki so v puščevu, a še niso obdelane.
- `PgStream::pending_out`: število vrstic odzivov, ki čakajo na izpraznitev.
- `Conn::into_idle` / `Conn::from_idle`: izloči in povrne stanje mirujoče povezave; ko v pošiljkovem ali sprejemnem puščevu še ostanejo vrstice, `PgStream::into_idle` vrne `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrirano, mešano in prisiljeno TLS; `Require` zavrne nešifrirani zagon in ga pretvori v `28000`.
- `TlsSource::pem` / `der`: vir potrdila, ki podpira datoteke PEM ali DER, ustvarjene med izvajanjem.
- `TlsAcceptorSlot::new` / `with_pool`: ustvari TLS-sprejemnik za to jedro in skupno uporablja pulj predpomnilnic.
- `TlsAcceptorSlot::reload` / `install`: znova naloži ali zamenja potrdilo.
- `TlsAcceptorSlot::arm_reload`: ob prejemu signala SIGHUP samodejno izvede vročo zamenjavo.

### Preklic in zapiranje

- `CancelReq`: POD s fiksno velikostjo, ki vsebuje pid, dolžino ključa in 256-bajtno ključno predpomnilnico; `new` preveri, da je velikost med 4 in 256 bajti, `secret_slice` pa vrne veljavno predpono.
- `CancelHub::new`: za vsako jedro ustvari brezključno nabiralnico.
- `CancelHub::pid_for` / `owner_of` / `route`: na podlagi pid-ja dodeli, poišče in usmeri celoten `CancelReq`; `route_u32` je združljiv s starimi klici brez ključa.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: na tem jedru registrira sejo s preverjanjem v konstantnem času; vnos shrani le 16-bajtni MAC; `register_u32` je združljiv s starimi klici.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: brez stanja iz `pid`, `conn_epoch` in različice protokola izpelje `CancelKey`; za neaktivne seje ni treba shranjevati ključev.
- `is_ktls_close_notify`: na meji kTLS-zapisa zazna `EIO`.
- `serve_cancel`: na jedru, kjer poteka seja, obravnava zahteve za preklic; neuspešno preverjanje ne sproži `AbortToken`.
- `Shutdown`: klonira skupne zaklepe SIGINT/SIGTERM in oddajo signalov za zapiranje; `wait` blokira na podlagi dogodkov, `trigger` pa jih ročno sproži.

### Odjemalec

- `connect_tcp`: Happy Eyeballs v2; najprej razreši ime gostitelja, da podpira dvojni protokol (IPv4/IPv6), nato pa izmenično vzpostavlja povezave.
- `connect_uds`: vzpostavi povezavo z lokalnim vtičem.
- `dial`: na podlagi `Endpoint` izbere enakovredno.
- `ReplCfg`, `PgReplClient`: začnejo se s `replication=database`, uporabljajo avtentikacijo SCRAM-SHA-256 in po želji TLS v uporabniškem prostoru (brez izpeljave ključev); `start_replication` pošlje `START_REPLICATION` in prebira do `CopyBothResponse`, nato pa izmenjuje `XLogData`, `PrimaryKeepalive` in `StandbyStatusUpdate`; `stream_mut` drugim ukazom za replikacijo omogoča ponovno uporabo istega kanala okvirjev.

## Ključne značilnosti zasnovi

Predpomnilnice za branje se najamejo iz `BufPool`: prvi blok je fiksen, 4 KiB; če okvir prispe v enem ali dveh odčitih, se neposredno izposodi brez kopiranja okvir po okvir. Okvirji, ki presegajo zgornjo mejo pulja 64 KiB, se preselijo v predpomnilnico na kupu, katere kapaciteta se podvoji glede na trenutno velikost, amortizirana zahtevnost odčitov pa je O(n); po popolni porabi se predpomnilnice, večje od štirih odčitnih blokov, sprostijo. Predpomnilnice za pisanje se vrnejo takoj po praznjenju, proste povezave pa ne hranijo nobenih predpomnilnic v uporabniškem prostoru.

Zapis se opravlja v skupinah po okvirjih. Ko skupina preseg kapaciteto prvega odseka, se odpre drugi odsek namesto, da bi se celoten prvi odsek kopiral v večjo predpomnilnico; praznjenje prek `hio_buf::IoPair` oba odseka preda enemu klicu `writev`, zato cevovodni odzivi običajno zahtevajo le en sistemski klic.

Konfiguracijo TLS hrani rustls v `Arc` — to je edina skupna meja v tem paketu; po vzpostavitvi povezave vsako jedro ohrani le `Rc<TlsAcceptor>` in `Rc<BufPool>`.

Zahteve za preklic lahko prispejo na poljubno jedro; `CancelHub` nabiralnico izbere zgolj na podlagi pid-ja, ne da bi uporabljal zaklepe. Ciljno jedro s primerjanjem v konstantnem času preveri 16-bajtni MAC ali izpeljani ključ, šele po uspešni potrditvi pa `AbortSource` na tem jedru obvesti sejo.

Neposredni TLS uporablja `MSG_PEEK` za zaznavo enega samega bajta, ne da bi izpraznil vhodno vrsto; pogajanje, avtentikacija in okvirji za replikacijo ponovno uporabljajo isti `PgStream` ter pulj predpomnilnic na jedro.
