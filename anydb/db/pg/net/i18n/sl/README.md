# anydb_pg_net

Omrežna dostopna plast anydb: vsako delovno jedro hio samostojno posluša povezave TCP in Unixovih domen, izvede začetno usklajevanje PostgreSQL in nadgradnjo TLS ter zagotavlja ponovno uporabne pretoke z razdelitvijo na okvire, usmerjanje preklicev prek jeder in elegantno izklopno zaporedje.

Enojedrojni tečaj, ki temelji na [hio](https://atomgit.com/net3/hio), v kritični poti ne deli stanja med nitmi. Izklop poganjata opazovanje signalov in oddaja zapiranja z ničelno buferizacijo, brez periodičnega izpraševanja.

## Značilnosti

- Vsako jedro z `bind_reused` posluša isti naslov TCP, jedro pa povezave razporeja med vrsticami posameznih jeder; isti vmesnik podpira tudi lokalne sokete v obliki `/tmp/.s.PGSQL.<port>`.
- Začetni paket sprejema poljubne podrazličice glavne različice 3; podrazličice nad 3.2 se prepustijo strežniku, ki nato pošlje `NegotiateProtocolVersion`, transportna plast pa jih ne zavrne vnaprej.
- `SSLRequest` se na mestu nadgradi v [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), povezava pa si deli buferni bazen `NetCore::shared_pool()` tega jedra.
- Če je prvi bajt `0x16`, se postopek obravnava kot neposredni TLS (`sslnegotiation=direct`): najprej se izvede zaznavanje s peek, bajti ostanejo v jedrski vrstici za sprejem, plast TLS pa neposredno prebere ClientHello, brez dodajanja predpone ali čakanja na `SSLRequest`.
- Po omogočitvi značilnosti `tls` v `hio` se uporabi kTLS: ko ročanje konča, se ključi pretoka takoj predajo jedru, stanje TLS v uporabniškem prostoru pa se ponastavi; `-EIO`, ki ga jedro sporoči ob meji zapisa (stranski `close_notify`), se normalizira v običajen EOF.
- `NetCfg::tls_mode` ponuja `Disabled`, `Allow`, `Require`: če certifikati niso konfigurirani, se `Allow` degradira na `Disabled`, kar omogoča zagon brez certifikatov; `Require` za nešifriran `StartupMessage` vrne SQLSTATE `28000`.
- TLS certifikati se prek `TlsAcceptorSlot` vroče menjajo na posameznem jedru; SIGHUP sproži ponovno branje datotek, tekoče ročanje pa nadaljuje z obstoječim certifikatom.
- `PgStream` si šele ob prvem branju izposodi blok 4 KiB iz predpomnilniškega bazena, običajni okvirji pa se ne kopirajo; v mirovanju ne drži predpomnilnika za branje ali pisanje, čakanje v mirovanju zajema le `AsyncReadable::readable()`, časovni iztek pa ne prekine tekočega `io.read`.
- Nešifrirane in kTLS povezave je mogoče z `into_idle` dehidrirati v `IdleState` ter parkirati v `hio::idle::IdleTcpSet`; `from_idle` nadaljuje branje, ob preostalih predpomnjenih bajtih pa vrne `WouldBlock`. Prvo branje nešifrirane povezave poteka prek `recv_managed()`.
- `CancelHub` prek `pid % core_cnt` usmeri `CancelReq` na jedro, kjer poteka seja; `CancelRegistry` hrani le 16-bajtni keyed MAC, `derive_cancel_secret` pa lahko brezstanjno izpelje ključ na podlagi `pid`, generacije povezave in različice protokola.
- `Shutdown` se prek `watch_shutdown_with` in zaprtega širjenja `hio::chan` zbudi; `wait()` ne nastavi intervala za izpraševanje.
- Odjemalec enotno uporablja `connect_tcp` (Happy Eyeballs v2) in `connect_uds` za vzpostavljanje povezav; `PgReplClient` ponuja odhodne logično-replikacijske povezave.

## Uporaba

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Odmevi vsak protokolni okvir po začetnem paketu.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Če ni čakajočih zahtevkov za branje, takoj zapiši nazaj, da se izogne zamudi ACK.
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

Pri večjedrskem delovanju uporabi `#[hio::main(core_cnt = 2, mode = "each")]`; vsako jedro izvaja isto vezavno logiko, s čimer se naslov ponovno uporabi. Celoten primer je v `examples/echo.rs`.

## Vmesniki

### Poslušanje

- `Listener::bind_tcp`: `bind_reused` veže TCP; več jeder lahko veže isti naslov.
- `Listener::bind_uds`: veže soket Unixovega domena; `uds_path(port)` podaja privzeto pot za PostgreSQL.
- `Listener::accept`: sprejme povezavo in po potrebi zaključi `SSLRequest`/TLS usklajevanje, vrne `Incoming::Conn` ali `Incoming::Cancel`.
- `Listener::serve`: vsako sejo obravnava vgrajeno; vzporedne seje se enotno razporejajo prek `anydb_net::CoreServer`.
- `NetCfg`: konfigurira kanal za okvirje, TLS, `TlsMode`, usmerjanje preklica, časovni iztek zagona in `TCP_NODELAY` (privzeto vklopljeno); `tcp_defer_accept`, `keep_alive` in `tcp_user_timeout` ustrezajo `TCP_DEFER_ACCEPT`, `TCP_KEEP*` oziroma `TCP_USER_TIMEOUT`, privzeto so izklopljeni; če backend ne podpira možnosti, se zapiše le odpravljalni dnevnik, sprejemanje pa se ne prekine; `effective_tls_mode` podaja dejansko izvedeno strategijo.
- Poslušanje ne nastavi `SO_RCVBUF`/`SO_SNDBUF`; predpomnilnika za sprejem in pošiljanje se prepustita samodejnemu prilagajanju jedra.

### Seje

- `Conn::read_startup`: prebere začetni paket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipizirano branje in pisanje okvirjev.
- `PgStream::buffered_in`: število predpomnjenih, a še ne porabljenih zahtevkovnih bajtov.
- `PgStream::pending_out`: število odzivnih bajtov, ki čakajo na izpraznitev.
- `Conn::into_idle` / `Conn::from_idle`: dehidracija in obnovitev mirovalne povezave; `PgStream::into_idle` ob preostalih predpomnjenih bajtih za sprejem ali pošiljanje vrne `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrirano, mešano in obvezno TLS; `Require` zavrne nešifriran zagon in preslika v `28000`.
- `TlsSource::pem` / `der`: Izvor potrdila; podprti so datoteke PEM ali DER, ustvarjen med izvajanjem.
- `TlsAcceptorSlot::new` / `with_pool`: Ustvari sprejemnik za to jedro in uporabi skupni pulj predpomnilnikov.
- `TlsAcceptorSlot::reload` / `install`: Ponovno naloži ali zamenja potrdilo.
- `TlsAcceptorSlot::arm_reload`: Samodejna vroča zamenjava ob SIGHUP.

### Preklic in izklop

- `CancelReq`: POD s fiksno dolžino; vsebuje pid, dolžino ključa in 256-bajtni predpomnilnik ključa; `new` preveri območje od 4 do 256 bajtov, `secret_slice` pa izloči veljavno predpono.
- `CancelHub::new`: Za vsako jedro ustvari predal brez zaklepanja.
- `CancelHub::pid_for` / `owner_of` / `route`: Dodeli, določi in usmeri celoten `CancelReq` na podlagi pid; `route_u32` je združljiv s starimi klici brez ključa.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Registracija sej na tem jedru in preverjanja v stalnem času; vnos shranjuje le 16-bajtni MAC; `register_u32` je združljiv s starimi klici.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Na podlagi `pid`, `conn_epoch` in različice protokola brez stanja izpelje `CancelKey`; za neaktivne seje ni treba shranjevati ključa.
- `is_ktls_close_notify`: Prepozna `EIO` na meji kTLS zapisa.
- `serve_cancel`: Na jedru, kjer poteka seja, obdela zahteve za preklic; neuspešno preverjanje ne sproži `AbortToken`.
- `Shutdown`: Klonsira skupne zapornice SIGINT/SIGTERM in oddajo obvestil o zaprtju; `wait` čaka na podlagi dogodkov, `trigger` pa sproži ročno.

### Odjemalec

- `connect_tcp`: Happy Eyeballs v2; ime se najprej razreši v dvojni kup (IPv4/IPv6), nato pa se povezavi tekmujejo prepleteno.
- `connect_uds`: Povezava z lokalnim vtičem.
- `dial`: Enotna izbira glede na `Endpoint`.
- `ReplCfg`, `PgReplClient`: Zažene se z `replication=database`, avtentikacija SCRAM-SHA-256, po želji TLS v uporabniškem prostoru (brez izločanja ključev); `start_replication` pošlje `START_REPLICATION` in bere do `CopyBothResponse`, nato pa pošilja in sprejema `XLogData`, `PrimaryKeepalive` ter `StandbyStatusUpdate`; `stream_mut` omogoči drugim ukazom replikacije ponovno uporabo istega kanala okvirjev.

## Oblikovalske značilnosti

Bralni predpomnilnik se najame iz `BufPool`: prvi blok je fiksnih 4 KiB; če okvir prispe v enem ali dveh branjih, se neposredno izposodi brez kopiranja okvir po okvir. Okvirji, ki presegajo zgornjo mejo pulja 64 KiB, se preselijo v predpomnilnik na kupu, katerega prostornina se podvoji glede na trenutno velikost; branje ima amortizirano zahtevnost O(n). Po popolni porabi se predpomnilniki, večji od štirih bralnih blokov, sprostijo, pisalni predpomnilniki pa se vrnejo takoj po praznjenju. Proste povezave ne zasedajo predpomnilnikov v uporabniškem prostoru.

Zapisno stran se po okvirjih nabira v partijah. Ko partija preseže zmogljivost prvega segmenta, se odpre drugi segment, pri čemer se prvi segment v celoti ne kopira več v večji predpomnilnik; praznjenje z `hio_buf::IoPair` preda oba segmenta enemu klicu `writev`, cevovodni odziv pa običajno povzroči le en sistemski klic.

Konfiguracijo TLS hrani rustls prek `Arc`, kar je edina skupna meja tega crate; po vzpostavitvi povezave vsako jedro ohrani le `Rc<TlsAcceptor>` in `Rc<BufPool>`.

Zahteva za preklic lahko pristane na poljubnem jedru, `CancelHub` pa nabiralnik izbere samo na podlagi pid-a, ne da bi uvedel zaklep; ciljno jedro z primerjavo v stalnem času preveri 16-bajtni MAC ali izpeljani ključ, šele po uspešni preveritvi pa `AbortSource` tega jedra obvesti sejo.

Neposredni TLS z `MSG_PEEK` zazna le en bajt, ne da bi porabil vhodno vrsto; ročice, avtentikacija in kopiranje okvirjev delujejo z isto `PgStream` ter jedrovim predpomnilnikom.
