# anydb_pg_net

ស្រទាប់ចូលទៅបណ្តាញរបស់ anydb៖ ក្បួងការងារ hio មួយៗ ច្រក់ស្តាប់ TCP និង Unix domain socket ដាច់ដោយឡែក ដំណើរការការសម្របសម្រាវពេលបើក PostgreSQL និង TLS upgrade ហើយផ្តល់ហូស៊ីតដែលអាចប្រើឡើងវិញ ការបញ្ជាផ្លាស់ប្តូរការបោះបង់រវាងក្បួង និងសមត្ថភាពបិទម៉ាស៊ីនដោយរលូន។

ពេលវេលាដំណើរការមួយក្បួង មូលដ្ឋាន [hio](https://atomgit.com/net3/hio) ហើយផ្លូវក្តៅមិនចែករំលែក trạngភាពណាមួយរវាង thread ទេ។ ការបិទម៉ាស៊ីនត្រូវបានដឹកនាំដោយការចាប់សញ្ញានិងការប្រកាសបិទដោយ buffer សូន្យ——មិនចាំបាច់រួររង់ចាំរួសរដ្ឋទេ។

## លក្ខណៈពិសេស

- ក្បួងមួយៗ ច្រក់ស្តាប់ស្គរ៉េទីសត TCP ដូចគ្នាតាមរយៈ `bind_reused` ហើយ kernel ចែកចាយការភ្ជាប់ទៅអ័ទ្យស្តង់របស់ក្បួងនីមួយៗ។ កម្មវិធីដូចគ្នានេះ ក៏គាំទ្រ Unix domain socket ដូច `/tmp/.s.PGSQL.<port>` ដែរ។
- Startup packet ទទួល minor version ណាមួយក្នុង major version 3 ដោយស្វ័យប្រវត្តិ ចំណែក minor version ដែលខ្ពស់ជាង 3.2 នឹងត្រូវបានបញ្ជូនទៅ server ដើម្បី fallback ហើយ server នឹងផ្ញើ `NegotiateProtocolVersion`។ កម្រិត transport មិនបដិសេធពន្លឹមទេ។
- `SSLRequest` នឹង upgrade ក្នុងកន្លែងទៅ [hio_tls](https://atomgit.com/net3/hio/tree/main/tls) ហើយការភ្ជាប់ចែករំលែក buffer pool `NetCore::shared_pool()` របស់ក្បួងនីមួយៗ។
- ពេល byte ទីមួយជា `0x16` មានន័យថាជា TLS ផ្ទាល់ (`sslnegotiation=direct`)៖ ដំបូង peek ដើម្បីរក្សា byte ទាំងនោះនៅក្នុងអ័ទ្យស្តង់ទទួលរបស់ kernel ហើយកម្រិត TLS អាន ClientHello ផ្ទាល់ មិនចាំបាច់បន្ថែម prefix ឬរង់ចាំ `SSLRequest` ទេ។
- បន្ទាប់ពីបើក feature `tls` របស់ `hio` ហូសិនភ្លាមត្រាវរយៈ kTLS៖ នៅពេល handshake បញ្ចប់ គន្លង traffic នឹងត្រូវបានផ្ទេរទៅ kernel ហើយ TLS ត្រូវបានលុបសូន្យនៅ user-space ហើយ `-EIO` ដែល kernel រាយការណ៍នៅ record boundary (ពេល peer ផ្ញើ `close_notify`) នឹងត្រូវបាន normalize ទៅជា EOF រលោង។
- `NetCfg::tls_mode` ផ្តល់ `Disabled` គឺ `Allow` និង `Require`៖ នៅពេលមិនទាន់កំណត់កាត certificate `Allow` នឹង degrade ទៅ `Disabled` ដើម្បីគាំទ្រការបើកដោយគ្មានកាត ចំណែកសម្រាប់ `StartupMessage` ជា plaintext `Require` នឹងត្រឡប់មក SQLSTATE `28000`។
- TLS certificate ត្រូវបាន hot-swap ក្នុងក្បួងនីមួយៗតាមរយៈ `TlsAcceptorSlot` ហើយ SIGHUP នឹង trigger ឱ្យអានឯកសារឡើងវិញ ចំណែក handshake ដែលកំពុងធ្វើបន្តទៀតនៅប្រើកាតចាស់។
- `PgStream` គ្រាន់តែ loan block 4 KiB មួយពី buffer pool នៅពេលអានដំបូង ចំណែក frame ធម្មតាមិនត្រូវបាន copy ទេ។ នៅពេលនៅស្ងាត់ មិនឃើញ buffer អាន/សរសេរណាមួយទេ ការរង់ចាំនៅស្ងាត់គ្រាន់តែ wrap `AsyncReadable::readable()` ហើយ timeout មិន cancel `io.read` ដែលកំពុងប្រព្រឹត្តទេ។
- ទាំងការភ្ជាប់ plaintext និង kTLS អាចត្រូវបាន dehydrate ទៅ `IdleState` តាមរយៈ `into_idle` ហើយ park ក្នុង `hio::idle::IdleTcpSet` ចំណែក `from_idle` នឹង resume ការអានបន្ត និងត្រឡប់មក `WouldBlock` នៅពេល buffer នៅមាន byte។ ការអាន plaintext ដំបូងនឹងក្លឹវ `recv_managed()`។
- `CancelHub` route `CancelReq` ទៅក្បួងសំណង់តាមរយៈ `pid % core_cnt` ចំណែក `CancelRegistry` គ្រាន់តែសាមូច MAC 16-byte ដែលមាន key ចំណែក `derive_cancel_secret` derive key ដោយគ្មាន trạngភាពពី `pid` ជំនាន់ការភ្ជាប់ និង protocol version។
- `Shutdown` ត្រូវបានជំរុញដោយ `watch_shutdown_with` និងការប្រកាសបិទរបស់ `hio::chan` ចំណែក `wait()` មិនប្រើព្រមរង់ចាំទេ។
- ភ្ញៀវ client បានបញ្ចូលគ្នាតាមរយៈការ dial របស់ `connect_tcp` (Happy Eyeballs v2) និង `connect_uds` ចំណែក `PgReplClient` ផ្តល់ការភ្ជាប់ logical replication ចេញ។

## ការប្រើ

```rust
use std::{io, net::Ipv4Addr};

use hio::net::current_net_core;
use anydb_pg_net::{Conn, Listener, NetCfg, Shutdown};

// ឆ្លុះបញ្ចាំងគ្រប់ក្តារពិធីការបន្ទាប់ពីកញ្ចប់ចាប់ផ្តើម។
async fn echo(mut conn: Conn) -> anydb_pg_net::Result<()> {
  let _startup = conn.read_startup().await?;
  while let Some(frame) = conn.read_frame().await? {
    let body = frame.body.to_vec();
    conn.write_frame(b'Z', &body).await?;
    // ពេលគ្មានទិន្នន័យរង់ចាំអាន ក៏សរសេរត្រឡប់ភ្លាម ដើម្បីកុំឱ្យ ACK ខ្លះ។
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

សម្រាប់ពេលវេលាដំណើរការច្រើនក្បួង សូមប្រើ `#[hio::main(core_cnt = 2, mode = "each")]` ក្បួងនីមួយៗដំណើរការ logic binding ដូចគ្នាដើម្បីចែករំលែក address។ ឧទាហរណ៍ពេញលេញ សូមមើល `examples/echo.rs`។

## API

### ការស្តាប់

- `Listener::bind_tcp`៖ bind TCP តាមរយៈ `bind_reused` ក្បួងច្រើនអាច bind ទៅ address ដូចគ្នា។
- `Listener::bind_uds`៖ bind Unix domain socket ចំណែក `uds_path(port)` បង្កើត default path របស់ PostgreSQL។
- `Listener::accept`: ទទួលការតភ្ជាប់ និងបញ្ចប់ការចរចា `SSLRequest`/TLS តាមតម្រូវការ ដោយផ្តល់ត្រឡប់ `Incoming::Conn` ឬ `Incoming::Cancel`។
- `Listener::serve`៖ ដំណើរការ session តាមលំដាប់ ចំណែក session ប្រកបដោយ concurrency ត្រូវបាន dispatch ទៅ `anydb_net::CoreServer`។
- `NetCfg`៖ កំណត់ frame channel TLS `TlsMode` ការបញ្ជាផ្លាស់ប្តូរការបោះបង់ startup timeout និង `TCP_NODELAY` (បើកដោយ default) ចំណែក `tcp_defer_accept` `keep_alive` `tcp_user_timeout` ត្រូវគ្នាទៅ `TCP_DEFER_ACCEPT` `TCP_KEEP*` `TCP_USER_TIMEOUT` ដោយ default ទាំងអស់បិទ——បើ backend មិនគាំទ្រ option មួយ គ្រាន់តែ log debug ប៉ុណ្ណោះ មិន stop ការទទួលការភ្ជាប់ទេ ចំណែក `effective_tls_mode` រាយការណ៍ policy ដែលមានប្រសិទ្ធភាពពិតប្រាកដ។
- Listener មិនកំណត់ `SO_RCVBUF`/`SO_SNDBUF` ទេ ចំណែក receive និង send buffer ត្រូវបាន kernel auto-tune។

### សេសិន

- `Conn::read_startup`៖ អាន startup data packet។
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`៖ I/O ជា frame មាន type។
- `PgStream::buffered_in`៖ ចំនួន byte request ដែល buffered ទៅនឹងមិនទាន់ដំណើរការ។
- `PgStream::pending_out`៖ ចំនួន byte response ដែលរង់ចាំ flush។
- `Conn::into_idle` / `Conn::from_idle`៖ ដក និងរក្សាវិត្តិ status ការភ្ជាប់នៅស្ងាត់ ចំណែក `PgStream::into_idle` ត្រឡប់ `Error::IdleWouldBlock` នៅពេល send ឬ receive buffer នៅមានទិន្នន័យ rest។

### TLS

- `TlsMode::{Disabled, Allow, Require}`៖ plaintext បរិស័យ ហើយ TLS បង្ខំ ចំណែក `Require` បដិសេធ plaintext startup និង map ទៅ `28000`។
- `TlsSource::pem` / `der`: ប្រភពវិញ្ញាបនបត្រ គាំទ្រឯកសារ PEM ឬ DER ដែលបង្កើតនៅពេលដំណើរការ។
- `TlsAcceptorSlot::new` / `with_pool`: បង្កើត TLS acceptor សម្រាប់ក្វ៉ូនេះ ចែករំលែក buffer pool។
- `TlsAcceptorSlot::reload` / `install`: ផ្ទុក certificate ម្តងទៀត ឬជំនួស។
- `TlsAcceptorSlot::arm_reload`: ជំនួស hot ដោយស្វៀប្រវែង ពេលទទួល SIGHUP។

### ការបោះបង់ និងការបិទ

- `CancelReq`: POD ទំហំថេរ រួមមាន pid រង្វាង secret និង buffer secret 256 byte; `new` ផ្ទៀងផ្ទាត់ 4 ដល់ 256 byte ហើយ `secret_slice` បង្គើ prefix ដែលមានសុពលភាព។
- `CancelHub::new`: បង្កើត inbox lock-free សម្រាប់ក្វ៉ូ foreach។
- `CancelHub::pid_for` / `owner_of` / `route`: ចែកចាយ កំណត់ទីតាំង និង route `CancelReq` ពេញមួយ តាម pid; `route_u32` សមស្របនឹងការwoł zero-secret កម្រិតចាស់។
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: register កំណត់សំណាងនៅក្វ៉ូបច្ចុប្បន្ន ប្រើការផ្ទៀងផ្ទាត់ថេរពេលវេលា; entry រក្សាតែ MAC 16 byte; `register_u32` សមស្របនឹងការwołកម្រិតចាស់។
- `CancelRegistry::register_derived` / `derive_cancel_secret`: derive `CancelKey` ដោយ stateless ពី `pid` `conn_epoch` និង protocol version; កំណត់សំណាងស្ងាត់មិនចាំបាច់រក្សា secret។
- `is_ktls_close_notify`: រកឃើញ `EIO` នៅព្រំដែន kTLS record។
- `serve_cancel`: ដំណើរការការបោះបង់នៅក្វ៉ូដែលកំណត់សំណាងស្ថិត; ការផ្ទៀងផ្ទាត់បរាជ័យមិន trigger `AbortToken`។
- `Shutdown`: clone shared SIGINT/SIGTERM latch និង close broadcast; `wait` បណ្តប់ដោយ event-driven ហើយ `trigger` បញ្ចុះដោយដៃ។

### អ្នកប្រើប្រាស់

- `connect_tcp`: Happy Eyeballs v2 ដោះស្រាយ hostname មុនសម្រាប់ dual-stack រួមបញ្ចូល បន្ទាប់មក interleaved បង្កើត connection។
- `connect_uds`: តភ្ជាប់ local socket។
- `dial`: ជ្រើសរើស uniform ដោយផ្អែកលើ `Endpoint`។
- `ReplCfg` និង `PgReplClient`: ចាប់ផ្តើមជាមួយ `replication=database` ប្រើ SCRAM-SHA-256 auth ជ្រើសរើស user-space TLS (មិនមាន key extraction); `start_replication` ផ្ញើ `START_REPLICATION` ហើយ consume រហូតដល់ `CopyBothResponse` បន្ទាប់មក exchange `XLogData` `PrimaryKeepalive` និង `StandbyStatusUpdate`; `stream_mut` អនុញ្ញាត replication command ផ្សេងៗ ប្រើវិញ frame channel ដដែល។

## ចំណុចពិសេសនៃការរចនា

Read buffer lease ពី `BufPool`: ប្លុកដំបូងកំណត់នៅ 4 KiB បើ frame មកដល់ក្នុង read 1-2 ដង គឺ borrow ផ្ទាល់ មិនចាំបាច់ copy ធរណាត់ frame។ Frame ដែលលើស cap pool 64 KiB ត្រលប់ទៅ buffer heap capacity កើនដោយគុណទ្វេតាមទំហំបច្ចុប្បន្ន កុំផ្លិកស្យីតេ amortized នៃ read គឺ O(n); បន្ទាប់ពី consume អស់ buffer ដែលលើស 4 ប្លុក read នឹងត្រូវបាន free។ Write buffer ត្រលប់មកវិញភ្លាមបន្ទាប់ពី flush តភ្ជាប់ស្ងាត់មិនរក្សា user-space buffer ណាមួយ។

ការសរសេរប្រើ batch តាម frame។ ពេល batch លើស capacity ដឺកទី 1 បើកដឺកទី 2 ជំនួសធរណាត់ copy ដឺកទី 1 ទាំងមូលទៅ buffer ធំជាង; ការ flush តាមរយៈ `hio_buf::IoPair` បញ្ជូនទាំងពីរដឺកទៅ `writev` មួយ ដូច្នេះ pipeline response ជាទូទៅត្រូវការតែ syscall មួយដង។

TLS ការកំណត់រក្សាដោយ rustls ជា `Arc` — ជាកំណត់ចែករំលែកតែមួយគត់ក្នុង crate នេះ; បន្ទាប់ពីបង្កើត តភ្ជាប់ ក្វ៉ូ foreach រក្សាតែ `Rc<TlsAcceptor>` និង `Rc<BufPool>`។

ការបោះបង់អាចធ្លាក់ទៅក្វ៉ូណាមួយក៏បាន; `CancelHub` ជ្រើស inbox តាម pid ម៉ត់ មិន introduce lock ណាមួយទេ។ ក្វ៉ូគោលដៅ verify MAC 16 byte ឬ derived key ដោយការប្រៀបធៀបថេរពេលវេលា ទើប `AbortSource` នៃក្វ៉ូនេះ notify កំណត់សំណាង ក្នុងពេល verify ជោគជ័យ។

ត្រង់ TLS ប្រើ `MSG_PEEK` ស្វែងរក byte មួយ មិនប្រើ ជួរ ទទួល; handshake, auth និង replication frame ទាំងអស់ ប្រើវិញ `PgStream` ដដែល និង buffer pool នៃក្វ៉ូ foreach។
