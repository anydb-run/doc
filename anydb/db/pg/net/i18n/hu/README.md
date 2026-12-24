# anydb_pg_net

Az anydb hálózati hozzáférési rétege: minden hio munkamag önállóan figyel TCP és Unix domain socket-eket, végrehajtja a PostgreSQL indítási egyeztetést és a TLS-felbővítést, továbbá biztosít újrafelhasználható keretezett streameket, magok közötti cancel útválasztást és finom leállítási képességet.

Egy magos futásidő [hio](https://atomgit.com/net3/hio) alapokon; a kritikus útvonalakon nincs állapotmegosztás szálak között. A leállítást jel-figyelés és nullpufferes lezárás-broadcast hajtja – nem szükséges periódikus polling.

## Jellemzők

- Minden mag ugyanazt a TCP-címet figyeli `bind_reused`-on keresztül; a kernel a kapcsolatokat a magok sorrendjére osztja. Ugyanaz az interfész helyi socket-eket is támogat a `/tmp/.s.PGSQL.<port>` formában.
- Az indítási csomag a 3-as főverzió bármely mellékverzióját elfogadja; a 3.2 feletti mellékverziókat a kiszolgáló fallback-kezelési mechanizmusa veszi át, és a kiszolgáló ekkor `NegotiateProtocolVersion`-t küld. Az átviteli réteg nem utasítja el előre.
- `SSLRequest` helyben [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)-felbővítést hajt végre; a kapcsolatok a magok `NetCore::shared_pool()` pufferpoolját használják.
- Ha az első byte `0x16`, akkor közvetlen TLS (`sslnegotiation=direct`): először peek-elünk, hogy ezek a byte-ok megmaradjanak a kernel fogadó sorában; a TLS-réteg közvetlenül olvassa a ClientHello-t, előtag-összeillesztés vagy `SSLRequest` várakozás nélkül.
- A `hio` `tls` feature-ának engedélyezése esetén a forgalom kTLS-en keresztül fut: a handshake befejezése után a forgalomkulcsokat a kernelnek adjuk át, és nullázzuk a user-space TLS állapotot; a kernel rekordhatárokon (távoli `close_notify`) jelentett `-EIO`-t tiszta EOF-nak normalizáljuk.
- A `NetCfg::tls_mode` a `Disabled`, `Allow` és `Require` módokat biztosítja: ha nincs tanúsítvány beállítva, az `Allow` `Disabled`-re esik, így nullatitus-ú indítást tesz lehetővé; sima `StartupMessage` esetén a `Require` SQLSTATE `28000`-t ad.
- A TLS tanúsítványokat a `TlsAcceptorSlot` magonként cserélheti forró állapotban; a SIGHUP újrakeresi a fájlokat, a folyamatban lévő handshake pedig továbbra is a régi tanúsítványt használja.
- A `PgStream` csak az első olvasásnál kölcsönöz egy 4 KiB-os blokkot a pufferpoolból; a normál frame-eket nem másolja. Nyugalmi állapotban nem tart sem olvasási, sem írási buffert; a nyugalmi várakozás csak az `AsyncReadable::readable()`-t csomagolja be, a timeout nem szünteti meg a folyamatban lévő `io.read`-ot.
- Sima és kTLS kapcsolatok egyaránt `into_idle`-deszállíthatók `IdleState`-ba, és parkolhatók `hio::idle::IdleTcpSet`-en; a `from_idle` visszaállítja a további olvasást, és ha a pufferben még byte-ok vannak, `WouldBlock`-et ad. Az első sima olvasás a `recv_managed()`-t követi.
- A `CancelHub` a `pid % core_cnt` alapján útválasztja a `CancelReq`-t a session magjához; a `CancelRegistry` csak 16 byte-os, kulccsal ellátott MAC-ot tárol, a `derive_cancel_secret` pedig stateless-ül vezeti ki a kulcsot a `pid`, a kapcsolat generációja és a protokollverzió alapján.
- A `Shutdown`-t a `watch_shutdown_with` és a `hio::chan` lezárás-broadcast ébreszt; a `wait()` polling intervallum nélkül működik.
- A klienst a `connect_tcp` (Happy Eyeballs v2) és `connect_uds` dialógia-logikáját egyesítette; a `PgReplClient` kimenő logikai replikációs kapcsolatot biztosít.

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
    // Nincs olvasandó adat esetén azonnal írjuk vissza, hogy elkerüljük a megerősítési késleltetést.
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

Többmagos futásidő esetén használd a `#[hio::main(core_cnt = 2, mode = "each")]` attribútumot; minden mag azonos kötési logikát fut, hogy osztható címet biztosítson. Teljes minta: `examples/echo.rs`.

## API

### Figyelés

- `Listener::bind_tcp`: `bind_reused`-on keresztüli TCP-kötés; több mag ugyanarra a címre köthet.
- `Listener::bind_uds`: Unix domain socket-kötés; az `uds_path(port)` a PostgreSQL alapértelmezett útvonalát generálja.
- `Listener::accept`: kapcsolatot fogad el, és szükség esetén elvégzi az `SSLRequest`/TLS tárgyalást, `Incoming::Conn`-t vagy `Incoming::Cancel`-t visszaadva.
- `Listener::serve`: session-eket sorrendben kezel; a párhuzamos session-eket egyben `anydb_net::CoreServer`-re dispatcheli.
- `NetCfg`: frame-csatorna, TLS, `TlsMode`, cancel útválasztás, indítási timeout és `TCP_NODELAY` (alapértelmezésben engedélyezett) konfigurálása; a `tcp_defer_accept`, `keep_alive`, `tcp_user_timeout` a `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, `TCP_USER_TIMEOUT`-hez illik, alapértelmezésben mind kikapcsolva – ha a backend nem támogat egy opciót, csak debug-napot ír, nem szakítja meg a kapcsolatfogadást; az `effective_tls_mode` a ténylegesen hatályos stratégiát jelenti.
- A listener nem állít be `SO_RCVBUF`/`SO_SNDBUF`-ot; a fogadó és küldő buffereket a kernel automatikusan optimalizálja.

### Munkamenetek

- `Conn::read_startup`: indítási csomag beolvasása.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: típusos frame I/O.
- `PgStream::buffered_in`: pufferezett, de még feldolgozatlan kérés byte-ainak száma.
- `PgStream::pending_out`: flush-ot váró válasz byte-ainak száma.
- `Conn::into_idle` / `Conn::from_idle`: nyugalmi állapot kinyerése és visszaállítása; ha a küldő vagy fogadó pufferben még byte-ok vannak, a `PgStream::into_idle` `Error::IdleWouldBlock`-et ad.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: sima, kevert és kötelező TLS; a `Require` a sima indítást elutasítja és `28000`-re leképezi.
- `TlsSource::pem` / `der`: tanúsítványforrás, amely PEM-fájlokat vagy futás közben generált DER-t támogat.
- `TlsAcceptorSlot::new` / `with_pool`: TLS-elfogadó létrehozása ehhez a maghoz, megosztott pufferpool használatával.
- `TlsAcceptorSlot::reload` / `install`: A tanúsítvány újratöltése vagy lecserélése.
- `TlsAcceptorSlot::arm_reload`: Automatikus forrócsere SIGHUP fogadásakor.

### Mégse és lezárás

- `CancelReq`: Fix méretű POD, amely pidet, kulcshosszt és 256 bájtos kulcspuffert tartalmaz; a `new` 4–256 bájtos értéket ellenőriz, a `secret_slice` pedig a hatályos prefixet adja vissza.
- `CancelHub::new`: Zárjelmentes beérkezési postaláda létrehozása minden maghoz.
- `CancelHub::pid_for` / `owner_of` / `route`: A teljes `CancelReq` elosztása, meghatározása és útvonalba rendezése pid alapján; a `route_u32` kompatibilis a régi, nulla kulcsú hívásokkal.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: A munkamenet regisztrálása az aktuális magon, konstans idejű ellenőrzéssel; a bejegyzés mindössze 16 bájtos MAC-et tárol; a `register_u32` kompatibilis a régi hívásokkal.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: Állapotmentes `CancelKey` előállítása a `pid`, a `conn_epoch` és a protokollverzió alapján; az inaktív munkameneteknek nem kell kulcsot tárolniuk.
- `is_ktls_close_notify`: Az `EIO` észlelése kTLS-közlések határán.
- `serve_cancel`: A törlési kérelem feldolgozása azon a magon, amelyen a munkamenet fut; az ellenőrzés sikertelensége nem vált ki `AbortToken`-t.
- `Shutdown`: A megosztott SIGINT/SIGTERM reteszk és a lezárás-beszórás klónozása; a `wait` eseményvezérelt módon blokkol, a `trigger` pedig kézzel aktiválható.

### Kliens

- `connect_tcp`: Happy Eyeballs v2: először felbontja a gazdanév címeit a kettős protokolltámasz érdekében, majd váltogatva hozza létre a kapcsolatokat.
- `connect_uds`: Helyi foglalat csatolása.
- `dial`: Egyenletes kiválasztás az `Endpoint` alapján.
- `ReplCfg`, `PgReplClient`: `replication=database` beállítással indítva, SCRAM-SHA-256 hitelesítéssel, opcionális felhasználói téri TLS-sel (kulckinyerés nélkül); a `start_replication` elküldi a `START_REPLICATION` parancsot, majd a `CopyBothResponse`-ig feldolgozza az adatokat, ezután `XLogData`, `PrimaryKeepalive` és `StandbyStatusUpdate` csere következik; a `stream_mut` lehetővé teszi, hogy más replikációs parancsok is használják ugyanazt a keretcsatornát.

## Tervezési kiemelések

Az olvasási puffer a `BufPool`-ból kerül kibérlésre: az első blokk fix mérete 4 KiB; ha a keret egy-két olvasás alatt megérkezik, közvetlenül kölcsönzik, így keretenkénti másolás nem szükséges. A 64 KiB-es pool határát meghaladó keretek a halompufferre térnek vissza, amelynek kapacitása a jelenlegi méret alapján duplázódik; az olvasás amortizált összetettsége O(n). Teljes elfogyasztás után a négy olvasási blokkot meghaladó puffereket felszabadítják. A kiírási puffereket közvetlenül a frissítés után visszaadják; az inaktív kapcsolatok nem tartanak fenn felhasználói téri puffereket.

A kiírás keretenkénti kötegekben történik. Ha egy köteg meghaladja az első szakasz kapacitását, létrejön egy második szakasz, ahelyett, hogy az első szakaszt egészében egy nagyobb pufferbe másolnák; a frissítés az `hio_buf::IoPair` segítségével mindkét szakaszt egyetlen `writev` hívásnak adja át, így a pipeline-válaszok rendszerint egyetlen rendszerhívást igényelnek.

A TLS-konfigurációt a rustls `Arc`-kal tartja — ez az egyetlen megosztott határ ebben a crate-ben; a kapcsolat létrejötte után minden mag csak `Rc<TlsAcceptor>`-t és `Rc<BufPool>`-t őriz.

A törlési kérések bármelyik maghoz érkezhetnek; a `CancelHub` kizárólag a pid alapján választ beérkezési postaládát, és nem vezet be zárat. A célmag konstans idejű összehasonlítással ellenőrzi a 16 bájtos MAC-et vagy az előállított kulcsot, és csak sikeres ellenőrzés után értesíti a munkamenetet az adott mag `AbortSource`-a.

A közvetlen TLS `MSG_PEEK` segítségével vizsgál meg egyetlen bájtot anélkül, hogy elfogyasztaná a fogadási sort; a csatlakozás, a hitelesítés és a replikációs keretek mind ugyanazt a `PgStream`-et és a magonkénti pufferpoolt használják.
