# anydb_pg_net

ស្រទាប់ចូលប្រើប្រាស់បណ្ដាញរបស់ anydb៖ ខឺរកម្មករ hio នីមួយៗស្ដាប់ដោយឯករាជ្យលើសុក្កែត TCP និង Unix domain បញ្ចប់ការចរចាចាប់ផ្ដើម PostgreSQL និងការអាប់ក្រេដ TLS ហើយផ្ដល់នូវស្ទ្រីមក្របខណ្ឌដែលអាចប្រើឡើងវិញបាន ការបញ្ជូនសញ្ញារំលស់ឆ្លងខឺរ និងការបិទប្រព័ន្ធដោយរលូន។

ប្រព័ន្ធប្រតិបត្តិការមួយខឺរដែលផ្អែកលើ [hio](https://atomgit.com/net3/hio); ផ្លូវកូដក្តៅមិនចែករំលែកស្ថានភាពឆ្លងថ្នេរទេ។ ការបិទប្រព័ន្ធត្រូវបានជំរុញដោយការតាមដានសញ្ញា និងការផ្សាយសញ្ញាបិទប៊ូហ្វស្ថូនសូន្យ—គ្មានការស្ទង់មតិជាទៀងទាត់ទេ។

## លក្ខណៈពិសេស

- ខឺរនីមួយៗស្ដាប់លើអាសយដ្ឋាន TCP ដូចគ្នាតាមរយៈ `bind_reused`; ខឺនែលបំណែងចែកការតភ្ជាប់ទៅកាន់ជួររងរបស់ខឺរនីមួយៗ។ ចំណុចប្រទាក់ដូចគ្នានេះក៏គាំទ្រសុក្កែតក្នុងស្រុកក្នុងទម្រង់ `/tmp/.s.PGSQL.<port>` ផងដែរ។
- វគ្គសារចាប់ផ្ដើមអនុញ្ញាតឱ្យប្រើកំណែរងណាមួយក៏បាននៃកំណែធំទី 3; កំណែរងដែលខ្ពស់ជាង 3.2 ត្រូវបានបញ្ជូនទៅម៉ាស៊ីនមេសម្រាប់វិធីសំណង់បម្រុង ដែលនឹងផ្ញើ `NegotiateProtocolVersion`។ ស្រទាប់ដឹកជញ្ជូនមិនបដិសេធតាំងពីដំបូងទេ។
- `SSLRequest` ត្រូវបានអាប់ក្រេដនៅនឹងកន្លែងទៅ [hio_tls](https://atomgit.com/net3/hio/tree/main/tls); ការតភ្ជាប់ទាំងអស់ចែករំលែកប៊ូហ្វស្ទូល `NetCore::shared_pool()` របស់ខឺរនីមួយៗ។
- នៅពេលអក្សរដំបូងគឺ `0x16` TLS ដោយផ្ទាល់ (`sslnegotiation=direct`) កំពុងដំណើរការ៖ ត្រូវមើលទុកមុនដើម្បីឱ្យអក្សរនៅតែស្ថិតក្នុងជួរទទួលរបស់ខឺនែល; ស្រទាប់ TLS អាន ClientHello ដោយផ្ទាល់ ដោយមិនចាំបាច់ភ្ជាប់ប្រូហ្វិក ឬរង់ចាំ `SSLRequest` ឡើយ។
- នៅពេលលក្ខណៈ `tls` របស់ `hio` ត្រូវបានបើក ចរាចរណ៍នឹងឆ្លងកាត់ kTLS៖ បន្ទាប់ពីការចាប់ដៃបញ្ចប់ គន្លឹះចរាចរណ៍ត្រូវបានប្រគល់ទៅខឺនែល ហើយស្ថានភាព TLS នៅផ្នែក user-space ត្រូវបានកំណត់ជាសូន្យ; `-EIO` ដែលខឺនែលរាយការណ៍នៅតាមព្រំដែនកំណត់ត្រា (peer `close_notify`) ត្រូវបានធ្វើឱ្យស្តង់ដារទៅជា EOF ស្អាត។
- `NetCfg::tls_mode` ផ្ដល់ជម្រើស `Disabled`, `Allow` និង `Require`៖ នៅពេលគ្មានវិញ្ញាបនបត្រត្រូវបានកំណត់ `Allow` នឹងធ្លាក់កម្រិតទៅជា `Disabled` ដែលអនុញ្ញាតឱ្យចាប់ផ្ដើមដោយគ្មានវិញ្ញាបនបត្រ; `Require` នឹងប្រគល់ SQLSTATE `28000` សម្រាប់ `StartupMessage` ប្រភេទអត្ថបទសាមញ្ញ។
- វិញ្ញាបនបត្រ TLS អាចត្រូវបានប្ដូរដោយក្ដៅតាមខឺរនីមួយៗតាមរយៈ `TlsAcceptorSlot`; SIGHUP ជំរុញឱ្យអានឯកសារឡើងវិញ ខណៈដែលការចាប់ដៃដែលកំពុងដំណើរការបន្តប្រើវិញ្ញាបនបត្រចាស់។
- `PgStream` ខ្ចីយកប្លុកទំហំ 4 KiB មួយពីប៊ូហ្វស្ទូលតែនៅពេលអានលើកដំបូងប៉ុណ្ណោះ; ក្របខណ្ឌធម្មតាមិនត្រូវបានចម្លងទេ។ គ្មានប៊ូហ្វស្ត្រអាន/សរសេរណាមួយត្រូវបានរក្សាទុកនៅពេលស្ងប់ស្ងាត់ទេ; ការរង់ចាំនៅពេលស្ងប់ស្ងាត់គ្រប់តែ `AsyncReadable::readable()` ប៉ុណ្ណោះ ហើយការផុតកំណត់ពេលមិនបញ្ឈប់ `io.read` ដែលកំពុងដំណើរការឡើយ។
- ទាំងការតភ្ជាប់ប្រភេទអត្ថបទសាមញ្ញ និង kTLS អាចត្រូវបានបម្លែងទៅជា `IdleState` តាមរយៈ `into_idle` ហើយដាក់ឈប់ក្នុង `hio::idle::IdleTcpSet`; `from_idle` បន្តការអានបន្ទាប់ និងប្រគល់ `WouldBlock` នៅពេលនៅមានអក្សរដែលត្រូវបានរក្សាទុកក្នុងប៊ូហ្វស៍។ ការអានប្រភេទអត្ថបទសាមញ្ញលើកដំបូងនឹងឆ្លងកាត់ `recv_managed()`។
- `CancelHub` ផ្ញើ `CancelReq` ទៅកាន់ស្នូលសេសិនតាមរយៈ `pid % core_cnt`; `CancelRegistry` រក្សាទុកតែ MAC ដែលមានគន្លឹះទំហំ 16 បាយ, និង `derive_cancel_secret` បង្កើតគន្លឹះដោយមិនរក្សាស្ថានភាពពី `pid`, ជំនាន់ការតភ្ជាប់, និងកំណែពិធីការ។
- `Shutdown` ត្រូវបានជំរុញដោយ `watch_shutdown_with` និងការផ្សព្វផ្សាយបិទរបស់ `hio::chan`; `wait()` មិនប្រើរយៈពេលសួរទេ។
- អតិថិជនរួមបញ្ចូលការតភ្ជាប់ `connect_tcp` (Happy Eyeballs v2) និង `connect_uds`; `PgReplClient` ផ្តល់នូវការតភ្ជាប់ការចម្លងតាមហេតុផលចេញទៅខាងក្រៅ។

## ការប្រើប្រាស់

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
    // សរសេរយកវិញភ្លាមៗនៅពេលគ្មានការអានកំពុងរង់ចាំ ដើម្បីជៀសវាង ACK យឺត។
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

សម្រាប់ runtime ដែលមានស្នូលច្រើន ប្រើ `#[hio::main(core_cnt = 2, mode = "each")]`; ស្នូលនីមួយៗដំណើរការតក្កវិធីតភ្ជាប់ដូចគ្នាដើម្បីចែករំលែកអាសយដ្ឋាន។ សូមមើល `examples/echo.rs` សម្រាប់ឧទាហរណ៍ពេញលេញ។

## API

### ការស្តាប់

- `Listener::bind_tcp`: តភ្ជាប់ TCP តាមរយៈ `bind_reused`; ស្នូលច្រើនអាចតភ្ជាប់អាសយដ្ឋានដូចគ្នា។
- `Listener::bind_uds`: តភ្ជាប់ Unix domain socket; `uds_path(port)` ផ្តល់ផ្លូវស្តង់ដាររបស់ PostgreSQL។
- `Listener::accept`: ទទួលការតភ្ជាប់ និងបញ្ចប់ការចរចា `SSLRequest`/TLS តាមតម្រូវការ ដោយផ្តល់ត្រឡប់ `Incoming::Conn` ឬ `Incoming::Cancel`។
- `Listener::serve`: គ្រប់គ្រងសេសិននីមួយៗតាមលំដាប់; សេសិនដែលកើតឡើងជាមួយគ្នាត្រូវបានបញ្ជូនទៅ `anydb_net::CoreServer` ដោយស្មើៗគ្នា។
- `NetCfg`: កំណត់រចនាសម្ព័ន្ធ channel ក្តារ, TLS, `TlsMode`, ការផ្ញើការលុបចោល, រយៈពេលចាប់ផ្តើម, និង `TCP_NODELAY` (បើកដោយស្តង់ដារ); `tcp_defer_accept`, `keep_alive` និង `tcp_user_timeout` ត្រូវបានផ្គូផ្គងទៅ `TCP_DEFER_ACCEPT`, `TCP_KEEP*` និង `TCP_USER_TIMEOUT` រៀងៗខ្លួន ដែលទាំងអស់បិទដោយស្តង់ដារ—ប្រសិនបើ backend មិនគាំទ្រជម្រើសណាមួយ កំណត់សម្គាល់ debug នឹងត្រូវបានកត់ត្រាដោយមិនរារាំងការទទួល; `effective_tls_mode` រាយការណ៍នយោបាយអនុវត្តពិតប្រាកដ។
- អ្នកស្តាប់មិនកំណត់ `SO_RCVBUF`/`SO_SNDBUF` ទេ; ប៊ូហ្វ័រទទួល និងប៊ូហ្វ័របញ្ជូន ត្រូវបានទុកឱ្យកែរណាធ្វើការកែតម្រូវដោយស្វ័យប្រវត្តិ។

### សេសិន

- `Conn::read_startup`: អានវគ្គបញ្ជាចាប់ផ្តើម។
- `Conn::read_frame` / `write_frame` / `flush` / `shutdown`: I/O វគ្គដែលមានប្រភេទ។
- `PgStream::buffered_in`: ចំនួនបៃតេកសំណើដែលបានរក្សាទុកក្នុងប៊ូហ្វ័រ ប៉ុន្តែមិនទាន់ត្រូវបានប្រើ។
- `PgStream::pending_out`: ចំនួនបៃតេកឆ្លើយតបដែលកំពុងរង់ចាំឱ្យបញ្ចេញ។
- `Conn::into_idle` / `Conn::from_idle`: បំបែក និងស្តារតភ្ជាប់ស្ងប់ស្ងាត់ឡើងវិញ; `PgStream::into_idle` ត្រឡប់ `Error::IdleWouldBlock` នៅពេលប៊ូហ្វ័របញ្ជូន ឬទទួលនៅតែមាន។

### TLS

- `TlsMode::{Disabled, Allow, Require}`: អត្ថបទធម្មតា អត្ថបទច្របូកច្របល់ និង TLS ដែលត្រូវបានបង្ខំ; `Require` បដិសេធខ្សែអត្ថបទធម្មតានៅពេលចាប់ផ្តើម ហើយផ្គូផ្គងទៅ `28000`។
- `TlsSource::pem` / `der`: ប្រភពវិញ្ញាបនបត្រ គាំទ្រឯកសារ PEM ឬ DER ដែលបង្កើតនៅពេលដំណើរការ។
- `TlsAcceptorSlot::new` / `with_pool`: បង្កើតអ្នកទទួលសម្រាប់កូរនេះ ដោយចែករំលែកទំព័រ (pool) ប៊ូហ្វ័រ។
- `TlsAcceptorSlot::reload` / `install`: ផ្ទុកឡើងវិញ ឬជំនួសវិញ្ញាបនបត្រ។
- `TlsAcceptorSlot::arm_reload`: ជំនួសដោយក្តៅដោយស្វ័យប្រវត្តិនៅពេលទទួល SIGHUP។

### ការលុបចោល និងការបិទ

- `CancelReq`: POD ទំហំថេរដែលផ្ទុក pid ប្រវែងសោ និងប៊ូហ្វ័រសោទំហំ 256 បៃតេក; `new` ផ្ទៀងផ្ទាត់ពី 4 ដល់ 256 បៃតេក ហើយ `secret_slice` ត្រឡប់ផ្នែកមុខដែលត្រឹមត្រូវ។
- `CancelHub::new`: បង្កើតប្រអប់ទទួលដែលមិនត្រូវការ lock សម្រាប់កូរនីមួយៗ។
- `CancelHub::pid_for` / `owner_of` / `route`: ចែករំលែក រកឃើញ និងបញ្ជូន `CancelReq` ពេញលេញតាម pid; `route_u32` អាចប្រើរួមគ្នាជាមួយការហៅ zero-key ជំនាន់ចាស់។
- `CancelRegistry::register(pid, secret)` / `cancel(&req)`: ចុះបញ្ជីសេសិនលើកូរនេះ ដោយមានការផ្ទៀងផ្ទាត់ក្នុងពេលថេរ; ចំណុចទិន្នន័យរក្សាទុកតែ MAC ទំហំ 16 បៃតេក; `register_u32` អាចប្រើរួមគ្នាជាមួយការហៅជំនាន់ចាស់។
- `CancelRegistry::register_derived` / `derive_cancel_secret`: ទាញយក `CancelKey` ដោយគ្មានស្ថានភាពពី `pid`  `conn_epoch` និងកំណែពិធីការ; សេសិនស្ងប់ស្ងាត់មិនចាំបាច់រក្សាទុកសោទេ។
- `is_ktls_close_notify`: រកឃើញ `EIO` នៅព្រំដែនកំណត់ត្រា kTLS។
- `serve_cancel`: ប្រើប្រាស់សំណើលុបចោលលើកូរដែលសេសិនស្ថិតនៅ; ការផ្ទៀងផ្ទាត់បរាជ័យមិនបង្ក `AbortToken` ទេ។
- `Shutdown`: ចម្លង latch SIGINT/SIGTERM ដែលចែករំលែក និងការប្រកាសបិទ; `wait` រារាំងដោយផ្អែកលើព្រឹត្តិការណ៍ ហើយ `trigger` ចាប់ផ្តើមដោយដៃ។

### អ្នកប្រើប្រាស់

- `connect_tcp`: Happy Eyeballs v2 ដោះស្រាយឈ្មោះម៉ាស៊ីនសម្រាប់ dual-stack ជាមុន រួចបន្តតភ្ជាប់តាមលំដាប់ប្រឡូក។
- `connect_uds`: តភ្ជាប់ទៅសូកេតក្នុងស្រុក។
- `dial`: ជ្រើសរើសដោយស្មើភាពផ្អែកលើ `Endpoint`។
- `ReplCfg`, `PgReplClient`: ចាប់ផ្តើមជាមួយ `replication=database` ការផ្តល់សិទ្ធិ SCRAM-SHA-256 TLS ក្នុង user-space ជាជម្រើស (ដោយមិនដក key ចេញ); `start_replication` ផ្ញើ `START_REPLICATION` ហើយស៊ុបស្ទីលរហូតដល់ `CopyBothResponse` រួចទូទាត់ `XLogData`, `PrimaryKeepalive`, និង `StandbyStatusUpdate`; `stream_mut` អនុញ្ញាតឱ្យបញ្ជា replication ផ្សេងទៀតប្រើប្រាស់ឆានែល frame ដដែល។

## ចំណុចសំខាន់នៃការរចនា

Read buffers ត្រូវបានខ្ចីពី `BufPool`: ប្លុកទីមួយកំណត់ថេរនៅ 4 KiB ហើយនៅពេល frame មកដល់ក្នុងការអានមួយ ឬពីរ វាត្រូវបានយកមកប្រើដោយផ្ទាល់ ដោយគ្មានការចម្លងក្នុងមួយ frame។ Frame ដែលលើសពីកំណត់ pool 64 KiB ផ្លាស់ទៅ heap buffer វិញ ដោយសមត្ថភាពគុណពីរយើងទៅតាមទំហំបច្ចុប្បន្ន ហើយការអានប្រើពេល O(n) ជាមធ្យម; បន្ទាប់ពីប្រើប្រាស់ដល់ទីបំផុត buffers ដែលលើសពី 4 ប្លុកអានត្រូវបានលែងរកម។ Write buffers ត្រូវបានត្រឡប់ភ្លាមៗបន្ទាប់ពី flush ហើយការតភ្ជាប់ដែលទំនេរមិនកាន់ក្តី user-space buffers ទេ។

ការសរសេរត្រូវបានប្រមូលជាកញ្ចប់ក្នុងមួយ frame។ នៅពេលកញ្ចប់លើសពីសមត្ថភាព segment ទីមួយ segment ទីពីរត្រូវបានបើកជំនួសការចម្លង segment ទីមួយទាំងមូលទៅក្នុង buffer ធំជាង; flush ប្រគល់ segment ទាំងពីរទៅ `writev` តែមួយតាម `hio_buf::IoPair` ដូច្នេះចម្លើយដែល pipelined ជាទូទៅនាំឱ្យមាន system call តែមួយ។

ការកំណត់ TLS ត្រូវបានរក្សាដោយ rustls ខាងក្រោយ `Arc`—ជាព្រំដែនរួមតែមួយគត់ក្នុង crate នេះ; បន្ទាប់ពីការតភ្ជាប់ត្រូវបានរៀបចំ core ម្តងៗរក្សាតែ `Rc<TlsAcceptor>` និង `Rc<BufPool>` ប៉ុណ្ណោះ។

ពាក្យសុំបោះបង់អាចមកដល់ core ណាមួយ; `CancelHub` ជ្រើស inbox តាម pid ប៉ុណ្ណោះ ដោយមិនបន្ថែម locks ទេ។ Core គោលដៅផ្ទៀងផ្ទាត់ MAC 16-byte ឬ derived key តាមការប្រៀបធៀប constant-time និងគ្រាន់តែបន្ទាប់ពីការផ្ទៀងផ្ទាត់ `AbortSource` របស់ core នេះទើបជូនដំណឹង session។

TLS ផ្ទាល់ប្រើ `MSG_PEEK` ដើម្បីពិនិត្យ byte តែមួយដោយមិនប្រើប្រាស់ receive queue; ការដៃចាប់ ការផ្តល់សិទ្ធិ និង frames replication ទាំងអស់ប្រើប្រាស់ `PgStream` ដដែល និង buffer pool ក្នុងមួយ core ដដែល។
