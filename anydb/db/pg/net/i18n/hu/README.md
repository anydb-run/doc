# anydb_pg_net

Az anydb hálózati hozzáférési rétege: minden hio-munkamag önállóan figyeli a TCP- és Unix-domain socketeket, lefedi a PostgreSQL indítási megegyezést és a TLS-felújítást, valamint újrahasznosítható, keretekre bontott adatfolyamot, magok közötti megszakítási útvonalat és elegáns leállítást biztosít.

Az [hio](https://atomgit.com/net3/hio) alapú egymagos futtatókörnyezet forró útvonalai nem osztanak állapotot szálak között. A leállítást jelfigyelő watch és nulla pufferes zárási broadcast vezérli, időzített lekérdezés nélkül.

## Jellemzők

- Minden mag a `bind_reused` segítségével ugyanarra a TCP-címre hallgat, a kernel pedig a csatlakozásokat a különböző magok sorai közé osztja; ugyanaz a felület a `/tmp/.s.PGSQL.<port>` formájú helyi socketeket is támogatja.
- Az indítási csomag elfogadja a 3-as főverzió bármely mellékverzióját; a 3.2-nél magasabb mellékverziókat a szerver oldali visszaesés kezeli, és `NegotiateProtocolVersion` küldését váltja ki, miközben a transzportréteg nem utasítja el előre.
- Az `SSLRequest` helyben [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) módra frissül; a csatlakozás megosztja a mag `NetCore::shared_pool()` puffermedencéjét.
- Ha az első bájt `0x16`, a közvetlen TLS (`sslnegotiation=direct`) szerinti kezelés történik: először peek segítségével felderít, a bájtok a kernel fogadósorában maradnak, a TLS-réteg pedig közvetlenül olvassa a ClientHello-t, előtag összeillesztése vagy `SSLRequest` megvárása nélkül.
- Az `hio` `tls` jellemzőjének engedélyezése után kTLS kerül használatba: a kézfogás befejezése után a forgalmi kulcsokat átadják a kernelnek, a felhasználói tér TLS-állapota pedig nullázódik; a kernel által a rekordhatárokon jelentett `-EIO` (a másik fél `close_notify`-je) egységesen normál EOF-ként kerül kezelésre.
- A `NetCfg::tls_mode` a következő értékeket kínálja: `Disabled`, `Allow`, `Require`. Tanúsítvány hiányában az `Allow` mód `Disabled`-re esik vissza, így tanúsítvány nélkül is elindítható; a `Require` mód a tiszta szövegű `StartupMessage` esetén SQLSTATE `28000` hibát ad vissza.
- A TLS-tanúsítványok `TlsAcceptorSlot` segítségével, egymagos forró cserével frissíthetők; a SIGHUP újratölti a fájlokat, a folyamatban lévő kézfogások továbbra is a régi tanúsítványt használják.
- A `PgStream` csak az első olvasáskor kölcsönöz 4 KiB-os blokkot a puffermedencéből, normál kereteknél nem történik másolás; üresjáratban nem tart olvasási vagy írási puffereket, az üresjáratos várakozás csak az `AsyncReadable::readable()`-t foglalja el, az időtúllépés pedig nem szakítja meg a folyamatban lévő `io.read` műveletet.
- A tiszta szövegű és kTLS-csatlakozások `into_idle` segítségével `IdleState` állapotba hozhatók, majd a `hio::idle::IdleTcpSet`-be parkolhatók; a `from_idle` folytatja a következő olvasást, és ha maradtak pufferelt bájtok, `WouldBlock`-t ad vissza. A tiszta szövegű csatlakozások első olvasása a `recv_managed()`-on keresztül történik.
- A `CancelHub` a `pid % core_cnt` alapján irányítja a `CancelReq`-eket a munkamenetet kezelő maghoz; a `CancelRegistry` csupán 16 bájt kulcsolt MAC-et tárol, a `derive_cancel_secret` pedig állapotmentesen állít elő kulcsot `pid`, a csatlakozás generációja és a protokollverzió alapján.
- A `Shutdown`-ot a `watch_shutdown_with` és a `hio::chan` zárási broadcast-je ébreszti fel, a `wait()` pedig nem állít be lekérdezési időközöt.
- A kliensek egységesen a `connect_tcp` (Happy Eyeballs v2) és a `connect_uds` segítségével kapcsolódnak; a `PgReplClient` kimeneti logikai replikációs csatlakozást biztosít.

## Használat

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// Az indítási csomag visszaigazolása után minden protokollkeretet visszaküld.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // Ha nincs olvasásra váró kérés, azonnal visszaírja, hogy elkerülje a késleltetett ACK-t.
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

Többmagos futtatáskor a `#[hio::main(core_cnt = 2, mode = "each")]` használata elegendő; minden mag ugyanazt a bekötési logikát hajtja végre, így a cím újrahasznosítható. A teljes példa az `examples/echo.rs` fájlban található.

## Felületek

### Figyelés

- `Listener::bind_tcp`: `bind_reused` segítségével köti meg a TCP-címet; több mag is beköthető ugyanarra a címre.
- `Listener::bind_uds`: Unix-domain socketet köt meg; az `uds_path(port)` megadja a PostgreSQL alapértelmezett elérési útját.
- `Listener::accept`: elfogad egy csatlakozást, szükség esetén lefedi az `SSLRequest`/TLS-megállapodást, majd `Incoming::Conn` vagy `Incoming::Cancel` értéket ad vissza.
- `Listener::serve`: inline módon kezeli az egyes munkameneteket; a párhuzamos munkameneteket egységesen az `anydb_net::CoreServer` ütemezi.
- `NetCfg`: konfigurálja a keretcsatornát, a TLS-t, a `TlsMode`-ot, a megszakítási útvonalat, az indítási időtúllépést és a `TCP_NODELAY`-t (alapértelmezés szerint engedélyezve); a `tcp_defer_accept`, a `keep_alive` és a `tcp_user_timeout` rendre a `TCP_DEFER_ACCEPT`, a `TCP_KEEP*` és a `TCP_USER_TIMEOUT` opciókhoz térképeződik. Alapértelmezés szerint ki vannak kapcsolva; ha a háttérrendszer nem támogatja az opciót, csak debugnapló készül, a fogadás megszakítása nélkül; az `effective_tls_mode` megadja a ténylegesen alkalmazott stratégiát.
- A figyelő nem állít be `SO_RCVBUF`/`SO_SNDBUF` értékeket, hanem a kernel automatikus optimalizálására bízza a fogadási és küldési puffereket.

### Munkamenetek

- `Conn::read_startup`: elolvassa az indítási csomagot.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: típusozott keretolvasás és -írás.
- `PgStream::buffered_in`: a már pufferelt, de még fel nem használt kérésembájtok száma.
- `PgStream::pending_out`: a flush-ra váró válaszembájtok száma.
- `Conn::into_idle` / `Conn::from_idle`: az üresjáratú csatlakozás deaktiválása és visszaállítása; a `PgStream::into_idle` akkor `Error::IdleWouldBlock` hibát ad vissza, ha még vannak küldendő vagy fogadandó pufferelt bájtok.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: tiszta szöveg, vegyes mód és kötelező TLS; a `Require` elutasítja a tiszta szövegű indítást, és `28000`-ra térképezi.
- `TlsSource::pem` / `der`: A tanúsítvány forrása; PEM-fájlt vagy futás közben generált DER-t támogat.
- `TlsAcceptorSlot::new` / `with_pool`: Létrehozza az adott mag acceptorát, megosztott pufferpoollel.
- `TlsAcceptorSlot::reload` / `install`: Újraolvasza vagy lecseréli a tanúsítványt.
- `TlsAcceptorSlot::arm_reload`: SIGHUP jelre automatikus forrócsere.

### Megszakítás és leállítás

- `CancelReq`: Fix hosszúságú POD, amely pidet, kulcshosszt és 256 bájtos kulcspuffert tartalmaz; a `new` 4–256 bájtos intervallumot ellenőriz, a `secret_slice` pedig az érvényes előtagot adja vissza.
- `CancelHub::new`: Zármentes beérkezési postaládát hoz létre minden mag számára.
- `CancelHub::pid_for` / `owner_of` / `route`: A pid alapján kiosztja, meghatározza a tulajdonost és eljuttatja a teljes `CancelReq`-et; a `route_u32` kompatibilis a régi, nulla kulcsú hívásokkal.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: Az adott mag munkamenetének regisztrálása és állandó idejű ellenőrzése; a bejegyzés mindössze 16 bájtos MAC-et tárol; a `register_u32` kompatibilis a régi hívásokkal.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: A `pid`, a `conn_epoch` és a protokollverzió alapján állapotmentesen származtatja a `CancelKey`-t; az inaktív munkemeneteknek nem kell kulcsot tárolniuk.
- `is_ktls_close_notify`: Felismeri a kTLS rekordhatárán jelentkező `EIO`-t.
- `serve_cancel`: A munkemenet magján fogyasztja le a megszakítási kérelmet; a sikertelen ellenőrzés nem vált ki `AbortToken`-t.
- `Shutdown`: Klónozza a megosztott SIGINT/SIGTERM reteszt és a lezárási jelezést; a `wait` eseményvezérelten várakozik, a `trigger` pedig manuálisan aktivál.

### Kliens

- `connect_tcp`: Happy Eyeballs v2; a név először mindkét hálózati verzióra felbontásra kerül, majd a kapcsolati kísérletek váltakozó sorrendben indulnak el.
- `connect_uds`: Helyi szocket kapcsolatteremtése.
- `dial`: Az `Endpoint` alapján egységesen választ.
- `ReplCfg`, `PgReplClient`: `replication=database` beállítással indít, SCRAM-SHA-256 hitelesítést használ, opcionálisan felhasználói térbeli TLS-t támogat (kulcskinyerés nélkül); a `start_replication` elküldi a `START_REPLICATION` parancsot, majd feldolgozza a `CopyBothResponse`-ig érkező adatokat, ezután `XLogData`, `PrimaryKeepalive` és `StandbyStatusUpdate` csomagokat küld és fogad; a `stream_mut` lehetővé teszi, hogy más replikációs parancsok is használják ugyanazt a keretcsatornát.

## Tervezési szempontok

Az olvasási puffer a `BufPool`-ból kerül kölcsönzésre: az első blokk fix 4 KiB-os; ha egy keret egy-két olvasási műveleten belül megérkezik, közvetlenül kölcsönzik anélkül, hogy keretenkénti másolás lenne. A 64 KiB-os pufferkorláton túli keretek heap-pufferre térnek vissza, amelynek kapacitása a jelenlegi méret duplájára nő; az olvasás amortizáltan O(n). Teljes elfogyasztás után a négy olvasási blokkot meghaladó puffereket felszabadítják, a kiírási puffereket flush után azonnal visszaadják; az inaktív kapcsolatok nem foglalnak felhasználói térbeli puffert.

A kiírási oldal keretenként halmozza össze az adatokat. Ha a csomag meghaladja az első szakasz kapacitását, külön második szakaszt nyit, és az első szakaszt már nem másolja át egy nagyobb pufferbe; az flush az `hio_buf::IoPair` segítségével mindkét szakaszt egyetlen `writev`-be adja, így a pipeline-válasz rendszerint csak egy rendszerhívást eredményez.

A TLS-konfigurációt a rustls `Arc`-cel kezeli; ez a crate egyetlen megosztott határa. A kapcsolat létrejötte után minden mag csak `Rc<TlsAcceptor>`-t és `Rc<BufPool>`-t tart meg.

A megszakítási kérelmek bármelyik maghoz érkezhetnek; a `CancelHub` kizárólag a pid alapján választja ki a beérkezési postaládát, zár nélkül. A célmag állandó idejű összehasonlítással ellenőrzi a 16 bájtos MAC-et vagy a származtatott kulcsot; csak sikeres ellenőrzés után értesíti a munkemenetet az adott mag `AbortSource`-a.

A közvetlen TLS a `MSG_PEEK` segítségével mindössze egy bájtot vizsgál meg anélkül, hogy elfogyasztana a fogadói sorból; a kézfogás, a hitelesítés és a replikációs keretek mind ugyanazt a `PgStream`-et és a magonkénti pufferpoolt használják.
