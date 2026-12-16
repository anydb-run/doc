# anydb_pg_net

anydbની નેટવર્ક ઍક્સેસ લેયર: દરેક hio વર્કર કોર સ્વતંત્ર રીતે TCP અને Unix ડોમેન સોકેટ્સ પર સાંભળે છે, PostgreSQL સ્ટાર્ટઅપ વાટાઘાટ અને TLS અપગ્રેડ પૂર્ણ કરે છે, અને પુનઃપ્રયોજ્ય ફ્રેમ્ડ સ્ટ્રીમ્સ, ક્રોસ-કોર કેન્સલ રૂટિંગ, અને સુમેળભર્યું શટડાઉન પૂરું પાડે છે.

[hio](https://atomgit.com/net3/hio) પર આધારિત એકલ-કોર રનટાઇમ; હોટ પાથ્સ થ્રેડ્સ વચ્ચે કોઈ સ્ટેટ શેર કરતા નથી. શટડાઉન સિગ્નલ વૉચ્સ અને શૂન્ય-બફર ક્લોઝ બ્રોડકાસ્ટ દ્વારા સંચાલિત થાય છે—આવર્તી પોલિંગ નહીં.

## સુવિધાઓ

- દરેક કોર `bind_reused` દ્વારા એ જ TCP એડ્રેસ પર સાંભળે છે; કર્નેલ કનેક્શનોને કોર-વિશિષ્ટ ક્યૂમાં વહેંચે છે. એ જ ઇન્ટરફેસ `/tmp/.s.PGSQL.<port>` સ્વરૂપના સ્થાનિક સોકેટ્સને પણ સપોર્ટ કરે છે.
- સ્ટાર્ટઅપ પેકેટ મેજર વર્ઝન 3નું કોઈપણ માઇનર વર્ઝન સ્વીકારે છે; 3.2થી વધુના માઇનર વર્ઝન ફૉલબૅક માટે સર્વરને સોંપવામાં આવે છે, જે `NegotiateProtocolVersion` મોકલે છે. ટ્રાન્સપોર્ટ લેયર વહેલા તબક્કે અસ્વીકાર કરતી નથી.
- `SSLRequest` સ્થળે જ [hio_tls](https://atomgit.com/net3/hio/tree/main/tls)માં અપગ્રેડ થાય છે; કનેક્શનો કોર-વિશિષ્ટ `NetCore::shared_pool()` બફર પૂલ શેર કરે છે.
- જ્યારે પહેલો બાઇટ `0x16` હોય, ત્યારે ડાયરેક્ટ TLS (`sslnegotiation=direct`) અસરમાં હોય છે: પહેલાં પીક કરવામાં આવે છે જેથી બાઇટ્સ કર્નેલ રિસીવ ક્યૂમાં રહે; TLS લેયર પ્રીફિક્સ સ્ટિચિંગ કે `SSLRequest`ની રાહ વિના સીધું ClientHello વાંચે છે.
- `hio`ની `tls` સુવિધા સક્ષમ હોય ત્યારે ટ્રાફિક kTLSમાંથી પસાર થાય છે: હેન્ડશેક પૂર્ણ થતાં જ ટ્રાફિક કીઝ કર્નેલને સોંપવામાં આવે છે અને યુઝર-સ્પેસ TLS સ્ટેટ શૂન્ય કરવામાં આવે છે; રેકોર્ડ સીમાઓ પર (પિયરના `close_notify`થી) કર્નેલ દ્વારા જણાવાયેલ `-EIO`ને સ્વચ્છ EOFમાં સામાન્ય રૂપ આપવામાં આવે છે.
- `NetCfg::tls_mode`માં `Disabled`, `Allow` અને `Require` વિકલ્પો ઉપલબ્ધ છે: કોઈ પ્રમાણપત્ર ગોઠવેલું ન હોય ત્યારે `Allow`, `Disabled`માં ડિગ્રેડ થાય છે, જેથી શૂન્ય-પ્રમાણપત્ર સ્ટાર્ટઅપ શક્ય બને છે; `Require` પ્લેનટેક્સ્ટ `StartupMessage` માટે SQLSTATE `28000` પરત કરે છે.
- TLS પ્રમાણપત્રો `TlsAcceptorSlot` દ્વારા કોર-વિશિષ્ટ રીતે હોટ-સ્વૅપ કરવામાં આવે છે; SIGHUP ફાઇલ ફરી વાંચવાનું પ્રેરે છે, જ્યારે ચાલુ હેન્ડશેક્સ જૂના પ્રમાણપત્ર સાથે આગળ વધે છે.
- `PgStream` માત્ર પહેલા વાંચન દરમિયાન બફર પૂલમાંથી 4 KiB બ્લોક લે છે; સામાન્ય ફ્રેમ્સ કોપી થતા નથી. નિષ્ક્રિય હોય ત્યારે કોઈ વાંચન/લેખન બફર રાખવામાં આવતા નથી; નિષ્ક્રિય રાહ માત્ર `AsyncReadable::readable()`ને ઘેરી લે છે, અને ટાઇમઆઉટ ચાલુ `io.read`ને રદ કરતું નથી.
- પ્લેનટેક્સ્ટ અને kTLS બંને કનેક્શનોને `into_idle` દ્વારા `IdleState`માં ડિહાઇડ્રેટ કરીને `hio::idle::IdleTcpSet`માં પાર્ક કરી શકાય છે; `from_idle` પછીના વાંચનો પુનઃશરૂ કરે છે અને બફર કરેલા બાઇટ્સ બાકી હોય ત્યારે `WouldBlock` પરત કરે છે. પહેલું પ્લેનટેક્સ્ટ વાંચન `recv_managed()`માંથી પસાર થાય છે.
- `CancelHub` `CancelReq`ને `pid % core_cnt` દ્વારા સેશનના કોર તરફ રૂટ કરે છે; `CancelRegistry` માત્ર 16-બાઇટ કીયુડ MAC સંગ્રહિત કરે છે, અને `derive_cancel_secret` `pid`, કનેક્શન જનરેશન અને પ્રોટોકોલ વર્ઝનમાંથી કીઓને સ્ટેટલેસ રીતે ડિવાઇવ કરે છે.
- `Shutdown` `watch_shutdown_with` અને `hio::chan` ક્લોઝ બ્રોડકાસ્ટ દ્વારા જાગૃત થાય છે; `wait()` કોઈ પોલિંગ અંતરનો ઉપયોગ કરતું નથી.
- ક્લાયન્ટ `connect_tcp` (Happy Eyeballs v2) અને `connect_uds` ડાયલિંગને એકીકૃત કરે છે; `PgReplClient` આઉટબાઉન્ડ લોજિકલ રેપ્લિકેશન કનેક્શનો પૂરા પાડે છે.

## ઉપયોગ

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// સ્ટાર્ટઅપ પેકેટ પછી દરેક પ્રોટોકોલ ફ્રેમને પ્રતિધ્વનિત કરે છે.
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // જ્યારે કોઈ રીડ્સ પેન્ડિંગ ન હોય ત્યારે તરત પાછું લખે છે, જેથી વિલંબિત ACK ટાળે છે.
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

મલ્ટી-કોર રનટાઇમ્સ માટે, `#[hio::main(core_cnt = 2, mode = "each")]`નો ઉપયોગ કરો; દરેક કોર સરનામું શેર કરવા માટે સમાન બાઇન્ડ લોજિક ચલાવે છે. સંપૂર્ણ ઉદાહરણ માટે `examples/echo.rs` જુઓ.

## API

### લિસનિંગ

- `Listener::bind_tcp`: `bind_reused` દ્વારા TCP બાઇન્ડ કરે છે; અનેક કોર્સ એક જ સરનામું બાઇન્ડ કરી શકે છે.
- `Listener::bind_uds`: યુનિક્સ ડોમેન સોકેટ બાઇન્ડ કરે છે; `uds_path(port)` PostgreSQLનું ડિફૉલ્ટ પાથ આપે છે.
- `Listener::accept`: કનેક્શન સ્વીકારે છે અને જરૂર પડે ત્યારે `SSLRequest`/TLS નેગોશિયેશન પૂર્ણ કરે છે, અને `Incoming::Conn` અથવા `Incoming::Cancel` પાછું આપે છે.
- `Listener::serve`: દરેક સેશનને ઇનલાઇન હાંભળે છે; સમાનકાલીન સેશનોને `anydb_net::CoreServer`માં સમાન રીતે ડિસ્પેચ કરવામાં આવે છે.
- `NetCfg`: ફ્રેમ ચેનલો, TLS, `TlsMode`, કેન્સલ રૂટિંગ, સ્ટાર્ટઅપ ટાઇમઆઉટ અને `TCP_NODELAY` (ડિફૉલ્ટ રીતે સક્રિય) સેટ કરે છે; `tcp_defer_accept`, `keep_alive`, અને `tcp_user_timeout` અનુક્રમે `TCP_DEFER_ACCEPT`, `TCP_KEEP*`, અને `TCP_USER_TIMEOUT` પર મેપ થાય છે, બધા ડિફૉલ્ટ રીતે બંધ છે—જો બેકએન્ડ કોઈ વિકલ્પને સમર્થન ન આપે, તો સ્વીકારોમાં વિક્ષેપ વિના ડીબગ લોગ નોંધાય છે; `effective_tls_mode` વાસ્તવિક અમલ નીતિ અહેવાલ આપે છે.
- લિસનર્સ `SO_RCVBUF`/`SO_SNDBUF` રાખતા નથી; રિસિવ અને સેન્ડ બફર કર્નલના સ્વચાલિત ટ્યૂનિંગ પર છોડવામાં આવે છે.

### સત્રો

- `Conn::read_startup`: સ્ટાર્ટઅપ પેકેટ વાંચે છે.
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: ટાઇપ્ડ ફ્રેમ I/O.
- `PgStream::buffered_in`: બફર કરાયેલ પણ હજી વપરાયેલ નથી એવા રિક્વેસ્ટ બાઇટ્સની સંખ્યા.
- `PgStream::pending_out`: ફ્લશની રાહ જોતા રિસ્પોન્સ બાઇટ્સની સંખ્યા.
- `Conn::into_idle` / `Conn::from_idle`: આઈડલ કનેક્શનનો સ્ટેટ સેવ કરો અને ફરી સક્રિય કરો; સેન્ડ અથવા રિસિવ બફર હજી હાજર હોય ત્યારે `PgStream::into_idle` `Error::IdleWouldBlock` ઓછાવે છે.

### TLS

- `TlsMode::{Disabled, Allow, Require}`: પ્લેન્ટેક્સ્ટ, મિક્સ્ડ, અને ફરજિયાત TLS; `Require` પ્લેન્ટેક્સ્ટ સ્ટાર્ટઅપ અસ્વીકાર કરે છે અને `28000` પર મેપ કરે છે.
- `TlsSource::pem` / `der`: પ્રમાણપત્રનો સ્રોત, PEM ફાઈલો અથવા રનટાઈમ પર બનેલું DER સમર્થન.
- `TlsAcceptorSlot::new` / `with_pool`: આ કોર માટે એસેપ્ટર સર્જિત કરવું, જે બફર પૂલ શેર કરે છે.
- `TlsAcceptorSlot::reload` / `install`: સર્ટિફિકેટ રીલોડ કરો અથવા બદલો.
- `TlsAcceptorSlot::arm_reload`: SIGHUP પર આપાતકાલીન ઓટોમેટિક હોટ-રિપ્લેસમેન્ટ.

### રદ અને શટડાઉન

- `CancelReq`: નિશ્ચિત-સાઇઝ POD જે pid, કી લંબાઈ, અને 256-બાઇટ કી બફર લાવે છે; `new` 4 થી 256 બાઇટ માન્ય કરે છે, `secret_slice` માન્ય પ્રિફિક્સ પરત કરે છે.
- `CancelHub::new`: દરેક કોર માટે લોક-ફ્રી ઇનબોક્સ સર્જિત કરવું.
- `CancelHub::pid_for` / `owner_of` / `route`: pid દ્વારા સંપૂર્ણ `CancelReq` અલોકેટ, લોકેટ, અને રૂટ કરવું; `route_u32` પુરાણા ઝીરો-કી કૉલ્સ સાથે સુસંગત છે.
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: આ કોર પર સેશન નોંધવું નિશ્ચિત-સમય માન્યતા સાથે; એન્ટ્રી ફક્ત 16-બાઇટ MAC સંગ્રહિત કરે છે; `register_u32` પુરાણા કૉલ્સ સાથે સુસંગત છે.
- `CancelRegistry::register_derived` / `derive_cancel_secret`: સ્ટેટલેસ રીતે `pid`, `conn_epoch`, અને પ્રોટોકોલ વેરિયન્ટ માંથી `CancelKey` ડેરીવ કરવું; આઈડલ સેશન કી સંગ્રહિત કરવાની જરૂર નથી.
- `is_ktls_close_notify`: kTLS રેકોર્ડ બાઉન્ડારી પર `EIO` શોધવું.
- `serve_cancel`: સેશન રહેલા કોર પર રદ કરવાની વિનંતીઓ પ્રોસેસ કરવી; માન્યતા નિષ્ફળતા `AbortToken` ટ્રિગર કરતી નથી.
- `Shutdown`: શેર કરેલા SIGINT/SIGTERM લેચ અને શટડાઉન બ્રોડકાસ્ટ ક્લોન કરવું; `wait` ઈવેન્ટ-ડ્રિવન રીતે બ્લોક થાય છે, `trigger` મેન્યુઅલી શરૂ કરે છે.

### ક્લાયન્ટ

- `connect_tcp`: Happy Eyeballs v2, પ્રથમ દ્વિ-સ્ટેક માટે હોસ્ટનેમ રિઝોલ્વ કરે છે, પછી કનેક્શન ઇન્ટરલિયવ કરે છે.
- `connect_uds`: લોકલ સોકેટ સાથે કનેક્ટ કરવું.
- `dial`: `Endpoint` ની પાડા સમાન રીતે વૈકલ્પિક પસંદ કરવું.
- `ReplCfg`, `PgReplClient`: `replication=database` થી શરૂ થાય છે, SCRAM-SHA-256 authentication, option user-space TLS (key extraction વગર); `start_replication` `START_REPLICATION` મોકલે છે અને `CopyBothResponse` સુધી consume કરે છે, ત્યારબાદ `XLogData`, `PrimaryKeepalive`, અને `StandbyStatusUpdate` નું exchange થાય છે; `stream_mut` અન્ય replication commands ને સમાન frame channel ફરી વાપરવા દે છે.

## ડિઝાઇન હાઈલાઇટ્સ

Read buffers `BufPool` થી lease લેવાય છે: પહેલો block 4 KiB ના fixed હોય છે, અને જો frame એક કે બે reads માં આવી જાય તો તે per-frame copying વગર direct borrow થાય છે. 64 KiB pool limit ને વટાવતી frames heap buffer તરફ fall back કરે છે, capacity current size આધારિત double થાય છે અને reads amortized O(n) લે છે; full consumption પછી, 4 read blocks ને વટાવતી buffers release થાય છે. Write buffers flush પછી immediately return થાય છે, અને idle connections કોઈ user-space buffers રાખતી નથી.

Writes per frame batched થાય છે. જ્યારે batch પહેલા segment ની capacity વટાવે, ત્યારે મોટા buffer માં આખો first segment copy કરવાને બદલે બીજો segment open થાય છે; flush બંને segments એક જ `writev` ને `hio_buf::IoPair` વાપરી hand કરે છે, તેથી pipelined responses સામાન્ય રીતે એક system call માં પરિણમિત થાય છે.

TLS configurations rustls `Arc` પાછળ hold કરે છે—આ crate માં એકમાત્ર shared boundary; connection establish થયા પછી, દરેક core માત્ર `Rc<TlsAcceptor>` અને `Rc<BufPool>` retain કરે છે.

Cancellation requests કોઈ પણ core પર land કરી શકે છે; `CancelHub` માત્ર pid દ્વારા inbox select કરે છે, કોઈ locks introduce કર્યા વગર. Target core 16-byte MAC અથવા derived key ને constant-time comparison વડે validate કરે છે, અને માત્ર validation પછી જ આ core ની `AbortSource` session ને notify કરે છે.

Direct TLS `MSG_PEEK` વાપરી receive queue consume કર્યા વગર single byte probe કરે છે; handshakes, authentication, અને replication frames બધા સમાન `PgStream` અને per-core buffer pool ફરી વાપરે છે.
