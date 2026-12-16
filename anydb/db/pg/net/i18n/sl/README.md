# anydb_pg_net

Mrežni dostopni sloj pakete anydb: vsako jedro hio delavca neodvisno posluša na TCP in Unix domenskih vtičih, dokonča pogajanje za zagon PostgreSQL ter nadgradnjo TLS in zagotavlja ponovno uporabljive okvirjene toke, usmerjanje prekinitev med jedri ter urejeno izklopitev.

Edejnojedrni poganjalnik temelji na [hio](https://atomgit.com/net3/hio); vroče poti ne delijo stanja med navoji. Izklop se sproži z opazovalci signalov in preklopom zapiranja brez predpomnilnika—brez obdobjnega opoznavanja.

## Funkcije

- Vsako jedro delavca posluša na isti TCP naslov prek `bind_reused`; operacijsko jedro razporeja povezave v čake na jedro. Ista vmesna plast podpira tudi lokalne vtiče oblike `/tmp/.s.PGSQL.<port>`.
- Začetni paket sprejme poljubno podverzijo glavne verzije 3; podverzije nad 3.2 se predložijo strežniku za nadomestno obdelavo, ki pošlje `NegotiateProtocolVersion`. Prenosna plast ne zavrne zgodaj.
- `SSLRequest` na mestu nadgradi na [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); povezave delijo skupni bazen predpomnilnikov `NetCore::shared_pool()` na jedro.
- Kadar je prvi bajt `0x16`, velja neposredni TLS (`sslnegotiation=direct`): najprej opazimo, da bajti ostanejo v jedrski sprejemni čakalni vrsti; plasti TLS neposredno bere ClientHello brez sklepanja predpona ali čakanja na `SSLRequest`.
- Ko je značilnost `tls` v knjižnici `hio` omogočena, promet potuje prek kTLS: ko se rokovanje konča, ključi prometa se predložijo jedru in TLS stanje uporabniškega prostora se ničelna; `-EIO`, ki ga jedro poroči na mejah zapisa (skupniški `close_notify`), se normalizira v čist EOF.
- `NetCfg::tls_mode` ponuja `Disabled`, `Allow` in `Require`: kadar ni nastavljene potrjevanja, `Allow` stopa na `Disabled`, kar omogoča zagon brez potrjevanja; `Require` za `StartupMessage` v ravnem besedilu vrne SQLSTATE `28000`.
- TLS potrjevanja se na jedro zamenjujejo brez izklopa prek `TlsAcceptorSlot`; SIGHUP sproži ponovni bris datoteke, medtem da se rokovanja v teku nadaljujejo s starim potrjevanjem.
- `PgStream` iz skupine predpomnilnikov posodi blok 4 KiB le ob prvem branju; običajni okviri se ne kopirajo. V mirovanju se ne držijo brsko-pisalni predpomnilniki; mirovanje obdaja le `AsyncReadable::readable()`, časovni iztek pa ne prekine tekočega `io.read`.
- Tako povezave v ravnem besedilu kot kTLS povezave lahko izsušimo v `IdleState` prek `into_idle` in parkiramo v `hio::idle::IdleTcpSet`; `from_idle` ponovno začne nadaljnje branje in vrne `WouldBlock`, ko ostanjo predpomnjeni bajti. Prvo branje ravnega besedila poteka prek `recv_managed()`.
- `CancelHub` usmerja `CancelReq` v jedro seje prek `pid % core_cnt`; `CancelRegistry` shranjuje le 16-bajtni MAC s ključem, `derive_cancel_secret` pa brez stanja izpeljuje ključe iz `pid`, generacije povezave in različice protokola.
- `Shutdown` se sproži prek `watch_shutdown_with` in obvestila o zaprtju kanala `hio::chan`; `wait()` ne uporablja nobenega intervala za opazovanje.
- Odjemalec poenoti vzpostavljanje povezav prek `connect_tcp` (Happy Eyeballs v2) in `connect_uds`; `PgReplClient` zagotavlja odhodne povezave za logično replikacijo.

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
    // Takoj pošlje odgovor, kadar ni čakajočih branj, s čimer se izogne zamudenemu potrdilu.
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

Za večjedrne izvedbene okolice uporabite `#[hio::main(core_cnt = 2, mode = "each")]`; vsako jedro zažene enako logiko vezave, da se naslov deli med jedri. Celoten primer je na voljo v `examples/echo.rs`.

## API

### Sledenje

- `Listener::bind_tcp`: veže TCP prek `bind_reused`; več jeder lahko veže isti naslov.
- `Listener::bind_uds`: veže soket Unixovega domena; `uds_path(port)` vrne privzeto pot za PostgreSQL.
- `Listener::accept`: sprejme povezavo in po potrebi zaključi pogajanja `SSLRequest`/TLS ter vrne `Incoming::Conn` ali `Incoming::Cancel`.
- `Listener::serve`: vsako sejo obravnava neposredno; sočasne seje se enotno razdeljujejo v `anydb_net::CoreServer`.
- `NetCfg`: nastavi kanale za okvire, TLS, `TlsMode`, usmerjanje preklica, časovno omejitev za zagon in `TCP_NODELAY` (privzeto omogočeno); `tcp_defer_accept`, `keep_alive` in `tcp_user_timeout` ustrezajo `TCP_DEFER_ACCEPT`, `TCP_KEEP*` oziroma `TCP_USER_TIMEOUT`, pri čemer so vsi privzeto izklopljeni—if the backend does not support an option, se zapiše odjavno sporočilo, ne da bi se prekinilo sprejemanje povezav; `effective_tls_mode` poroča o dejanski politiki izvajanja.
- Poslušalci ne nastavljajo `SO_RCVBUF`/`SO_SNDBUF`; sprejemni in pošiljalni predpomnilnika sta prepuščena samodejnemu prilagajanju jedra.

### Seje

- `Conn::read_startup`: prebere začetni paket.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipiziran vhodno-izhodni promet okvirjev.
- `PgStream::buffered_in`: število bajtov zahtev v predpomnilniku, ki še niso bili porabljeni.
- `PgStream::pending_out`: število bajtov odzivov, ki čakajo na praznjenje.
- `Conn::into_idle` / `Conn::from_idle`: dehidracija in obnovitev neaktivnih povezav; `PgStream::into_idle` vrne `Error::IdleWouldBlock`, če so pošiljalni ali sprejemni predpomnilnika še vedno polna.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifrirano, mešano in obvezno TLS; `Require` zavrne nešifrirano začetno povezavo in se preslika v `28000`.
- `TlsSource::pem` / `der`: vir potrdila, ki podpira datoteke PEM ali DER, ustvarjene med izvajanjem.
- `TlsAcceptorSlot::new` / `with_pool`: ustvari sprejemnik za to jedro z deljenim predpomnilnikom.
- `TlsAcceptorSlot::reload` / `install`: ponovno naloži ali zamenja potrdilo.
- `TlsAcceptorSlot::arm_reload`: samodejna vroča zamenjava ob signalu SIGHUP.

### Preklic in izklop

- `CancelReq`: POD fiksne velikosti, ki vsebuje pid, dolžino ključa in 256-bajtni predpomnilnik ključa; `new` preveri veljavnost 4 do 256 bajtov, `secret_slice` pa vrne veljavno predpono.
- `CancelHub::new`: ustvari nabiralnik brez zaklepanja za vsako jedro.
- `CancelHub::pid_for` / `owner_of` / `route`: dodeli, poišče in usmeri celoten `CancelReq` po pid; `route_u32` je združljiv s starejšimi klici z ničelnim ključem.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registrira sejo na tem jedru s preverjanjem v konstantnem času; vnosi shranjujejo le 16-bajtni MAC; `register_u32` je združljiv s starejšimi klici.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: brez stanja izpelje `CancelKey` iz `pid`, `conn_epoch` in različice protokola; neaktivne seje ne potrebujejo shranjevanja ključev.
- `is_ktls_close_notify`: zazna `EIO` na mejah zapisov kTLS.
- `serve_cancel`: obravnava zahteve za preklic na jedru, kjer je seja; neuspešna preverjanja ne sprožijo `AbortToken`.
- `Shutdown`: klonira skupno zaklepalo SIGINT/SIGTERM in razširitev za izklop; `wait` blokira na podlagi dogodkov, `trigger` pa ga sproži ročno.

### Odjemalec

- `connect_tcp`: Happy Eyeballs v2, najprej razreši ime gostitelja za dvojni protokolni kup, nato pa prepleta povezave.
- `connect_uds`: poveže se z lokalnim vtičem.
- `dial`: izbere enotno na podlagi `Endpoint`.
- `ReplCfg`, `PgReplClient`: začetek z `replication=database`, avtentikacija SCRAM-SHA-256, neobvezni TLS v uporabniškem prostoru (brez izločanja ključev); `start_replication` pošlje `START_REPLICATION` in porabi do `CopyBothResponse`, nato pa izmenjuje `XLogData`, `PrimaryKeepalive` in `StandbyStatusUpdate`; `stream_mut` drugim replikacijskim ukazom omogoča ponovno uporabo istega kanala okvirjev.

## Glavne značilnosti zasnove

Bralni pomnilniki se najamejo iz `BufPool`: prvi blok je fiksen na 4 KiB, ko pa okvir prispe pri enem ali dveh branjih, ga posodimo neposredno brez kopiranja na okvir. Okviri, ki presegajo mejo skladišča 64 KiB, preklopijo na pomnilnik na kupu, kjer se zmogljivost podvoji glede na trenutno velikost, branja pa imajo amortizirano zahtevnost O(n); po popolni porabi se sprostijo pomnilniki, ki presegajo 4 bralne bloke. Pisalni pomnilniki se vrnejo takoj po praznjenju, neaktivne povezave pa ne hranijo nobenih pomnilnikov v uporabniškem prostoru.

Pisanja se zbirajo v sklope na okvir. Ko sklop preseže zmogljivost prvega segmenta, se odpre drugi segment namesto da bi se celoten prvi segment kopiral v večji pomnilnik; pri praznjenju se oba segmenta predata enemu klicu `writev` prek `hio_buf::IoPair`, zato usklajeni odzivi običajno zahtevajo le en sistemski klic.

Konfiguracije TLS hrani rustls za `Arc`—edino skupno mejo v tem paketu; po vzpostavitvi povezave vsako jedro ohrani le `Rc<TlsAcceptor>` in `Rc<BufPool>`.

Zahteve za preklic lahko prispejo na katero koli jedro; `CancelHub` izbere nabiralnik zgolj na podlagi pid-a, ne da bi uvedel zaklepe. Ciljno jedro preveri 16-bajtni MAC ali izpeljani ključ s primerjavo v konstantnem času in šele po uspešni preveritvi `AbortSource` tega jedra obvesti sejo.

Direktni TLS uporablja `MSG_PEEK` za ogled enega samega bajta, ne da bi porabil vhodno vrsto; ročice, avtentikacija in replikacijski okviri vsi ponovno uporabljajo isti `PgStream` in pomnilniški sklad na jedro.
