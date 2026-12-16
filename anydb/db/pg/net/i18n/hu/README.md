# anydb_pg_net

Az anydb hálózati hozzáférési rétege: minden hio-munkamag önállóan figyel TCP- és Unix-domén-socketeken, befejezi a PostgreSQL indítási egyeztetését és a TLS-frissítést, továbbá újrahasznosítható keretezett adatfolyamokat, magok közötti megszakítási útvonalakat és szakszerű leállítást biztosít.

Egy magra épülő futtatókörnyezet a [hio](https://atomgit.com/net3/hio) alapján; a forró útvonalak nem osztanak meg állapotot a szálak között. A leállítást jelfigyelők és egy nulla pufferes bezárási broadcast vezérli – periodikus lekérdezés nélkül.

## Jellemzők

- Minden mag ugyanazon a TCP-címen figyel a `bind_reused` segítségével; a kernel a csatlakozásokat a magonkénti sorok közé osztja el. Ugyanez a felület a `/tmp/.s.PGSQL.<port>` formájú helyi socketeket is támogatja.
- A csatlakozási csomag elfogadja a 3-as főverzió bármelyik mellékverzióját; a 3.2-nél magasabb mellékverziókat a szerverre hagyatkozva továbbítja, amely visszaküldi a `NegotiateProtocolVersion` üzenetet. A szállítási réteg nem utasítja el előre a kapcsolatot.
- A `SSLRequest` helyben frissül a [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) rendszerre; a csatlakozások megosztják a magonkénti `NetCore::shared_pool()` pufferkészletet.
- Ha az első báj `0x16`, közvetlen TLS (`sslnegotiation=direct`) érvénybe lép: először bekukkant, így a bájok a kernel fogadósorában maradnak; a TLS-réteg közvetlenül olvassa a ClientHello-t, előtag-illesztés vagy `SSLRequest` megvárása nélkül.
- Az `hio` `tls` funkciójának engedélyezése mellett a forgalom a kTLS-en halad: a kézfogás befejezése után a forgalmi kulcsokat átadják a kernelnek, a felhasználói tér TLS-állapotát pedig nullázzák; a kernel által rekordhatárokon jelentett `-EIO` (peer `close_notify`) tiszta EOF-ra normalizálódik.
- A `NetCfg::tls_mode` a `Disabled`, `Allow` és `Require` értékeket kínálja: ha nincs tanúsítvány konfigurálva, az `Allow` a `Disabled`-re esik vissza, lehetővé téve a tanúsítvány nélküli indítást; a `Require` sima szövegű `StartupMessage` esetén `28000` SQLSTATE-kódot ad vissza.
- A TLS-tanúsítványok magonként `TlsAcceptorSlot` segítségével cserélhetők forró módban; a SIGHUP a fájl újraolvasását indítja, miközben a folyamatban lévő kézfogások a régi tanúsítvánnyal folytatódnak.
- A `PgStream` csak az első olvasásnál kölcsönöz egy 4 KiB-os blokkot a pufferkészletből; a normál keretek nem másolódnak. Tétlenség esetén sem olvasási, sem írási puffer nem marad fenntartva; a tétlen várakozás kizárólag az `AsyncReadable::readable()`-t burkolja, és az időtúllépés nem szakítja meg a folyamatban lévő `io.read`-et.
- A sima és a kTLS-alapú csatlakozások egyaránt átszerkeszthetők `IdleState` állapotra az `into_idle` segítségével, majd elhelyezhetők az `hio::idle::IdleTcpSet`-ben; az `from_idle` folytatja a további olvasásokat, és `WouldBlock`-ot ad vissza, ha pufferelt bájok maradtak. Az első sima szövegű olvasás a `recv_managed()`-en halad keresztül.
- A `CancelHub` a `pid % core_cnt` alapján routolja a `CancelReq`-ot a session core-jaiba; a `CancelRegistry` csak egy 16 bájtos kulcsolt MAC-ot tárol, a `derive_cancel_secret` pedig állapotok nélkül származtatja a kulcsokat a `pid`-ből, a kapcsolatgenerációból és a protokollverzióból.
- A `Shutdown`-t a `watch_shutdown_with` és az `hio::chan` close broadcast ébreszti; a `wait()` nem használ polloló intervallumot.
- A kliens egyesíti a `connect_tcp` (Happy Eyeballs v2) és a `connect_uds` tárcsázást; a `PgReplClient` kimeneti logikai replikációs kapcsolatokat biztosít.

## Használat

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Visszaküld minden protokollkeretet a startup csomag után.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Ha nincs függő olvasás, azonnal visszaír, elkerülve a késleltetett ACK-t.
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

Többmagos futtatókörnyezethez a `#[hio::main(core_cnt = 2, mode = "each")]` használandó; minden mag ugyanazt a bind logikát futtatja a cím megosztásához. Teljes példát lásd: `examples/echo.rs`.

## API

### Figyelés

- `Listener::bind_tcp`: TCP-kötést hajt végre `bind_reused`-on keresztül; több mag is kötheti ugyanazt a címet.
- `Listener::bind_uds`: Unix domain socket-ot köt; a `uds_path(port)` a PostgreSQL alapértelmezett útvonalát adja vissza.
- `Listener::accept`: kapcsolatot fogad el, és szükség esetén elvégzi az `SSLRequest`/TLS tárgyalást, `Incoming::Conn`-t vagy `Incoming::Cancel`-t visszaadva.
- `Listener::serve`: helyben kezel minden sessiont; a párhuzamos sessionokat egységesen az `anydb_net::CoreServer`-hez rendeli.
- `NetCfg`: beállítja a frame csatornákat, a TLS-t, a `TlsMode`-ot, a cancel routolást, a startup időtúllépést és a `TCP_NODELAY`-t (alapértelmezés szerint engedélyezve); a `tcp_defer_accept`, `keep_alive` és `tcp_user_timeout` rendre a `TCP_DEFER_ACCEPT`, `TCP_KEEP*` és `TCP_USER_TIMEOUT`-nek felel meg, mind alapértelmezés szerint le van kapcsolva – ha a backend nem támogatja az opciót, debug naplót ír, de nem akadályozza meg az accept-eket; az `effective_tls_mode` a tényleges érvényesítési politikát jelenti.
- A hallgatók nem állítják be a `SO_RCVBUF`/`SO_SNDBUF` értékeket; a fogadási és küldési puffereket a kernel automatikus hangolására hagyják.

### Munkamenetek

- `Conn::read_startup`: elolvassa az indítási csomagot.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: típusozott keretbevitel és -kimenet.
- `PgStream::buffered_in`: a pufferelt, de még fel nem használt kérésbájtok száma.
- `PgStream::pending_out`: a kiürítésre váró válaszbájtok száma.
- `Conn::into_idle` / `Conn::from_idle`: az inaktív kapcsolatok dehidratálása és visszaállítása; a `PgStream::into_idle` akkor adja vissza az `Error::IdleWouldBlock` hibát, ha a küldési vagy fogadási pufferben még van adat.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: nem titkosított, vegyes és erőltetett TLS; a `Require` elutasítja a nem titkosított indítást, és a `28000` hibatípushoz van rendelve.
- `TlsSource::pem` / `der`: tanúsítványforrás, amely PEM-fájlokat vagy futás közben generált DER-t támogat.
- `TlsAcceptorSlot::new` / `with_pool`: elfogadó létrehozása ehhez a maghoz, puffermedence megosztásával.
- `TlsAcceptorSlot::reload` / `install`: a tanúsítvány újratöltése vagy lecserélése.
- `TlsAcceptorSlot::arm_reload`: automatikus forrócsere SIGHUP esetén.

### Törlés és leállítás

- `CancelReq`: rögzített méretű POD, amely pidet, a kulcs hosszát és egy 256 bájtos kulcspuffert tartalmaz; a `new` a 4 és 256 bájt közötti hosszt érvényesíti, a `secret_slice` pedig az érvényes előtagot adja vissza.
- `CancelHub::new`: zárolásmentes bejövőpostafiók létrehozása minden maghoz.
- `CancelHub::pid_for` / `owner_of` / `route`: egy teljes `CancelReq` allokálása, megtalálása és útvonalba rendezése pid alapján; a `route_u32` kompatibilis a régebbi, nullkulcsos hívásokkal.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: egy munkamenet regisztrálása ezen a magon állandó idejű érvényesítéssel; a bejegyzések csak egy 16 bájtos MAC-et tárolnak; a `register_u32` kompatibilis a régebbi hívásokkal.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: állapotmentes `CancelKey` levezetése a `pid`, a `conn_epoch` és a protokollverzió alapján; az inaktív munkameneteknek nem kell kulcsokat tárolniuk.
- `is_ktls_close_notify`: az `EIO` észlelése kTLS rekordhatárokon.
- `serve_cancel`: a törlési kérelmek feldolgozása azon a magon, ahol a munkamenet található; az érvényesítési hibák nem váltják ki az `AbortToken`-t.
- `Shutdown`: a megosztott SIGINT/SIGTERM retesz és a leállítási broadcast másolása; a `wait` eseményvezérelten blokkol, a `trigger` pedig kézi indítást kezdeményez.

### Kliens

- `connect_tcp`: Happy Eyeballs v2; először a kettős veremre oldja fel a gazdanév címét, majd váltogatja a kapcsolatok létrehozását.
- `connect_uds`: csatlakozás egy helyi foglalatponthoz.
- `dial`: egyenletes kiválasztás az `Endpoint` alapján.
- `ReplCfg`, `PgReplClient`: `replication=database` beállítással indul, SCRAM-SHA-256 hitelesítést használ, és opcionálisan támogatja a felhasználói téri TLS-t (kulckinyerés nélkül); a `start_replication` elküldi a `START_REPLICATION` parancsot, majd legfeljebb egy `CopyBothResponse` válaszát fogyasztja el, ezután `XLogData`, `PrimaryKeepalive` és `StandbyStatusUpdate` üzeneteket vált; a `stream_mut` lehetővé teszi, hogy más replikációs parancsok is használják ugyanazt a keretcsatornát.

## A tervezés főbb jellemzői

A olvasási puffereket a `BufPool` biztosítja: az első blokk mérete rögzített, 4 KiB, és ha egy keret egy vagy két olvasásnyi időn belül érkezik, közvetlenül kölcsönadható, keretenkénti másolás nélkül. A 64 KiB-es puffertartomány határát meghaladó keretek a heapen foglalnak helyet, ahol a kapacitás a jelenlegi méret alapján megduplázódik, az olvasások pedig amortizáltan O(n) időt igényelnek; teljes fogyasztás után a négy olvasási blokkot meghaladó pufferek felszabadulnak. A kiírási pufferek közvetlenül az ürítés után visszaadásra kerülnek, az inaktív kapcsolatok pedig nem tartanak fenn felhasználói téri puffereket.

A kiírásokat keretenként csoportosítjuk. Ha egy adag meghaladja az első szegmens kapacitását, második szegmenst nyitunk ahelyett, hogy az első teljes tartalmát egy nagyobb pufferré másolnánk; az ürítés során mindkét szegmenst egyetlen `writev` hívásba adja át az `hio_buf::IoPair` segítségével, így a csővezetékes válaszok rendszerint egyetlen rendszerhívást eredményeznek.

A TLS-konfigurációkat a rustls egy `Arc` mögött tárolja – ez az egyetlen osztott határ ebben a crate-ben; a kapcsolat létrehozása után minden mag csak `Rc<TlsAcceptor>` és `Rc<BufPool>` referenciákat őriz.

A megszakítási kérések bármelyik maghoz érkezhetnek; a `CancelHub` kizárólag a pid alapján választ beérkezési postaládát, így nincs szükség zárakra. A célmag konstans idejű összehasonlítással ellenőrzi a 16 bájtos MAC-et vagy a származtatott kulcsot, és csak az ellenőrzés sikere után értesíti a munkamenetet az adott mag `AbortSource`-a.

A közvetlen TLS `MSG_PEEK` használatával vizsgál meg egyetlen bájtot anélkül, hogy elfogyasztaná a fogadási sort; a kézfogások, a hitelesítés és a replikációs keretek mind ugyanazt a `PgStream`-et, valamint a magonkénti puffertartományt használják.
