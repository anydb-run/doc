# anydb_pg_net

Kiekvieno „anydb“ tinklo prieigos sluoksnio „hio“ darbinis branduolys savarankiškai klausosi TCP ir Unix srities soketų, užbaigia PostgreSQL paleidimo derinimą ir TLS atnaujinimą, taip pat teikia pakartotinai panaudojamus kadravimo srautus, tarp branduolių vykdomą atšaukimo maršrutizavimą ir sklandaus išjungimo galimybes.

Vieno branduolio vykdomoji aplinka, pagrįsta [hio](https://atomgit.com/net3/hio); karštuoju keliu tarp gijų nesidalijama jokia būsena. Išjungimą inicijuoja signalų klausymasis ir nulinio buferio uždarymo transliacija – periodinio apklausimo nereikia.

## Funkcijos

- Kiekvienas branduolys per `bind_reused` klausosi tos pačios TCP adresacijos; branduolys susiejimus paskirsto atskirų branduolių eilėms. Tas pats sąsajos taškas taip pat palaiko vietinius soketus, pavyzdžiui, `/tmp/.s.PGSQL.<port>`.
- Paleidimo paketas priima bet kurią pagrindinės 3 versijos minorinę versiją; minorinės versijos, aukštesnės už 3.2, perduodamos serverio atgaliniam apdorojimui, o serveris išsiunčia `NegotiateProtocolVersion`. Transmisijos sluoksnis jų iš anksto neatmeta.
- `SSLRequest` vietoje atnaujinamas į [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); susiejimai dalijasi visų branduolių `NetCore::shared_pool()` buferių baseinu.
- Kai pirmasis baitas yra `0x16`, tai yra tiesioginis TLS (`sslnegotiation=direct`): pirmiausia atliekamas žvilgtelėjimas (peek), kad šie baitai liktų branduolio priėmimo eilėje; TLS sluoksnis tiesiogiai skaito ClientHello, nereikia jungti prefikso ar laukti `SSLRequest`.
- Įjungus `hio` funkciją `tls`, srautas perduodamas per kTLS: užbaigus derinimą srauto raktas perduodamas branduoliui, o vartotojo režimo TLS būsena išvaloma; branduolio dėl įrašo ribos (priešingo galo `close_notify`) praneštas `-EIO` standartizuojamas kaip švarus EOF.
- `NetCfg::tls_mode` siūlo `Disabled`, `Allow` ir `Require`: kai sertifikatas nenustatytas, `Allow` nuleidžiamas iki `Disabled`, todėl galima paleisti be sertifikato; dėl nešifruoto `StartupMessage` reikšmė `Require` grąžina SQLSTATE `28000`.
- TLS sertifikatai per `TlsAcceptorSlot` karštuoju būdu keičiami pagal branduolius; SIGHUP sukelia failo perskaitymą, o vykstantis derinimas toliau naudoja senąjį sertifikatą.
- `PgStream` tik pirmojo skaitymo metu pasiskolina 4 KiB bloką iš buferių baseino; įprasti kadrai nekopijuojami. Nebūdamas užimtas, jis nelaiko jokių skaitymo ar rašymo buferių; laukimas neapima nieko, išskyrus `AsyncReadable::readable()`, o peržengus laiką vykstantis `io.read` neatšaukiamas.
- Ir nešifruotus, ir kTLS susiejimus galima per `into_idle` išdžiovinti iki `IdleState` ir pristabdyti `hio::idle::IdleTcpSet`; `from_idle` atnaujina tolesnį skaitymą, o jei buferyje dar yra baitų, grąžina `WouldBlock`. Pirmasis nešifruotas skaitymas eina per `recv_managed()`.
- `CancelHub` pagal `pid % core_cnt` maršrutizuoja `CancelReq` į sesijos branduolį; `CancelRegistry` saugo tik 16 baitų MAC su raktu, o `derive_cancel_secret` be būsenos generuoja raktą iš `pid`, susiejimo kartotės ir protokolo versijos.
- `Shutdown` sužadina `watch_shutdown_with` ir `hio::chan` uždarymo transliacija; `wait()` nenaudoja apklausos intervalo.
- Klientas suvienodino `connect_tcp` (Happy Eyeballs v2) ir `connect_uds` jungimo logiką; `PgReplClient` teikia išeinančios logikos kopijavimo susiejimą.

## Naudojimas

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Atkartoja kiekvieną protokolo kadrą po pradžios paketo.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Kai nėra laukiančių skaitomų duomenų, iškart parašykite atsakymą, kad išvengtumėte vėluojančių patvirtinimų.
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

Daugiabranduolinei vykdomajai aplinkai naudokite `#[hio::main(core_cnt = 2, mode = "each")]`; kiekvienas branduolys vykdo tą pačią susiejimo logiką, kad bendrintų adresą. Visą pavyzdį žr. `examples/echo.rs`.

## API

### Klausymas

- `Listener::bind_tcp`: susiejimas per `bind_reused`; keli branduoliai gali susieti tą pačią adresaciją.
- `Listener::bind_uds`: susiejimas su Unix srities soketu; `uds_path(port)` sugeneruoja numatytąjį PostgreSQL kelią.
- `Listener::accept`: priima jungtį ir, jei reikia, užbaigia `SSLRequest`/TLS derinimą, grąžindama `Incoming::Conn` arba `Incoming::Cancel`.
- `Listener::serve`: nuosekliai apdoroja kiekvieną sesiją; kartu vykstančios sesijos paskirstomos `anydb_net::CoreServer`.
- `NetCfg`: konfigūruoja kadravimo kanalą, TLS, `TlsMode`, atšaukimo maršrutizavimą, paleidimo laukimo laiką ir `TCP_NODELAY` (numatytasis – įjungtas); `tcp_defer_accept`, `keep_alive` ir `tcp_user_timeout` atitinkamai atitinka `TCP_DEFER_ACCEPT`, `TCP_KEEP*` ir `TCP_USER_TIMEOUT`, o numatytasis – visi išjungti. Jei galinė sistema nepalaiko tam tikros parinkties, tik užrašomas derinimo žurnalas, nenutrūkstant susiejimų priėmimo; `effective_tls_mode` praneša apie faktiškai taikomą politiką.
- Klausytojas nenustato `SO_RCVBUF`/`SO_SNDBUF`; priėmimo ir siuntimo buferius automatiškai optimizuoja branduolys.

### Sesijos

- `Conn::read_startup`: skaito paleidimo paketą.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipizuotų kadrų įvestis ir išvestis.
- `PgStream::buffered_in`: jau įbuferuotų, bet dar neapdorotų užklausų baitų skaičius.
- `PgStream::pending_out`: laukiančių išsiųsti atsakymų baitų skaičius.
- `Conn::into_idle` / `Conn::from_idle`: išskiria ir atkuria neaktyvaus susiejimo būseną; jei siuntimo arba priėmimo buferyje dar yra duomenų, `PgStream::into_idle` grąžina `Error::IdleWouldBlock`.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifruotas, mišrus ir privalomas TLS; `Require` atmeta nešifruotą paleidimą ir jį atitinka `28000`.
- `TlsSource::pem` / `der`: sertifikato šaltinis, palaikantis PEM failus arba veikimo metu generuojamą DER.
- `TlsAcceptorSlot::new` / `with_pool`: sukuria TLS priėmėją šiam branduoliui, bendrina buferių baseiną.
- `TlsAcceptorSlot::reload` / `install`: iš naujo įkelia arba pakeičia sertifikatą.
- `TlsAcceptorSlot::arm_reload`: gavus SIGHUP automatiškai atlieka karštąjį pakeitimą.

### Atšaukimas ir uždarymas

- `CancelReq`: fiksuoto dydžio POD, apimantis pid, rakto ilgį ir 256 baitų rakto buferį; `new` patikrina 4–256 baitų, o `secret_slice` grąžina galiojantį priešdėlį.
- `CancelHub::new`: kiekvienam branduoliui sukuria užraktų neturintį pašto dėžutę.
- `CancelHub::pid_for` / `owner_of` / `route`: pagal pid paskirsto, suranda ir nukreipia visą `CancelReq`; `route_u32` suderinamas su senesnėmis iškvietimo versijomis be rakto.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: šiame branduolyje registruoja sesiją, naudodamas pastovaus laiko patikrą; įraše saugomas tik 16 baitų MAC; `register_u32` suderinamas su senesnėmis versijomis.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: be būsenos iš `pid`, `conn_epoch` ir protokolo versijos išvedamas `CancelKey`; neaktyvioms sesijoms rakto saugoti nereikia.
- `is_ktls_close_notify`: kTLS įrašo riboje aptinka `EIO`.
- `serve_cancel`: apdoroja atšaukimo užklausą tame branduolyje, kuriame yra sesija; patikros nesėkmė nesukelia `AbortToken`.
- `Shutdown`: klonuoja bendrą SIGINT/SIGTERM užsklaidą ir uždarymo transliaciją; `wait` blokuoja įvykių principu, o `trigger` suaktyvinamas rankiniu būdu.

### Klientas

- `connect_tcp`: Happy Eyeballs v2 – pirmiausia išsprendžia hostname, kad būtų palaikomos abi IP versijos, tada nuosekliai kuria ryšius.
- `connect_uds`: prisijungia prie vietinio soketo.
- `dial`: tolygiai pasirenka remdamasis `Endpoint`.
- `ReplCfg`, `PgReplClient`: paleidžiami su `replication=database`, naudoja SCRAM-SHA-256 autentifikaciją ir gali pasirinkti naudotojo erdvės TLS (be rakto išgavimo); `start_replication` nusiunčia `START_REPLICATION` ir priima duomenis iki `CopyBothResponse`, o tada mainosi `XLogData`, `PrimaryKeepalive` ir `StandbyStatusUpdate`; `stream_mut` leidžia kitiems replikacijos komandoms naudoti tą patį kadrų kanalą.

## Svarbiausi dizaino sprendimai

Skaitymo buferiai nuomojami iš `BufPool`: pirmasis blokas yra fiksuoto dydžio – 4 KiB, o jei kadras gaunamas per vieną ar du skaitymo

Rašymas vykdomas kadrų partijomis. Kai dalis viršija pirmojo segmento talpą, skiriamas antrasis segmentas, o ne visas pirmasis kopijuojamas į didesnį buferį; atnaujinimo metu `hio_buf::IoPair` abu segmentus perduoda vienam `writev` kvietimui, todėl konvejerio režimo atsakymui paprastai pakanka vieno sistemos kvietimo.

TLS konfigūraciją rustls laiko per `Arc` — tai vienintelė bendro naudojimo riba šiame crate; užmezgus ryšį, kiekvienoje šerdyje lieka tik `Rc<TlsAcceptor>` ir `Rc<BufPool>`.

Atšaukimo užklausą gali priimti bet kuri šerdis; `CancelHub` gavimo dėžutę pasirenka tik pagal pid ir nenaudoja jokių spynų. Tikslinė šerdis pastoviu laiku palygindama patikrina 16 baitų MAC arba išvestinį raktą ir tik patikrinimą praeidusi per savo `AbortSource` praneša sesijai.

Tiesioginis TLS su `MSG_PEEK` apžiūri vieną baitą neišnaudodamas priėmimo eilės; derinimui, autentifikavimui ir kopijavimo kadrui naudojamas tas pats `PgStream` bei kiekvienos šerdies buferių baseinas.
