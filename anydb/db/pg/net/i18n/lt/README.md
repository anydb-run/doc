# anydb_pg_net

anydb tinklo prieigos sluoksnis: kiekvienas hio darbinis branduolys savarankiškai klausosi TCP ir Unix domeno soketų, užbaigia PostgreSQL paleidimo derinimą ir TLS atnaujinimą, taip pat teikia pakartotinai naudojamus į rėmelius suskaidytus srautus, tarp branduolių nukreipiamą užsakymų nutraukimą ir sklandų užsidarymą.

Pagrįstas vieno branduolio veikimo aplinka, naudojanti [hio](https://atomgit.com/net3/hio); sparčiai vykdomuose keliuose tarp gijų nesidalijama jokia būsena. Užsidarymą inicijuoja signalų stebėjimai ir nulinio buferio uždarymo transliacija – periodinis apklausimas nenaudojamas.

## Funkcijos

- Kiekvienas branduolys klausosi to paties TCP adreso per `bind_reused`; branduolys paskirsto ryšius atskiroms branduolio eilėms. Tą patį sąsają taip pat galima naudoti vietiniams soketams, turintiems formatą `/tmp/.s.PGSQL.<port>`.
- Paleidimo paketas priima bet kurią 3 pagrindinės versijos minorinę versiją; minorinės versijos, didesnės už 3.2, perduodamos serveriui atlikti atsarginį derinimą, kuris siunčia `NegotiateProtocolVersion`. Transporto sluoksnis neatmeta ryšio anksti.
- `SSLRequest` vietoje atnaujinamas į [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); ryšiai dalijasi kiekvieno branduolio `NetCore::shared_pool()` buferių baseinu.
- Kai pirmasis baitas yra `0x16`, taikomas tiesioginis TLS (`sslnegotiation=direct`): pirmiausia atliekamas baitų peržiūrėjimas, kad jie liktų branduolio priėmimo eilėje; TLS sluoksnis tiesiogiai skaito `ClientHello` be prefikso sujungimo ar laukimo, kol ateis `SSLRequest`.
- Įjungus `hio` funkciją `tls`, srautas eina per kTLS: pasibaigus derinimui, srauto raktai perduodami branduoliui, o vartotojo erdvės TLS būsena išvaloma į nulį; branduolio praneštas `-EIO` įrašų ribose (kai pašalinis galas siunčia `close_notify`) normalizuojamas į sklandų EOF.
- `NetCfg::tls_mode` siūlo reikšmes `Disabled`, `Allow` ir `Require`: kai sertifikatas nenustatytas, `Allow` automatiškai pereina į `Disabled`, leidžiant paleisti be sertifikato; `Require` grąžina SQLSTATE `28000`, kai gaunamas nešifruotas `StartupMessage`.
- TLS sertifikatai kiekviename branduolyje keičiami karštuoju būdu per `TlsAcceptorSlot`; signalas `SIGHUP` sukelia failo perskaitymą, o vykstantys derinimai tęsiami naudojant senąjį sertifikatą.
- `PgStream` skolina 4 KiB bloką iš buferių baseino tik atliekant pirmąjį skaitymą; įprasti kadrai nekopyvami. Nebuvejančioje būsenoje skaitymo ar rašymo buferiai nelaikomi; laukimas apima tik `AsyncReadable::readable()`, o laiko limitas nenutraukia vykdomo `io.read`.
- Tiek nešifruotus, tiek per kTLS vykstančius ryšius galima perjungti į `IdleState` naudojant `into_idle` ir laikyti `hio::idle::IdleTcpSet`; `from_idle` atnaujina tolesnius skaitymus ir grąžina `WouldBlock`, jei liko buferiuotų baitų. Pirmasis nešifruotas skaitymas vykdomas per `recv_managed()`.
- `CancelHub` maršrutuoja `CancelReq` į sesijos branduolį per `pid % core_cnt`; `CancelRegistry` saugo tik 16 baitų raktinį MAC, o `derive_cancel_secret` nepriklausomai nuo būsenos išveda raktais iš `pid`, ryšio generacijos ir protokolo versijos.
- `Shutdown` pažadinamas per `watch_shutdown_with` ir `hio::chan` uždarymo transliaciją; `wait()` nenaudoja apklausos intervalo.
- Klientas sujungia `connect_tcp` (Happy Eyeballs v2) ir `connect_uds` skambinimą; `PgReplClient` suteikia išeinančius loginės replikacijos ryšius.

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
    // Iškart atsiunčia, kai nėra laukiančių skaitymų, išvengiant pavėluoto ACK.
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

Kai naudojama kelių branduolių vykdomoji aplinka, naudokite `#[hio::main(core_cnt = 2, mode = "each")]`; kiekvienas branduolys vykdo tą pačią prisijungimo logiką, kad galėtų bendrinti adresą. Išsamų pavyzdį rasite `examples/echo.rs`.

## API

### Klausymas

- `Listener::bind_tcp`: prisijungia prie TCP, naudodama `bind_reused`; keli branduoliai gali prisijungti prie to paties adreso.
- `Listener::bind_uds`: prisijungia prie Unix domeno soketo; `uds_path(port)` grąžina numatytąjį PostgreSQL kelią.
- `Listener::accept`: priima jungtį ir, jei reikia, užbaigia `SSLRequest`/TLS derinimą, grąžindama `Incoming::Conn` arba `Incoming::Cancel`.
- `Listener::serve`: kiekvieną sesiją apdoroja tiesiogiai; lygiagrečios sesijos vienodai perduodamos `anydb_net::CoreServer`.
- `NetCfg`: konfigūruoja kadrų kanalus, TLS, `TlsMode`, atšaukimo maršrutizavimą, paleidimo laukimo laiką ir `TCP_NODELAY` (įjungtas pagal numatytuosius nustatymus); `tcp_defer_accept`, `keep_alive` ir `tcp_user_timeout` atitinkamai atitinka `TCP_DEFER_ACCEPT`, `TCP_KEEP*` ir `TCP_USER_TIMEOUT`, o visi šie parametrai pagal numatytuosius nustatymus yra išjungti. Jei galinė sistema nepalaiko kokio nors parametro, užrašomas derinimo žurnalas, tačiau prisijungimai nenutraukiami; `effective_tls_mode` nurodo faktiškai taikomą politiką.
- Klausytojai nenustato `SO_RCVBUF`/`SO_SNDBUF`; priėmimo ir siuntimo buferiai paliekami branduolio automatiniam derinimui.

### Sesijos

- `Conn::read_startup`: skaito paleidimo pakotę.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipizuotų rėmelių I/O.
- `PgStream::buffered_in`: paklaupų, kurios yra buferizuotos, bet dar nesuvartotos, skaičius.
- `PgStream::pending_out`: atsakymo baitynių, laukiančių išvalymo, skaičius.
- `Conn::into_idle` / `Conn::from_idle`: išsaugoti ir atstatyti neaktyvias jungtis; `PgStream::into_idle` grąžina `Error::IdleWouldBlock`, kai siuntimo arba priėmimo buferiai vis dar yra.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: paprasto teksto, mišrus ir privalomas TLS; `Require` atmesto paprasto teksto paleidimą ir atitinka `28000`.
- `TlsSource::pem` / `der`: sertifikato šaltinis, palaikantis PEM failus arba veikimo metu generuojamą DER.
- `TlsAcceptorSlot::new` / `with_pool`: sukurti priėmėją šiam branduoliui, bendrinant buferių bazę.
- `TlsAcceptorSlot::reload` / `install`: perkrauti arba pakeisti sertifikatą.
- `TlsAcceptorSlot::arm_reload`: automatinis karšto pakeitimo režimas gavus SIGHUP.

### Atšaukimas ir užbaigimas

- `CancelReq`: fiksuoto dydžio POD, nešantis pid, raktų ilgį ir 256 baitynių raktų buferį; `new` patikrina 4–256 baitynių, `secret_slice` grąžina galiojantį priešgalį.
- `CancelHub::new`: sukurti be užrakšto įėjimo dėžutę kiekvienam branduoliui.
- `CancelHub::pid_for` / `owner_of` / `route`: paskirstyti, surasti ir nukreipti pilną `CancelReq` pagal pid; `route_u32` suderinamas su senesniais be raktų kvietimais.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: registruoti sesiją šiam branduoliui su pastovaus laiko patikrinimu; įrašai saugo tik 16 baitynių MAC; `register_u32` suderinamas su senesniais kvietimais.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: be būsenos išvesti `CancelKey` iš `pid`, `conn_epoch` ir protokolo versijos; neaktyviosioms sesijoms nereikia saugoti raktų.
- `is_ktls_close_notify`: aptikti `EIO` kTLS įrašo ribose.
- `serve_cancel`: apdoroti atšaukimo prašymus branduolyje, kuriame yra sesija; patikrinimo nesėkmės nesukelia `AbortToken`.
- `Shutdown`: klonuoti bendrą SIGINT/SIGTERM užrakinimą ir užbaigimo transliaciją; `wait` blokuoja įvykių pagrindu, `trigger` inicijuojamas rankiniu būdu.

### Klientas

- `connect_tcp`: Happy Eyeballs v2, pirmiausia išsprendžia domeno vardą dvigubo stack atveju, tada maisija jungtis.
- `connect_uds`: prisijungti prie vietinio lizdo.
- `dial`: vienodai pasirinkti pagal `Endpoint`.
- `ReplCfg`, `PgReplClient`: prasideda su `replication=database`, SCRAM-SHA-256 autentifikavimu, neprivalomu naudotojo erdvės TLS (be raktų išgavimo); `start_replication` siunčia `START_REPLICATION` ir suvartoja iki `CopyBothResponse`, tada mainosi `XLogData`, `PrimaryKeepalive` ir `StandbyStatusUpdate`; `stream_mut` leidžia kitoms replikacijos komandoms pernaudoti tą patį rėmelio kanalą.

## Projektavimo ypatumai

Skaitymo buferiai nuomojami iš `BufPool`: pirmasis blokas fiksuotas 4 KiB, o kai rėmelis atvyksta per vieną ar du skaitymus, jis tiesiogiai pasiskolinamas be kopijavimo kiekvienam rėmeliui. Rėmeliai, viršijantys 64 KiB baseino limitą, pereina prie krūvos buferio, kurio talpa dvigubinama pagal dabartinį dydį, o skaitymai atliekami amortizuotame O(n) laiku; visiškai sunaudojus, buferiai, viršijantys 4 skaitymo blokus, atleidžiami. Rašymo buferiai grąžinami iškart po išvalymo, o neaktyvūs ryšiai nelaiko jokių naudotojo erdvės buferių.

Rašymai grupuojami pagal rėmelį. Kai grupė viršija pirmojo segmento talpą, atidaromas antrasis segmentas, o ne kopijuojamas visas pirmasis segmentas į didesnį buferį; išvalymas perduoda abu segmentus vienam `writev` per `hio_buf::IoPair`, todėl konvejeriniai atsakymai paprastai sukelia vieną sistemos kvietimą.

TLS konfigūracijos rustls laiko už `Arc` – tai vienintelė bendra riba šiame krate; užmezgus ryšį, kiekvienas branduolys išlaiko tik `Rc<TlsAcceptor>` ir `Rc<BufPool>`.

Atšaukimo prašymai gali patekti į bet kurį branduolį; `CancelHub` pasirenka pašto dėžutę tik pagal pid, nenaudodamas jokių užraktų. Tikslinis branduolys patikrina 16 baitų MAC arba išvestinį raktą pastovaus laiko palyginimu, ir tik po patikrinimo šio branduolio `AbortSource` praneša sesijai.

Tiesioginis TLS naudoja `MSG_PEEK`, kad patikrintų vieną baitą nesuvartojant priėmimo eilutės; rankšukai, autentifikavimas ir replikacijos rėmeliai visi pernaudoja tą patį `PgStream` ir kiekvieno branduolio buferių baseiną.
