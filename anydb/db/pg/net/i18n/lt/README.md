# anydb_pg_net

anydb tinklo prieigos sluoksnis: kiekvienas hio darbo branduolys nepriklausomai klausosi TCP ir Unix domeno soketų, užbaigia PostgreSQL paleidimo derinimą ir TLS atnaujinimą, taip pat teikia pakartotinai panaudojamus suskaidytų srautų mechanizmus, tarpbranduolinį atšaukimų maršrutizavimą ir sklandų sustabdymą.

Remiantis [hio](https://atomgit.com/net3/hio) vieno branduolio vykdomąja aplinka, karštojo kelio kodas nesidalija būsenos duomenimis tarp gijų. Sustabdymą inicijuoja signalų stebėjimas ir nulinio buferio uždarymo transliacija, be periodinio apklausimo.

## Savybės

- Kiekvienas branduolys naudojant `bind_reused` klausosi to paties TCP adreso, o branduolys susiejimus paskirsto skirtingų branduolių eilėms; tas pats sąsajos rinkinys taip pat palaiko vietinius soketus, tokius kaip `/tmp/.s.PGSQL.<port>`.
- Paleidimo paketas priima bet kurį pagrindinės 3 versijos minorinę versiją; minorines versijas, didesnes nei 3.2, perduoda serverio atgaliniam pritaikymui ir siunčia `NegotiateProtocolVersion`, todėl perdavimo sluoksnis jų iš anksto neatmeta.
- `SSLRequest` vietoje atnaujinamas į [hio_tls](https://atomgit.com/net3/hio/tree/main/tls), o susiejimas dalijasi šio branduolio `NetCore::shared_pool()` buferių baseinu.
- Kai pirmasis baitas yra `0x16`, duomenys apdorojami tiesioginiu TLS (`sslnegotiation=direct`) būdu: pirmiausia atliekamas `peek` tyrimas, baitai lieka branduolio priėmimo eilėje, o TLS sluoksnis tiesiogiai nuskaito ClientHello, todėl nereikia jungti prefikso ar laukti `SSLRequest`.
- Įjungus `hio` `tls` savybę, naudojamas kTLS: užbaigus rankos mostą, srauto raktas perduodamas branduoliui, o vartotojo režimo TLS būsena nulinama; branduolio ties įrašo riba pranešamas `-EIO` (kitos pusės `close_notify`) normalizuojamas kaip įprastas EOF.
- `NetCfg::tls_mode` siūlo reikšmes `Disabled`, `Allow` ir `Require`: kai sertifikatas nenustatytas, `Allow` automatiškai pereina į `Disabled`, todėl galima paleisti sistemą be sertifikato; `Require` atveju nešifruotas `StartupMessage` grąžina SQLSTATE `28000`.
- TLS sertifikatas vieno branduolio režimu karštai pakeičiamas naudojant `TlsAcceptorSlot`; SIGHUP sukelia failo perskaitymą, o vykstantys rankos mostai toliau naudoja senąjį sertifikatą.
- `PgStream` tik pirmojo skaitymo metu pasiskolina 4 KiB bloką iš buferių baseino, o įprasti kadrai nekopiavami; beaktyvumo metu jis nelaiko skaitymo ar rašymo buferių, o laukimas apsiriboja `AsyncReadable::readable()`; peržengus laikotarpį vykstantis `io.read` neatšaukiamas.
- Nešifruotus ir kTLS susiejimus galima išdžiovinti naudojant `into_idle` ir paversti `IdleState`, įtraukiant juos į `hio::idle::IdleTcpSet`; `from_idle` atnaujina tolesnį skaitymą, o jei vis dar yra buferiuotų baitų, grąžina `WouldBlock`. Pirmasis nešifruoto susiejimo skaitymas vykdomas per `recv_managed()`.
- `CancelHub` pagal `pid % core_cnt` maršrutizuoja `CancelReq` į sesiją aptarnaujantį branduolį; `CancelRegistry` išsaugo tik 16 baitų raktinį MAC, o `derive_cancel_secret` gali be būsenos sugeneruoti raktą pagal `pid`, susiejimo kartą ir protokolo versiją.
- `Shutdown` sužadina `watch_shutdown_with` ir `hio::chan` uždarymo transliacija, o `wait()` nenaudoja apklausimo intervalo.
- Klientai vienodai naudoja `connect_tcp` (Happy Eyeballs v2) ir `connect_uds` ryšiui užmegzti; `PgReplClient` teikia išeinančius loginės replikacijos susiejimus.

## Naudojimas

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Kiekvieno protokolo kadro po paleidimo paketo atspindėjimas.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Kai nėra laukiančių skaitymo užklausų, duomenys išrašomi iš karto, kad būtų išvengta vėluojančių ACK.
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

Daugiau branduolių aplinkoje naudojamas `#[hio::main(core_cnt = 2, mode = "each")]`, o kiekvienas branduolys vykdo tą pačią susiejimo logiką, kad galėtų pakartotinai panaudoti adresą. Visas pavyzdys pateiktas `examples/echo.rs`.

## Sąsajos

### Klausymasis

- `Listener::bind_tcp`: naudojant `bind_reused` susiejamas TCP; keli branduoliai gali susieti tą patį adresą.
- `Listener::bind_uds`: susiejamas Unix domeno soketas; `uds_path(port)` pateikia numatytąjį PostgreSQL kelią.
- `Listener::accept`: priima susiejimą ir prireikus užbaigia `SSLRequest`/TLS derinimą, grąžindamas `Incoming::Conn` arba `Incoming::Cancel`.
- `Listener::serve`: vietoje apdoroja kiekvieną sesiją; visas lygiagrečias sesijas koordinuoja `anydb_net::CoreServer`.
- `NetCfg`: konfigūruoja kadrų kanalą, TLS, `TlsMode`, atšaukimų maršrutizavimą, paleidimo laukimo laiką ir `TCP_NODELAY` (įjungtą pagal numatymą); `tcp_defer_accept`, `keep_alive` ir `tcp_user_timeout` atitinkamai atitinka `TCP_DEFER_ACCEPT`, `TCP_KEEP*` ir `TCP_USER_TIMEOUT`. Pagal numatymą jie išjungiami, o jei galinė sistema nepalaiko šių parinkčių, tik užrašomos derinimo žinutės, neatšaukiant priėmimo; `effective_tls_mode` nurodo faktiškai taikomą politiką.
- Klausymosi sąsajai nenustatomi `SO_RCVBUF`/`SO_SNDBUF`, todėl siuntimo ir priėmimo buferiai paliekami automatiškai optimizuojami branduolio.

### Sesijos

- `Conn::read_startup`: nuskaito paleidimo paketą.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: tipizuoti kadrų skaitymas ir rašymas.
- `PgStream::buffered_in`: buferiuotų, bet dar nesuvartotų užklausų baitų skaičius.
- `PgStream::pending_out`: laukiančių išvalymo atsakymų baitų skaičius.
- `Conn::into_idle` / `Conn::from_idle`: beaktyvių susiejimų išdžiovinimas ir atkūrimas; `PgStream::into_idle` grąžina `Error::IdleWouldBlock`, jei vis dar yra siuntimo arba priėmimo buferių.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nešifruotas, mišrus ir privalomas TLS; `Require` atmeta nešifruotą paleidimą ir atitinka `28000`.
- `TlsSource::pem` / `der`：sertifikato šaltinis; palaikomi PEM failai arba vykdymo metu generuojami DER duomenys。
- `TlsAcceptorSlot::new` / `with_pool`：sukuria šio branduolio priėmėją, bendrinamas buferių baseinas。
- `TlsAcceptorSlot::reload` / `install`：perskaito iš naujo arba pakeičia sertifikatą。
- `TlsAcceptorSlot::arm_reload`：SIGHUP automatiškai atlieka karštąjį keitimą。

### Atšaukimas ir sustabdymas

- `CancelReq`：fiksuoto dydžio POD, nešantis pid, rakto ilgį ir 256 baitų rakto buferį; `new` patikrina, kad dydis būtų nuo 4 iki 256 baitų, o `secret_slice` paima galiojantį priešdėlį。
- `CancelHub::new`：kiekvienam branduoliui sukuria užraktų nemokamą pašto dėžutę。
- `CancelHub::pid_for` / `owner_of` / `route`：pagal pid priskiria, suranda ir maršrutizuoja visą `CancelReq`; `route_u32` suderinamas su senaisiais skambučiais be rakto。
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`：šio branduolio sesijų registravimas ir pastovaus laiko patikra; įraše saugomas tik 16 baitų MAC; `register_u32` suderinamas su senaisiais skambučiais。
- `CancelRegistry::register_derived` / `derive_cancel_secret`：pagal `pid`, `conn_epoch` ir protokolo versiją be būsenos generuoja `CancelKey`; neaktyvioms sesijoms rakto saugoti nereikia。
- `is_ktls_close_notify`：atpažįsta kTLS įrašo ribą žymintį `EIO`。
- `serve_cancel`：sesijos branduolyje suvartoja atšaukimo užklausą; patikros nesėkmė nesukelia `AbortToken`。
- `Shutdown`：kopijuoja bendrą SIGINT/SIGTERM užsklandą ir uždarymo transliaciją; `wait` laukia įvykio varomai, o `trigger` suaktyvinamas rankiniu būdu。

### Klientas

- `connect_tcp`：Happy Eyeballs v2; vardas pirmiausia išsprendžiamas dvigubą protokolą, tada vykdoma pakaitinė varžyba。
- `connect_uds`：vietinio soketo jungimas。
- `dial`：vieta pagal `Endpoint`。
- `ReplCfg`, `PgReplClient`: paleidžiama su `replication=database`, autentifikacija SCRAM-SHA-256, parinktas naudotojo režimo TLS (raktų ištraukimas neįgalintas); `start_replication` siunčia `START_REPLICATION` ir vartoja iki `CopyBothResponse`, po to siunčia ir priima `XLogData`, `PrimaryKeepalive` bei `StandbyStatusUpdate`; `stream_mut` leidžia kitoms kopijavimo komandoms išnaudoti tą patį kadro kanalą.

## Svarbiausi dizaino punktai

Skaitymo buferiai nuimami iš `BufPool`: pirmas blokas fiksuoto 4 KiB dydžio; kai kadras atkeliauja per vieną ar du skaitymus, jis tiesiog pasiskolinamas, nekuriama kopijų kiekvienam kadrui. Kadrus, viršijančius 64 KiB baseino limitą, atliekama krūvos buferiu; talpa padvejinama pagal dabartinį dydį, skaitymo sudėtingumas amortizuotai – O(n); visiškai sunaudojus, buferiai, turintys daugiau nei 4 skaitymo blokus, išleidžiami, o rašymo buferiai grąžinami iškart po išvalymo; laisvi ryšiai naudotojo režimo buferių neužima.

Rašymo pusė kaupia duomenis kadrų partijomis. Kai partija viršija pirmojo segmento talpą, atidaromas antrasis segmentas, o pirmojo segmento nebekopijuoja į didesnį buferį; išvalymo metu `hio_buf::IoPair` perduoda abu segmentus vienam `writev` iškvietimui, todėl pipeline atsakas paprastai sukelia tik vieną sistemos iškvietimą.

TLS konfigūraciją rustls laiko kaip `Arc` – tai vienintelė bendro naudojimo riba šiame crate; ryšį užmezgus, kiekviename branduolyje lieka tik `Rc<TlsAcceptor>` ir `Rc<BufPool>`.

Atšaukimo prašymas gali atitekti bet kurį branduolį; `CancelHub` gavimo dėžutę pasirenka tik pagal pid, spynų nenaudoja; tikslinis branduolys pastovaus laiko palyginimu patikrina 16 baitų MAC arba išvestinį raktą, o tik praėję patikrinimą vietinis `AbortSource` praneša sesijai.

Tiesioginis TLS per `MSG_PEEK` tik įžiūri vieną baitą, neišnaudojant priėmimo eilės; derinimas, autentifikavimas ir kopijavimo kadrai visais atvejais naudoja tą patį `PgStream` ir pagal branduolius suskirstytą buferių baseiną.
